# Admin API

BBS provides a REST API for automated provisioning of clients, repositories, and backup plans. This enables infrastructure-as-code workflows with tools like Ansible, Terraform, or CI pipelines.

![API tokens and endpoint reference](img/settings-api.jpg)

## Authentication

All API requests require a Bearer token in the `Authorization` header:

```
Authorization: Bearer bbs_tok_...
```

### Token Capabilities

Tokens default to full admin access except for *secret material* — repository passphrases and S3 credentials. Endpoints that can return secrets accept an opt-in `?include_secrets=1` flag; calling them without the flag returns the same response minus the secret fields. Tokens created without the **Display Secrets** capability get HTTP 403 when they request `?include_secrets=1` — they can still call the endpoint, they just don't get secrets back.

To allow a token to read secrets, check **Display Secrets** when creating it (Settings → API → Create Token).

This is intentional defense in depth — most automation (provisioning, monitoring, inventory) doesn't need passphrases, so leaving the flag off limits the blast radius if that token leaks. Only mint a Display Secrets token when you actually need one (escrow exports, disaster recovery tooling), and prefer rotating it after each use.

### Creating Tokens

**Via Web UI:** Settings > API tab > Create Token

**Via CLI** (useful for headless bootstrap):
```bash
sudo /var/www/bbs/bin/bbs-token create --name "ansible-provisioner"
# Output: bbs_tok_abc123...

sudo /var/www/bbs/bin/bbs-token list
sudo /var/www/bbs/bin/bbs-token revoke "ansible-provisioner"
```

Tokens have full admin access. The token value is shown **once** at creation and cannot be retrieved later.

---

## Endpoints

All endpoints accept and return JSON. Base URL: `https://your-bbs-server`

### Clients

#### List Clients
```
GET /api/v1/clients
```

**Response:**
```json
{
  "clients": [
    {
      "id": 1,
      "name": "web-server-01",
      "hostname": "web01.example.com",
      "ip_address": "10.0.1.5",
      "status": "online",
      "agent_version": "2.18.7",
      "borg_version": "1.4.3",
      "last_heartbeat": "2026-03-30 12:00:00",
      "created_at": "2026-03-01 10:00:00",
      "owner": "admin"
    }
  ]
}
```

#### Create Client
```
POST /api/v1/clients
```

**Request:**
```json
{
  "name": "web-server-01"
}
```

**Response (201):**
```json
{
  "id": 42,
  "name": "web-server-01",
  "api_key": "a5b8c9d0e1f2...",
  "status": "setup",
  "install_command": "curl -s https://your-server/get-agent | sudo bash -s -- --server https://your-server --key a5b8c9d0e1f2..."
}
```

The `api_key` is the agent install key. Use the `install_command` to install the agent on the target machine.

#### Get Client Detail
```
GET /api/v1/clients/{id}
```

Returns client info including `repositories` and `plans` arrays.

#### Update Client
```
PUT /api/v1/clients/{id}
```

**Request:**
```json
{
  "name": "new-client-name"
}
```

#### Delete Client
```
DELETE /api/v1/clients/{id}
```

Blocked (`409`) if any of the client's repositories contains **locked recovery points** — unlock them first.

Removes the client, deprovisions SSH access, and deletes storage.

---

### Repositories

#### List Repositories
```
GET /api/v1/clients/{id}/repositories
```

**Response:**
```json
{
  "repositories": [
    {
      "id": 15,
      "name": "daily-backup",
      "path": "ssh://bbs-user@host/./daily-backup",
      "encryption": "repokey-blake2",
      "storage_type": "local",
      "size_bytes": 5368709120,
      "archive_count": 42,
      "created_at": "2026-03-01 10:00:00",
      "s3_sync_enabled": true,
      "s3_last_sync_at": "2026-05-25 02:14:00"
    }
  ]
}
```

`s3_sync_enabled` reflects the per-repository S3 off-site sync toggle. `s3_last_sync_at` is `null` until the first successful sync.

#### Create Repository (Local)
```
POST /api/v1/clients/{id}/repositories
```

**Request:**
```json
{
  "name": "daily-backup",
  "encryption": "repokey-blake2",
  "passphrase": "optional-custom-passphrase"
}
```

If `passphrase` is omitted, one is auto-generated and returned in the response.

**Optional fields:**
- `storage_location_id` - Use a specific storage location (default: server default)
- `encryption` - One of: `none`, `repokey`, `repokey-blake2`, `authenticated`, `authenticated-blake2` (default: `repokey-blake2`)

**Response (201):**
```json
{
  "id": 15,
  "name": "daily-backup",
  "path": "ssh://bbs-user@host/./daily-backup",
  "encryption": "repokey-blake2",
  "storage_type": "local",
  "passphrase": "A1B2-C3D4-E5F6-G7H8-I9J0"
}
```

#### Create Repository (Remote SSH)
```
POST /api/v1/clients/{id}/repositories
```

**Request:**
```json
{
  "name": "offsite-backup",
  "encryption": "repokey-blake2",
  "storage_type": "remote_ssh",
  "remote_ssh_config_id": 3
}
```

Use `GET /api/v1/storage` to find available `remote_ssh_config_id` values.

#### Rename Repository
```
PUT /api/v1/clients/{id}/repositories/{repo_id}
```

**Request:**
```json
{
  "name": "new-repo-name"
}
```

Only local repos can be renamed. Blocked while jobs are active.

#### Delete Repository
```
DELETE /api/v1/clients/{id}/repositories/{repo_id}
```

Blocked if backup plans reference the repo, if jobs are active, or if the repository contains **locked recovery points** (see Recovery Points below — unlock them first).

#### List Recovery Points (Archives)
```
GET /api/v1/clients/{id}/repositories/{repo_id}/archives
```

Lists a repository's recovery points (borg archives), newest first, including each one's lock state. Use this to find the `id` of the archive you want to lock.

**Response:**
```json
{
  "archives": [
    {
      "id": 128,
      "name": "plan5-2026-07-16_02-00-01",
      "file_count": 84213,
      "original_size": 5368709120,
      "deduplicated_size": 214748364,
      "locked": false,
      "created_at": "2026-07-16 02:00:14"
    }
  ]
}
```

#### Lock / Unlock a Recovery Point
```
POST /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}/lock
```

Locks or unlocks a specific recovery point (legal hold, #314). A locked recovery point is **never pruned by retention rules and cannot be deleted** — nor can its repository or client be deleted while it exists. Protection is enforced inside borg itself, so it holds on local and Remote SSH repositories alike.

**Request:**
```json
{ "locked": true }
```

`true` locks, `false` unlocks. The call is **idempotent** — locking an already-locked archive returns `200` with `result: "already"`.

**Response (applied immediately):**
```json
{
  "status": "ok",
  "result": "locked",
  "message": "Archive locked — it will never be pruned or deleted until unlocked.",
  "name": "locked.plan5-2026-07-16_02-00-01",
  "locked": true
}
```

`result` is one of `locked`, `unlocked`, `already`, or `queued`.

**Response (repository busy — `202 Accepted`):** if a backup or other job is running on the repository, the change is queued and applied automatically when that job finishes:
```json
{
  "status": "ok",
  "result": "queued",
  "message": "Lock queued — the repository is busy, so it will apply automatically when the current job finishes.",
  "name": "plan5-2026-07-16_02-00-01",
  "locked": true
}
```

Locking renames the archive with a `locked.` prefix so borg's prune filter can never select it — that prefix is why a locked archive's `name` changes. Unlocking renames it back.

---

#### List All Repositories (Across Clients)
```
GET /api/v1/repositories
```

Returns every repository on the server, grouped under their owning client. Useful for inventory, capacity reporting, or escrow tooling.

**Query parameters:**
- `include_secrets=1` — also returns the decrypted `passphrase` field per repo. Intended for operator escrow ("export every repo passphrase to safe storage in case of disaster"). Each call that includes this flag is logged to `server_log` with the token name + source IP for audit. **Requires a token created with the Display Secrets capability** — other tokens get HTTP 403.

**Response:**
```json
{
  "repositories": [
    {
      "id": 5,
      "agent_id": 2,
      "agent_name": "web-server-01",
      "name": "daily",
      "path": "ssh://bbs-user@host//path/to/repo",
      "encryption": "repokey-blake2",
      "storage_type": "local",
      "size_bytes": 5368709120,
      "archive_count": 42,
      "created_at": "2026-03-01 10:00:00",
      "s3_sync_enabled": true,
      "s3_last_sync_at": "2026-05-25 02:14:00",
      "passphrase": "ABCD-1234-EFGH-5678-IJKL"
    }
  ],
  "include_secrets": true
}
```

`passphrase` is only present when `include_secrets=1` is set. It's null for repos with `encryption=none`.

---

#### Toggle Per-Repository S3 Sync
```
PUT /api/v1/repositories/{repo_id}/s3-sync
```

Enable or disable off-site S3 sync for a single repository. Global S3 credentials must already be configured (Settings > S3 Offsite Sync) for the sync to actually run.

**Request:**
```json
{ "enabled": true }
```

**Response:**
```json
{
  "id": 15,
  "name": "daily-backup",
  "s3_sync_enabled": true
}
```

---

### Backup Plans

#### List Plans
```
GET /api/v1/clients/{id}/plans
```

#### Create Plan
```
POST /api/v1/clients/{id}/plans
```

**Request:**
```json
{
  "name": "daily-full",
  "repository_id": 15,
  "directories": "/home\n/etc\n/var/www",
  "excludes": "*.tmp\n*.log",
  "advanced_options": "--compression lz4 --exclude-caches --noatime",
  "frequency": "daily",
  "times": "02:00",
  "prune_days": 7,
  "prune_weeks": 4,
  "prune_months": 6,
  "plugins": [
    {"plugin_config_id": 5}
  ]
}
```

**Schedule fields:**
| Field | Description | Default |
|-------|-------------|---------|
| `frequency` | `hourly`, `daily`, `weekly`, `monthly`, `manual` | `daily` |
| `times` | Time(s) to run, comma-separated (e.g. `02:00,14:00`) | `02:00` |
| `day_of_week` | 0-6 (Sun-Sat), required for `weekly` | - |
| `day_of_month` | 1-31 or `last`, required for `monthly` | - |

**Prune retention fields:**
| Field | Default |
|-------|---------|
| `prune_minutes` | 0 |
| `prune_hours` | 0 |
| `prune_days` | 7 |
| `prune_weeks` | 4 |
| `prune_months` | 6 |
| `prune_years` | 0 |

**Plugin attachment:**

Two formats supported:

```json
"plugins": [{"plugin_config_id": 5}, {"plugin_config_id": 8}]
```

or map format (plugin_id: config_id):

```json
"plugins": {"1": 5, "2": 8}
```

#### Update Plan
```
PUT /api/v1/clients/{id}/plans/{plan_id}
```

All fields are optional — only provided fields are updated:

```json
{
  "name": "updated-name",
  "directories": "/home\n/etc",
  "excludes": "*.tmp",
  "advanced_options": "--compression zstd --noatime",
  "repository_id": 15,
  "frequency": "daily",
  "times": "03:00,15:00",
  "day_of_week": null,
  "day_of_month": null,
  "timezone": "America/New_York",
  "prune_days": 14,
  "prune_weeks": 8,
  "plugins": [{"plugin_config_id": 5}]
}
```

#### Delete Plan
```
DELETE /api/v1/clients/{id}/plans/{plan_id}
```

#### Pause Plan
```
POST /api/v1/clients/{id}/plans/{plan_id}/pause
```

Disables the schedule. The plan can still be triggered manually.

#### Resume Plan
```
POST /api/v1/clients/{id}/plans/{plan_id}/resume
```

Re-enables the schedule.

#### Trigger Backup (Run Now)
```
POST /api/v1/clients/{id}/plans/{plan_id}/trigger
```

Queues an immediate backup. Blocked if a backup is already queued/running for this plan.

**Response:**
```json
{
  "status": "ok",
  "job_id": 456,
  "message": "Backup queued for plan \"daily-full\""
}
```

---

### Jobs & Queue

#### List Jobs (Backup History)
```
GET /api/v1/clients/{id}/jobs
```

**Query parameters:**
- `limit` — max results (default 50, max 200)
- `offset` — pagination offset
- `status` — filter by status: `queued`, `sent`, `running`, `completed`, `failed`, `cancelled`

**Response:**
```json
{
  "jobs": [
    {
      "id": 123,
      "task_type": "backup",
      "status": "completed",
      "plan_name": "daily-full",
      "repository_name": "main-repo",
      "files_total": 15000,
      "files_processed": 15000,
      "bytes_total": 5368709120,
      "bytes_processed": 5368709120,
      "duration_seconds": 342,
      "queued_at": "2026-03-30 02:00:00",
      "started_at": "2026-03-30 02:00:05",
      "completed_at": "2026-03-30 02:05:47"
    }
  ],
  "total": 150,
  "limit": 50,
  "offset": 0
}
```

#### Get Job Detail
```
GET /api/v1/clients/{id}/jobs/{job_id}
```

Returns full job record including `error_log` and `status_message`.

#### Global Queue
```
GET /api/v1/queue
```

Returns all currently queued, sent, and running jobs across all clients.

---

### Plugins

#### List Plugins
```
GET /api/v1/plugins
```

Returns all available plugins (mysql_dump, pg_dump, shell_hook, s3_sync).

#### Get Plugin Schemas
```
GET /api/v1/plugins/schema
```

Returns field definitions for each plugin type, useful for building config forms programmatically.

#### List Plugin Configs
```
GET /api/v1/clients/{id}/plugin-configs
```

Returns named plugin configurations for a client. Sensitive fields (passwords, keys) are masked.

#### Create Plugin Config
```
POST /api/v1/clients/{id}/plugin-configs
```

**Request (MySQL example):**
```json
{
  "plugin": "mysql_dump",
  "name": "Production MySQL",
  "config": {
    "host": "localhost",
    "port": 3306,
    "user": "bbs_backup",
    "password": "secret123",
    "databases": "*",
    "dump_dir": "/home/bbs/mysql",
    "compress": true,
    "cleanup_after": true
  }
}
```

**Response (201):**
```json
{
  "id": 12,
  "plugin": "mysql_dump",
  "name": "Production MySQL"
}
```

The plugin is automatically enabled for the client when a config is created.

---

### Storage

#### List Storage Locations
```
GET /api/v1/storage
```

Returns both local storage locations and remote SSH configurations:

```json
{
  "local": [
    {"id": 1, "name": "Default", "path": "/var/bbs/home", "is_default": 1}
  ],
  "remote_ssh": [
    {"id": 3, "name": "rsync.net", "remote_host": "ch-s011.rsync.net", "remote_user": "12345", ...}
  ]
}
```

#### Create Local Storage Location
```
POST /api/v1/storage
```

Register a new local storage path that BBS can place repositories on. The path must exist as a directory before calling — BBS validates with `is_dir()` but does NOT create the path for you (mount the volume or `mkdir` it on the server first). Updates `/etc/bbs/allowed-storage-paths` so `bbs-ssh-helper` will accept repo operations there.

**Request:**
```json
{
  "label": "Secondary Disk",
  "path": "/mnt/extra",
  "is_default": false
}
```

`is_default: true` demotes any other existing default. `is_default` defaults to false when omitted.

**Response (201):**
```json
{
  "id": 2,
  "label": "Secondary Disk",
  "path": "/mnt/extra",
  "is_default": false
}
```

**Errors:**
- 400 — `label` and `path` required, path must be absolute, path must exist as a directory
- 409 — a storage location already exists at that path

#### Storage Capacity
```
GET /api/v1/storage/capacity
```

Provisioned, used, and free bytes for the **default** storage location (the row with `is_default = 1`). Reads `df` server-side; useful for billing, monitoring dashboards, or capacity alerts.

**Response:**
```json
{
  "provisioned_bytes": 10995116277760,
  "used_bytes": 4617089564672,
  "free_bytes": 6378026713088
}
```

**Errors:**
- 404 — no default storage location is configured

---

### S3 Off-site Sync (Global Settings)

#### Set Global S3 Settings
```
POST /api/v1/s3-credentials
```

Write the global S3 sync configuration. All five credential fields are required; `path_prefix` is optional.

**Request:**
```json
{
  "endpoint": "https://s3.us-west-1.amazonaws.com",
  "region": "us-west-1",
  "bucket": "bbs-offsite",
  "access_key": "AKIA…",
  "secret_key": "…",
  "path_prefix": ""
}
```

**Response:**
```json
{ "status": "ok", "fields": ["s3_endpoint", "s3_region", "s3_bucket", "s3_access_key", "s3_secret_key", "s3_path_prefix"] }
```

#### Clear Global S3 Settings
```
DELETE /api/v1/s3-credentials
```

Removes the global S3 configuration and sets `enabled = 0` on every per-repository S3 sync row.

**Response:**
```json
{ "status": "ok", "disabled_repositories": 12 }
```

#### Get Global S3 Settings
```
GET /api/v1/s3-credentials
```

Returns the current global S3 sync configuration that's shared across all repositories whose plugin config is set to "Use Global S3 Settings".

**Query parameters:**
- `include_secrets=1` — also returns `access_key` and `secret_key`. Requires a token created with the Display Secrets capability; other tokens get HTTP 403. Each call with this flag is logged to `server_log` for audit.

**Response (without `include_secrets`):**
```json
{
  "endpoint": "https://s3.us-west-1.amazonaws.com",
  "region": "us-west-1",
  "bucket": "bbs-offsite",
  "path_prefix": "",
  "configured": true
}
```

**Response (with `?include_secrets=1`):**
```json
{
  "endpoint": "https://s3.us-west-1.amazonaws.com",
  "region": "us-west-1",
  "bucket": "bbs-offsite",
  "path_prefix": "",
  "access_key": "AKIA…",
  "secret_key": "…",
  "configured": true
}
```

Fields return `null` when unset. `configured` is a convenience boolean — `true` only when endpoint, bucket, and access_key are all populated; computed server-side so it works without `include_secrets`.

---

### Maintenance Mode

#### Get Maintenance State
```
GET /api/v1/maintenance
```

**Response:**
```json
{ "enabled": true }
```

#### Toggle Maintenance Mode
```
POST /api/v1/maintenance
```

When enabled, the scheduler stops creating new agent jobs and the queue skips agent dispatch. Server-side promotions (catalog, prune, etc.) still run.

**Request:**
```json
{ "enabled": true }
```

**Response:**
```json
{ "enabled": true }
```

---

### Users

#### List Users
```
GET /api/v1/users
```

**Response:**
```json
{
  "users": [
    {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "role": "admin",
      "all_clients": true,
      "auth_provider": "local",
      "oidc_status": "active",
      "totp_enabled": true,
      "timezone": "America/New_York",
      "time_format": "24h"
    }
  ]
}
```

Password hashes and TOTP secrets are never returned.

#### Get One User
```
GET /api/v1/users/{id}
```

Returns the same shape as a single entry in the list.

#### Create User
```
POST /api/v1/users
```

**Request:**
```json
{
  "username": "alice",
  "email": "alice@example.com",
  "password": "at-least-eight-chars",
  "role": "user"
}
```

`role` is `"user"` or `"admin"` and defaults to `"user"`. Returns the new user (201) on success.

#### Update User
```
PUT /api/v1/users/{id}
```

All fields optional — only the provided keys are updated:

```json
{
  "email": "alice@new-domain.com",
  "password": "rotated-password",
  "role": "admin",
  "all_clients": true,
  "timezone": "UTC",
  "time_format": "24h",
  "reset_totp": true
}
```

`reset_totp: true` clears the user's stored 2FA secret (account recovery). Re-enrolling 2FA still has to happen via the UI's QR-code flow.

Username changes are not supported via this endpoint — do it in the UI if needed.

#### Delete User
```
DELETE /api/v1/users/{id}
```

Refuses (409) to delete the last admin or the user the calling API token belongs to.

---

### Server Log

#### List Log Entries
```
GET /api/v1/log
```

**Query parameters:**
- `level` — `info`, `warning`, or `error`
- `agent_id` — filter to one client
- `since` — ISO-style timestamp, e.g. `2026-05-27 00:00:00`
- `limit` — max 500, default 100
- `offset` — pagination

**Response:**
```json
{
  "log": [
    {
      "id": 4815,
      "agent_id": 7,
      "agent_name": "web-01",
      "backup_job_id": 1623,
      "level": "info",
      "message": "Backup completed for plan \"daily\"",
      "created_at": "2026-05-27 02:00:13"
    }
  ],
  "total": 12042,
  "limit": 100,
  "offset": 0
}
```

---

### Schedules

#### List All Schedules
```
GET /api/v1/schedules
```

Flat aggregated view of every backup plan + its schedule + most recent status across all clients. Useful for monitoring tools or oncall dashboards that need a single endpoint instead of fanning out per-client.

**Response:**
```json
{
  "schedules": [
    {
      "plan_id": 5,
      "plan_name": "daily",
      "plan_enabled": true,
      "agent_id": 7,
      "agent_name": "web-01",
      "agent_status": "online",
      "repository_id": 12,
      "repository_name": "main",
      "frequency": "daily",
      "times": "02:00",
      "day_of_week": null,
      "day_of_month": null,
      "timezone": "America/New_York",
      "schedule_enabled": true,
      "next_run": "2026-05-28 02:00:00",
      "last_run": "2026-05-27 02:00:00",
      "last_status": "completed",
      "last_completed_at": "2026-05-27 02:04:32"
    }
  ]
}
```

`schedule_enabled` is `null` if the plan has no schedule row (a "manual" plan that's never triggered automatically).

---

## Example: Full Ansible Workflow

```yaml
# 1. Generate API token (run once after BBS install)
- name: Generate BBS admin API token
  command: /var/www/bbs/bin/bbs-token create --name "ansible"
  register: bbs_token
  delegate_to: backup_server

# 2. Create client
- name: Create BBS client
  uri:
    url: "https://backup.example.com/api/v1/clients"
    method: POST
    headers:
      Authorization: "Bearer {{ bbs_token.stdout }}"
    body_format: json
    body:
      name: "{{ inventory_hostname }}"
  register: bbs_client

# 3. Install agent
- name: Install BBS agent
  shell: "{{ bbs_client.json.install_command }}"
  args:
    creates: /etc/bbs-agent/config.ini

# 4. Create repository
- name: Create repository
  uri:
    url: "https://backup.example.com/api/v1/clients/{{ bbs_client.json.id }}/repositories"
    method: POST
    headers:
      Authorization: "Bearer {{ bbs_token.stdout }}"
    body_format: json
    body:
      name: "{{ inventory_hostname }}-main"
      encryption: repokey-blake2
  register: bbs_repo

# 5. Create MySQL plugin config
- name: Configure MySQL backup
  uri:
    url: "https://backup.example.com/api/v1/clients/{{ bbs_client.json.id }}/plugin-configs"
    method: POST
    headers:
      Authorization: "Bearer {{ bbs_token.stdout }}"
    body_format: json
    body:
      plugin: mysql_dump
      name: "Production DB"
      config:
        host: localhost
        user: bbs_backup
        password: "{{ mysql_backup_password }}"
        databases: "*"
        dump_dir: /home/bbs/mysql
  register: mysql_config

# 6. Create backup plan with MySQL plugin
- name: Create backup plan
  uri:
    url: "https://backup.example.com/api/v1/clients/{{ bbs_client.json.id }}/plans"
    method: POST
    headers:
      Authorization: "Bearer {{ bbs_token.stdout }}"
    body_format: json
    body:
      name: daily-backup
      repository_id: "{{ bbs_repo.json.id }}"
      directories: "/home\n/etc\n/var/www"
      excludes: "*.tmp\n*.log\n*.cache"
      advanced_options: "--compression lz4 --exclude-caches --noatime"
      frequency: daily
      times: "02:00"
      prune_days: 7
      prune_weeks: 4
      prune_months: 6
      plugins:
        - plugin_config_id: "{{ mysql_config.json.id }}"
```

---

## Error Responses

| Code | Meaning |
|------|---------|
| 400 | Bad request (missing required fields) |
| 401 | Invalid or missing API token |
| 403 | Token does not belong to an admin user |
| 404 | Resource not found |
| 409 | Conflict (duplicate name/path) |
| 422 | Unprocessable entity (request rejected by deployment policy) |
| 429 | Rate limited (too many failed auth attempts) |
| 500 | Server error |

All errors return:
```json
{"error": "Description of the problem"}
```
