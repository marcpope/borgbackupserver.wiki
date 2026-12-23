# Admin API

BBS provides a REST API for automated provisioning of clients, repositories, and backup plans. This enables infrastructure-as-code workflows with tools like Ansible, Terraform, or CI pipelines.

![API tokens and endpoint reference](img/settings-api.jpg)

## Authentication

All API requests require a Bearer token in the `Authorization` header:

```
Authorization: Bearer bbs_tok_...
```

### Two kinds of token

BBS issues tokens in two ways, and they behave differently:

| | **Admin tokens** | **Session tokens** |
|---|---|---|
| Created by | Settings → API, or `bbs-token create` | `POST /api/v1/auth/login` (password or SSO) |
| `kind` | `user` | `mobile` |
| Who can hold one | Admins only | Any user, including non-admins |
| Sees | Everything | Only the clients that user can access |
| Can read secrets | Optionally (see below) | **Never** |

Most endpoints accept either. Endpoints that expose *server-wide* configuration — settings, tokens, updates — require an admin regardless of token kind, and return `403` otherwise.

For a session token belonging to a non-admin, every client-scoped endpoint is filtered to the clients that user has been granted. A user with three clients sees three clients, and requesting an id outside that set returns `404`, not a redacted record.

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
      "owner": "admin",
      "location": "Frankfurt DC, rack 4",
      "offline_alerts": true,
      "storage_names": ["Default", "Offsite (Hetzner)"]
    }
  ]
}
```

| Field | Type | Meaning |
|---|---|---|
| `location` | string | Free text set on the client. `""` when none is set. |
| `offline_alerts` | bool | `false` means no "client offline" or "back online" alert is raised for this client. Backups and missed-backup alerts are not affected. Default `true`. |
| `storage_names` | string[] | The storage locations and Remote SSH hosts that hold this client's repositories. Empty when it has none. |

`GET /api/v1/clients/{id}` returns `location` and `offline_alerts` too.

#### Create Client
```
POST /api/v1/clients
```

**Request:**
```json
{
  "name": "web-server-01",
  "location": "Frankfurt DC, rack 4",
  "client_profile_id": 2
}
```

`location` is optional, 100 characters at most (`422` otherwise). `client_profile_id` is optional and puts the client in that [client profile](#client-profiles); left out, the client gets the default profile, as in the web form. An unknown ID returns `422`. Releases up to 2.99.7 ignore `client_profile_id` and leave the client without a profile. Creating a client over the API needs an admin token.

**Response (201):**
```json
{
  "id": 42,
  "name": "web-server-01",
  "location": "Frankfurt DC, rack 4",
  "client_profile_id": 2,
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

Returns client info including `repositories` and `plans` arrays. Each repository carries `read_only` (see [Read-only repository copies](#read-only-repository-copies)), and each plan carries `days_of_week` (see [Create Plan](#create-plan)).

#### Update Client
```
PUT /api/v1/clients/{id}
```

**Request:**
```json
{
  "name": "new-client-name",
  "location": "Frankfurt DC, rack 4",
  "offline_alerts": false
}
```

Only the fields sent are changed.

| Field | Accepted | 422 message |
|---|---|---|
| `location` | 100 characters at most; `""` or `null` clears it | `location must be 100 characters or fewer` |
| `offline_alerts` | `true`/`false` (or `0`/`1`) | `offline_alerts must be true or false` |
| `server_host_override` | a hostname or IP address with no scheme, port or path; `""` or `null` clears it | `server_host_override must be a hostname or IP with no scheme, port or path` |

A token for a non-admin user may change `name` and `location` only. Any other field returns `403`:

```json
{ "error": "Only a client's name and location can be changed without the admin role." }
```

#### Delete Client
```
DELETE /api/v1/clients/{id}
```

Blocked (`409`) if any of the client's repositories contains **locked recovery points** — unlock them first.

Removes the client, deprovisions SSH access, and deletes storage.

---

#### Agent Install Command — v2.78.0
```
GET /api/v1/clients/{id}/install
```

The command to run on the machine being backed up, assembled server-side so a caller never builds it from parts and gets a flag wrong. The PowerShell form is returned for Windows clients, the curl form otherwise.

**Admin only.** This is the one endpoint that returns a client's `api_key`. It is an install-time enrolment credential, already shown on the client page to any admin who opens it, so withholding it here would break an install screen without protecting anything — but it is a deliberate exception, not a loosening: `GET /api/v1/clients/{id}` still omits it, and no list endpoint returns it.

```json
{
  "command": "curl -s https://backups.example.com/get-agent | sudo bash -s -- --server https://backups.example.com --key bbs_agent_ab12…",
  "api_key": "bbs_agent_ab12…",
  "server_url": "https://backups.example.com",
  "os_hint": "linux",
  "status": "online"
}
```

`os_hint` is `linux`, `windows` or `macos`.

#### Client Statistics — v2.78.0
```
GET /api/v1/clients/{id}/stats
```

The figures the client page shows, computed server-side so two consumers can't disagree about the same client through different windowing.

```json
{
  "next_backup": { "at": "2026-08-12 03:00:00", "plan_name": "Nightly" },
  "avg_duration_seconds": 452,
  "sample_size": 30,
  "success_rate": { "succeeded": 23, "total": 30 },
  "errors_7d": 5
}
```

Windows used: the average is over the **last 30 completed backups** (`sample_size` says how many were found), the success rate over **30 days**, `errors_7d` over **7 days**, and `next_backup` is the soonest `next_run` among enabled schedules on enabled plans.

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
      "read_only": false,
      "s3_sync_enabled": true,
      "s3_last_sync_at": "2026-05-25 02:14:00"
    }
  ]
}
```

`s3_sync_enabled` reflects the per-repository S3 off-site sync toggle. `s3_last_sync_at` is `null` until the first successful sync. `read_only` is `true` for a copy restored from an offsite sync (see below).

#### Read-only Repository Copies

A repository restored from an offsite sync with `{"mode": "copy"}` is read-only. It can be browsed, restored from and downloaded from. Backups, backup plans, prune, compact, repair, archive delete, archive lock and offsite sync are refused. Repository payloads carry `read_only` (bool) in `GET /api/v1/clients/{id}` (`repositories`), `GET /api/v1/clients/{id}/repositories` and `GET /api/v1/repositories`.

These calls return `409` when they target a read-only repository:

| Call | Response body |
|---|---|
| `POST /api/v1/clients/{id}/plans` | `{"error": "This repository is a read-only copy restored from an offsite sync. Backup plans and offsite sync cannot use it."}` |
| `PUT /api/v1/clients/{id}/plans/{plan_id}` (moving the plan to that repository) | same as above |
| `POST /api/v1/repositories/{repo_id}/s3-sync` | same as above |
| `POST /api/v1/repositories/{repo_id}/s3-sync/run` | same as above, plus `"job_id": null` |
| `DELETE /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}` | `{"error": "This repository is a read-only copy restored from an offsite sync. Archive delete is not available on it.", "reason": "read_only"}` |
| `POST /api/v1/clients/{id}/repositories/{repo_id}/maintenance` with `compact` or `repair` | `{"error": "… Compact is not available on it.", "reason": "read_only"}` (or `Repository repair`) |
| `POST /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}/lock` | `{"status": "error", "result": "read_only", "message": "… Archive lock is not available on it.", …}` |

The last three are refused when the request is made (BBS 2.98.6 and later), not when the job starts.

#### Repository Lock

*BBS 2.102.5 and later.* BBS locks a repository when a client deletes backup data in it, and an admin can lock one by hand. See [[Repository Lock]]. Repository payloads carry `locked` (bool), `locked_at` and `lock_reason` (both `null` when not locked).

```
POST /api/v1/clients/{id}/repositories/{repo_id}/lock
POST /api/v1/clients/{id}/repositories/{repo_id}/undo-deletes
POST /api/v1/clients/{id}/repositories/{repo_id}/unlock
```

These need an admin token. `lock` takes an optional `{"reason": "..."}`.

```json
{"status": "ok", "locked": true, "message": "..."}
```

`message` is sent by `undo-deletes` and `unlock`, not by `lock`.

They return `409` with `error` when there is nothing to do: already locked, not locked, or nothing to undo.

On a locked repository, triggering a plan, retrying a job, restores, maintenance, archive delete, and renaming or deleting the repository return `409` with `"reason": "repository_locked"`. The archive lock call returns `409` with `"result": "repository_locked"`.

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

Use `GET /api/v1/storage` to find available `remote_ssh_config_id` values. Placing a repository on a Remote SSH host needs an admin token; other tokens get `403`, because the host's key is shared by every repository on it.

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
      "read_only": false,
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


#### Run an Offsite Sync Now — v2.96.5
```
POST /api/v1/repositories/{repo_id}/s3-sync/run
{"plugin_config_id": 42}
```

Queues a copy of the repository to one of its attached Offsite Sync destinations without waiting for the next prune. Requires the **manage_repos** permission on the client.

**Response (202):**
```json
{ "status": "queued", "job_id": 20114, "note": null }
```

`note` is a sentence when another job is on the repository and the sync will run after it, else `null`.

**Errors:**
- 404: the destination is not attached to this repository
- 409: a sync to that destination is already queued or running (`job_id` names it), or the repository is a read-only copy
- 400: the repository is not local (only local repositories are copied offsite)

While an offsite sync runs, its job in `GET /api/v1/queue` carries `bytes_processed`, `bytes_total`, `files_processed`, `files_total` and a `status_message` with the transfer rate and ETA, updated about every five seconds.

#### Attach or Detach an Offsite Sync Destination
```
POST   /api/v1/repositories/{repo_id}/s3-sync    {"plugin_config_id": 42}
DELETE /api/v1/repositories/{repo_id}/s3-sync[?plugin_config_id=42]
```

`POST` links an Offsite Sync configuration (an `s3_sync` plugin config of the same client) to the repository, or re-enables the link if it exists. A repository can have several destinations. Returns `201` for a new link, `200` for an existing one:

```json
{ "id": 15, "name": "daily-backup", "s3_sync_enabled": true,
  "s3_config_id": 42, "s3_config_name": "Wasabi" }
```

`DELETE` removes one destination when `plugin_config_id` is given, all of them otherwise, and returns `removed` (a count). Data at the destination is kept. Both need the **manage_repos** permission. `POST` returns `409` for a read-only repository and `400` for a repository that is not local.

#### Restore a Repository from Offsite Sync
```
POST /api/v1/repositories/{repo_id}/s3-restore
```

**Request:**
```json
{ "mode": "copy", "name": "daily-backup-copy", "plugin_config_id": 42 }
```

| Field | Meaning |
|---|---|
| `mode` | `replace` overwrites the existing repository with the offsite copy. `copy` restores into a new repository. Default `replace`. |
| `name` | Name of the new repository for `copy`. Default: the repository name plus `-copy`. |
| `plugin_config_id` | Which destination to restore from. Required when the repository has more than one. |

Requires the **repo_maintenance** permission.

**Response (202):**
```json
{ "status": "queued", "job_id": 20131, "mode": "copy",
  "repository_id": 31, "repository_name": "daily-backup-copy", "read_only": true }
```

`repository_id` is the repository being written: the new one for `copy`. A copy is always read-only (see [Read-only Repository Copies](#read-only-repository-copies)), so `read_only` is `true` for `mode: "copy"`.

**Errors:**
- 400: `mode` is not `replace` or `copy`, the repository has no offsite copy, or it has several and `plugin_config_id` is missing
- 409: a repository with the copy's name already exists, or (for `replace`) a job is active on the repository

#### Repository Maintenance — v2.78.0
```
POST /api/v1/clients/{id}/repositories/{repo_id}/maintenance
POST /api/v1/clients/{id}/repositories/{repo_id}/check
```

Queues one of the maintenance actions the web page offers. Requires the **repo_maintenance** permission.

**Request:** `{"action": "check"}` — one of:

| Action | What it does |
|---|---|
| `check` | Verify repository integrity |
| `compact` | Reclaim disk space freed by earlier prunes |
| `repair` | Attempt repair of a damaged repository |
| `break_lock` | Clear a stale lock left by an interrupted operation |
| `catalog_rebuild` | Rebuild file catalog entries that are missing |
| `catalog_rebuild_full` | Re-read every archive and rebuild from scratch |

`POST .../check` is a shorthand for `{"action": "check"}`.

**Response (202):**
```json
{ "status": "queued", "job_id": 19865, "action": "compact", "task_type": "compact" }
```

One job of each kind at a time — different kinds may queue together. A second request while one is pending returns `409`:

```json
{ "status": "already_queued", "job_id": 19865, "action": "compact",
  "message": "A Compact job is already queued or running for this repository" }
```

An unknown action returns `400` listing the valid ones. `compact` and `repair` on a read-only repository copy return `409` with `"reason": "read_only"`.

#### Rebuild the File Catalog — v2.78.0
```
POST /api/v1/clients/{id}/repositories/{repo_id}/catalog/sync
```

Requests a catalog rebuild — the action to offer when browsing reports a catalog as `pending`. Body `{"full": true}` re-reads every archive; omitted fills in what is missing. Same response shape as maintenance.

#### Delete a Recovery Point — v2.78.0
```
DELETE /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}
```

Queues deletion of one recovery point. Requires the **manage_repos** permission. Refused with `409` while the archive is locked:

```json
{ "error": "This recovery point is locked — unlock it first", "reason": "locked" }
```

On a read-only repository copy it returns `409` with `"reason": "read_only"`.

**Response (202):** `{"status": "queued", "job_id": 20140}`

The job's `task_type` is `archive_delete`, and `restore_archive_id` holds the id of the archive being deleted. `status_message` holds the archive name only while the job is queued. Once it runs, `files_processed`, `files_total` and `status_message` carry borg's progress, for example `Decrementing references 42%` and then `Saving chunks cache`. The counts are borg's own units, not files. When the delete completes, the job's log has one line with the amount of data removed, for example `Deleted data: -8.07 MB original, -8.04 MB compressed, -22.74 kB deduplicated (freed on disk by the next compact)`.

#### Databases in a Recovery Point — v2.78.0
```
GET /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}/databases
```

What a restore point contains — the step between choosing one and starting a database restore.

```json
{
  "archive_id": 7995,
  "archive_name": "plan2-2026-08-11_06-30-29",
  "backed_up_at": "2026-08-11 06:39:34",
  "has_databases": true,
  "databases": ["app_db", "wordpress"],
  "groups": [
    { "connector_id": 4, "connector_name": "Primary MySQL", "engine": "mysql_dump",
      "databases": ["app_db", "wordpress"], "per_database": true, "compress": true,
      "dumped_at": { "app_db": "2026-08-11 02:29:16" } }
  ]
}
```

Groups mirror how the dumps are stored: several database configurations — including two of the same engine — restore independently. Each group carries its `connector_id` so it can be pre-selected for the restore rather than matched up by name. An archive with no dumps returns `has_databases: false` and empty arrays, not an error.

Archive listings also carry **`has_databases`**, so only usable restore points need be offered.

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

**From a backup template:** send `template_id` and the template fills `directories`, `excludes` and `advanced_options`. Any of those you also send override the template's value, so `"excludes": ""` clears the template's excludes. Template IDs come from `GET /api/v1/backup-templates`. An unknown `template_id` returns `404`.

```json
{
  "name": "daily-full",
  "repository_id": 15,
  "template_id": 3,
  "plugins": [{"plugin_config_id": 5}]
}
```

The response echoes `directories`, `excludes`, `advanced_options` and `template_id`, so you can see what the plan got.

**Defaults from the client profile:** anything the request leaves out comes from the client's [profile](#client-profiles), the same values the web form prefills: the profile's template (for `directories`, `excludes` and `advanced_options`, unless you send `template_id`), its schedule (`frequency`, `times`, `day_of_week`, `day_of_month`, timezone) and its retention (`prune_*`). Values you send always win. Releases up to 2.99.7 only take the timezone from the profile and use the fixed defaults in the tables below for the rest.

**Other fields:**
| Field | Description | Default |
|-------|-------------|---------|
| `template_id` | Backup template to fill directories, excludes and advanced options from | - |
| `stream_db_dumps` | Stream MySQL/PostgreSQL dumps straight into the archive instead of writing them to the client's disk first (agent 2.99.0 or newer, not on Windows) | `false` |
| `snapshot` | Back up from a filesystem snapshot. `422` if the client has no snapshot-capable volume | `false` |
| `priority` | `normal`, `low` or `idle` | `normal` |
| `timezone` | IANA zone the run times are in, for example `Europe/Berlin` | the client profile's zone, else UTC |

**Schedule fields:**
| Field | Description | Default |
|-------|-------------|---------|
| `frequency` | `hourly`, `daily`, `weekly`, `monthly`, `manual` | profile's, else `daily` |
| `times` | Time(s) to run, comma-separated (e.g. `02:00,14:00`) | profile's, else `02:00` |
| `days_of_week` | List of days 0-6 (Sun-Sat) for `weekly`, for example `[1,2,3,4,5]` | profile's day |
| `day_of_week` | One day 0-6 (Sun-Sat) for `weekly`. Older form of `days_of_week`; when both are sent, `days_of_week` wins | profile's day |
| `day_of_month` | 1-31 or `last`, required for `monthly` | profile's |

A weekly plan runs at the same time(s) on each of its days. Plan payloads (`GET /api/v1/clients/{id}/plans`, the `plans` array of `GET /api/v1/clients/{id}`, and `GET /api/v1/schedules`) return `days_of_week` as a sorted list of ints, and `day_of_week` as the first of those days so older callers keep working. Read `days_of_week` when it is present.

The repository must belong to the client and must not be a read-only copy (`409`, see [Read-only Repository Copies](#read-only-repository-copies)).

**Prune retention fields:** each defaults to the client profile's value. The fallbacks below apply only when no profile exists.
| Field | Fallback |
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
- `status` — filter by status: `queued`, `sent`, `running`, `completed`, `failed`, `cancelled`. Since **v2.78.0** this accepts a comma-separated list (`?status=completed,failed`), which matters because results are ordered by `queued_at` — a client with a backlog would otherwise return queued rows ahead of the finished ones you asked for. An unrecognised value returns `400` naming the valid ones.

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

#### Get Job Detail (per client)
```
GET /api/v1/clients/{id}/jobs/{job_id}
```

Returns full job record including `error_log` and `status_message`.

#### Get Job Detail (by job id) — v2.73.0
```
GET /api/v1/jobs/{job_id}
```

The same job without needing to know which client it belongs to, plus everything the web job page shows. The job's own fields stay at the top level; the extras are sibling keys.

**Response:**
```json
{
  "id": 19644,
  "task_type": "prune",
  "status": "completed",
  "client_name": "web-01",
  "client_status": "online",
  "client_last_heartbeat": "2026-08-09 21:02:11",
  "plan_name": "daily-full",
  "repository_name": "main-repo",
  "logs": [
    { "id": 1, "level": "info", "message": "Auto-prune queued (job #19605)", "created_at": "2026-08-09 13:55:49" }
  ],
  "queue": { "active": 1, "max": 4, "position": null },
  "current_file": null,
  "prune_stats": {
    "existing": 214, "kept": 180, "deleted": 34,
    "keep_rules": { "24h": 24, "7d": 7, "4w": 4, "6m": 6 },
    "deleted_names": ["..."]
  }
}
```

- `queue.position` is the job's place in line while `queued`, `null` otherwise.
- `current_file` is only populated while a `backup` is running.
- `prune_stats` is only populated for `prune` jobs.
- `client_status` and `client_last_heartbeat` are what let a caller explain *why* a job is stuck — agent offline, agent online but waiting to poll, or queue full.

#### Global Queue
```
GET /api/v1/queue
```

Jobs in flight across every client the caller can see, plus recent history and capacity. Since **v2.74.0** the response carries `recent`, `slots` and `stats` alongside the original `queue` and `count`.

**Query parameters:**
- `recent` — number of finished jobs to include (default 10, max 50)

**Response:**
```json
{
  "queue": [ "...jobs currently queued, sent or running..." ],
  "count": 2,
  "recent": [
    {
      "id": 19605, "task_type": "prune", "status": "completed",
      "client_id": 7, "client_name": "web-01",
      "plan_name": null, "repository_name": "repo-web-01",
      "duration_seconds": 141, "had_warnings": 0,
      "queued_at": "...", "started_at": "...", "completed_at": "..."
    }
  ],
  "slots": { "active": 1, "max": 4 },
  "stats": { "queued": 0, "running": 1, "completed_24h": 118, "failed_24h": 1, "avg_seconds_24h": 297 }
}
```

Each in-flight job in `queue` carries `status_message`, `files_processed`, `files_total`, `bytes_processed` and `bytes_total`. Backups, repository checks, archive deletes and offsite syncs fill them while they run.

`slots` is server-wide capacity (the `max_queue` setting). `stats` is scoped to the caller's own clients. `had_warnings` distinguishes a clean success from "completed with warnings".

`GET /api/v1/clients/{id}/jobs` returns `had_warnings` on every entry too, as an int — a job that finished with warnings can be told from a clean one without fetching each job on its own.

#### Cancel a Queued Job — v2.73.0
```
POST /api/v1/queue/{id}/cancel
```

Mirrors the web queue's cancel, including the automatic break-lock cleanup when a running borg job is interrupted. Requires the **trigger_backup** permission on the job's client.

#### Retry a Failed Job — v2.73.0
```
POST /api/v1/queue/{id}/retry
```

Re-queues a failed job. Requires the **trigger_backup** permission on the job's client.

#### Dry Run Results
```
GET    /api/v1/queue/{id}/dry-run-log
DELETE /api/v1/queue/{id}/dry-run-log
```

A dry run is a job with `task_type` `backup_dry_run`. Its `task_result` (a JSON string) reports what a backup would do:

```json
{ "dry_run": true, "would_backup": 15210, "would_backup_bytes": 5368709120,
  "excluded": 412, "included_sample": ["..."], "excluded_sample": ["..."],
  "full_list": true }
```

- `would_backup_bytes` is the size on disk of what would be backed up, before compression and deduplication.
- `full_list` is `true` when the agent uploaded the full list of included and excluded paths.

Both job detail endpoints (`GET /api/v1/jobs/{job_id}` and `GET /api/v1/clients/{id}/jobs/{job_id}`) carry `dry_run_log`. It is `{"size": 48213, "expires_at": "2026-10-09T08:00:00Z"}` while the full list is kept, and `null` otherwise (always `null` for other job types). A list is kept for one day.

`GET .../dry-run-log` returns the list as `text/plain`, one line per path: `included <path>` or `excluded <path>`. A newline in a path is written as `\n` and a backslash as `\\`. It needs access to the client, and returns `404` once the list is deleted or has expired.

`DELETE .../dry-run-log` deletes the list and returns `{"deleted": true}` (`false` when there was nothing to delete). It needs the **trigger_backup** permission.

Dry run lists need BBS 2.98.6 and agent 2.98.6 or later.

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

The plugin is automatically enabled for the client when a config is created. Creating and updating plugin configs needs an admin token.

**Validation (422).** Create and update refuse a config that breaks these rules, with a message naming the problem. Existing configs that break a rule fail at backup time with the same message.

| Plugin | Rule |
|---|---|
| `shell_hook` | `pre_script` and `post_script` must be an absolute path to a script of your own. A shell, interpreter or system utility (`/bin/sh`, `python3`, `rm` and so on), or anything under a system binary directory such as `/bin`, `/usr/bin` or `/usr/lib`, is refused. |
| `mysql_dump`, `pg_dump`, `mongo_dump` | `extra_options` cannot include an option that makes the dump tool write or load files (`--result-file`, `--tab`, `--plugin-dir`, `--defaults-file`, `--file`, `--out`, `--archive` and similar), or a short option that can write files. |
| `mysql_dump`, `pg_dump`, `mongo_dump` | `dump_dir` must be an absolute path. It cannot be under a system directory such as `/etc`, `/usr`, `/bin` or `/boot`, and cannot be `/`, `/root`, `/var`, `/home`, `/tmp`, `/opt` or `/srv` itself, because its dump files are deleted after each backup. |
| `s3_sync` | `path_prefix` may use letters, digits, `.`, `_` and `-` with `/` between folders, cannot contain empty, `.` or `..` folders, and is 200 characters at most. On a storage location target it cannot start with a number. |

---


#### Update, Delete and Test a Plugin Config — v2.78.0
```
PUT    /api/v1/clients/{id}/plugin-configs/{configId}
DELETE /api/v1/clients/{id}/plugin-configs/{configId}
POST   /api/v1/clients/{id}/plugin-configs/{configId}/test
```

`PUT` takes `{"name": "…", "config": { … }}` and applies only what is present.

**Secret fields are write-only.** Send a value to set it; they are never returned, appearing instead as `{field}_set` booleans. **An omitted or empty field keeps the stored value rather than clearing it** — so saving a form with a blank password box does not wipe the password.

`DELETE` returns `204`, or `409` naming the repositories still using the configuration:

```json
{ "error": "In use by 1 repository/repositories", "reason": "repositories_attached",
  "repositories": [ { "id": 12, "name": "main" } ] }
```

`test` answers immediately for S3 configurations — `{"status":"completed"}` or `502` with the failure. Everything else has to run on the client, so it queues a job and returns `202 {"status":"queued","job_id":N}`; poll it like any other.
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
  "is_default": false,
  "max_concurrent": 1
}
```

`is_default: true` demotes any other existing default. `is_default` defaults to false when omitted.

`max_concurrent` (optional) caps how many jobs touch this location at once: backups, restores, prunes, checks, catalog rebuilds and offsite syncs of the repositories stored there, plus offsite syncs whose destination is this location. `1` keeps a spinning disk sequential. `null`, `0` or omitted means only the global **Max Concurrent Jobs** setting applies, and the value can never be higher than that setting.

**Response (201):**
```json
{
  "id": 2,
  "label": "Secondary Disk",
  "path": "/mnt/extra",
  "max_concurrent": 1,
  "is_default": false
}
```

**Errors:**
- 400 — `label` and `path` required, path must be absolute, path must exist as a directory
- 409 — a storage location already exists at that path
- 422 — `max_concurrent` is not a number or is above the global Max Concurrent Jobs setting

#### Update Local Storage Location
```
PUT /api/v1/storage/{id}
```

Rename a location or make it the default. **The `path` is not editable** — repositories are stored under it, so relocating one is a filesystem operation, not a settings change. Sending a different `path` is rejected rather than ignored.

**Request:** (all fields optional, at least one required)
```json
{
  "label": "Main Array",
  "is_default": true,
  "capacity_bytes": null,
  "max_concurrent": 1
}
```

`is_default: true` demotes any other default. `capacity_bytes` states a capacity for a mount `df` can't measure; `null` or `0` returns it to being measured. `max_concurrent` is the per-location job limit described under create; `null` or `0` clears it. Refreshes `/etc/bbs/allowed-storage-paths`.

**Response:** the location, as in the list, with `capacity_bytes` and `max_concurrent`.

**Errors:**
- 404 — no such location
- 422 — `path` differs from the stored one, `label` is empty, nothing to update, an attempt to unset the default (make another location the default instead), or `max_concurrent` above the global Max Concurrent Jobs setting

#### Delete Local Storage Location
```
DELETE /api/v1/storage/{id}
```

**Unregisters** the location. Borg data on disk is left exactly where it is — the response returns `"data_removed": false` so a client can say so before asking for confirmation.

**Response:**
```json
{"status": "ok", "deleted": 2, "data_removed": false}
```

**Errors:**
- 404 — no such location
- 409 — repositories still live there (the response includes a `repositories` array of their names), the location is the default, or it is the only one left

#### Remote SSH Targets
```
GET    /api/v1/remote-ssh-configs
POST   /api/v1/remote-ssh-configs
GET    /api/v1/remote-ssh-configs/{id}
PUT    /api/v1/remote-ssh-configs/{id}
DELETE /api/v1/remote-ssh-configs/{id}
```

Manage the remote SSH hosts that repositories can be stored on — BorgBase, Hetzner Storage Box, rsync.net, or any plain SSH host with borg installed.

**Create request:**
```json
{
  "name": "Offsite (Hetzner)",
  "provider": "hetzner",
  "remote_host": "u123456.your-storagebox.de",
  "remote_port": 23,
  "remote_user": "u123456",
  "remote_base_path": "./",
  "ssh_private_key": "-----BEGIN OPENSSH PRIVATE KEY-----\n...",
  "borg_remote_path": null,
  "append_repo_name": true,
  "max_concurrent": 2
}
```

`max_concurrent` (optional) caps how many jobs touch this host at once, the same rule as for a local location: `null`, `0` or omitted means only the global **Max Concurrent Jobs** applies, and it can't be higher than that setting. Send it on `PUT` to change it; `null` clears it.

`provider` is one of `borgbase`, `hetzner`, `rsync.net`, or omitted for a plain SSH host. A `*.repo.borgbase.com` hostname is always treated as `borgbase`, since the quota lookup depends on it.

**`ssh_private_key` is write-only.** It is stored encrypted and never returned; responses carry `ssh_private_key_set` (bool) instead. On `PUT`, an absent or empty value leaves the stored key untouched, so a client can round-trip a config it fetched without re-entering the key.

**Response:**
```json
{
  "id": 3,
  "name": "Offsite (Hetzner)",
  "provider": "hetzner",
  "remote_host": "u123456.your-storagebox.de",
  "remote_port": 23,
  "remote_user": "u123456",
  "remote_base_path": "./",
  "borg_remote_path": null,
  "append_repo_name": true,
  "max_concurrent": 2,
  "ssh_private_key_set": true,
  "disk_total_bytes": 1099511627776,
  "disk_used_bytes": 33181138944,
  "disk_free_bytes": 1066330488832,
  "disk_checked_at": "2026-08-18 10:00:03",
  "disk_check_error": null,
  "repository_count": 2,
  "created_at": "2026-08-18 09:14:00"
}
```

Disk figures come from the scheduler's 15-minute poll. BorgBase reports through its API; other hosts use `df`, and a host that refuses `df` (a borg-only shell) leaves the figures null with the reason in `disk_check_error`.

**Errors:**
- 404 — no such config
- 409 — repositories still use this host; the response includes a `repositories` array of their names
- 422 — missing `name` / `remote_host` / `remote_user` / `ssh_private_key`, an unrecognised `provider`, `max_concurrent` above the global Max Concurrent Jobs, or nothing to update

#### Test a Remote SSH Target
```
POST /api/v1/remote-ssh-configs/test         # an unsaved config
POST /api/v1/remote-ssh-configs/{id}/test    # a saved one
```

Opens an SSH connection and asks the far end for its borg version. The unsaved form takes the same body as create (`remote_host`, `remote_user`, `ssh_private_key`, optional `remote_port` and `borg_remote_path`) so a key can be checked before it is stored, rather than discovering it was wrong when a backup fails hours later.

**Response:**
```json
{"status": "ok", "version": "borg 1.4.0", "quota_changed": true}
```
```json
{"status": "error", "error": "Permission denied (publickey)."}
```

Testing a *saved* config re-reads its quota on success, so a host that has just been fixed stops showing stale figures instead of waiting for the next poll. `quota_changed` is absent on the unsaved form.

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
      "can_create_clients": false,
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

`can_create_clients` only matters for non-admin users. When `true`, the user can add clients in the web interface, and each client they add is assigned to them with all five permissions. Creating clients over the API still needs an admin token.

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
  "can_create_clients": true,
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
      "days_of_week": [],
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

#### Day View — v2.74.0
```
GET /api/v1/schedules/day
```

Concrete backup *occurrences* for one day across the whole server — what already ran and what is still coming — rather than the schedule rules `GET /api/v1/schedules` returns. Built for a calendar-style view.

**Query parameters:**
- `date` — `YYYY-MM-DD`, interpreted in the caller's timezone (default: today)
- `client_id` — restrict occurrences to one client

**Response:**
```json
{
  "date": "2026-08-09",
  "timezone": "America/New_York",
  "time_format": "24h",
  "is_today": true,
  "now_minute": 1063,
  "days": [
    { "date": "2026-08-03", "weekday": "Mon", "count": 47, "is_today": false }
  ],
  "clients": [ { "id": 3, "name": "web-01" } ],
  "occurrences": [
    {
      "key": "101@2026-08-09T02:00",
      "plan_id": 101,
      "plan_name": "System nightly",
      "client_id": 3,
      "client_name": "web-01",
      "repository_name": "daily",
      "frequency": "daily",
      "minute_of_day": 120,
      "time_label": "02:00",
      "scheduled_at": "2026-08-09 06:00:00",
      "estimated_duration_seconds": 900,
      "duration_estimated": true,
      "state": "completed",
      "had_warnings": 0,
      "job_id": 9101,
      "started_at": "2026-08-09 06:00:11",
      "completed_at": "2026-08-09 06:19:41",
      "duration_seconds": 1170
    }
  ],
  "interval_schedules": [
    { "plan_id": 140, "plan_name": "Docs", "client_id": 3, "client_name": "web-01", "frequency": "hourly" }
  ]
}
```

**Everything positional is pre-resolved into the caller's timezone**, so a client never has to do timezone arithmetic:

- `minute_of_day` — 0–1439 in `timezone`. Group by `minute_of_day / 60` to build an hour scale; don't derive the hour from a timestamp.
- `time_label` — already formatted for the caller's 12h/24h preference.
- `now_minute` — minutes since midnight, or `null` when `date` isn't today. Draws the "now" line.
- `scheduled_at` — naive UTC, like every other datetime in this API. Use it for ordering, never for the hour.

An occurrence is placed on the day the **viewer** sees it. A schedule declared in another timezone can therefore land on the previous or next day: a 03:15 UTC Wednesday schedule appears on Tuesday at 23:15 for a viewer in `America/New_York`, with `scheduled_at` still the true UTC instant.

`state` is the single field a row renders from:

| `state` | Meaning |
|---|---|
| `queued`, `running` | A job for this occurrence is in the queue now |
| `completed`, `failed`, `cancelled` | It ran; `job_id` links to the job detail |
| `upcoming` | Scheduled later than now, or on a future day |
| `missed` | Its time has passed and no job was ever created |

`days` covers the Monday–Sunday week containing `date` with per-day counts, and `clients` lists every client that has a schedule. Neither is narrowed by `client_id`, so a filter UI doesn't shift underneath the user. `interval_schedules` holds `10min`/`15min`/`30min`/`hourly` plans, which are too dense to place on a day list. Monthly plans appear only on the day they fall.

> **Note:** changing a user's profile timezone only changes how times are *displayed*. It never moves a schedule — a 02:00 New York backup keeps running at 02:00 New York and simply shows as 15:00 to a viewer in Tokyo.

---

### Monitoring

#### Monitoring Access

Settings → API has a Monitoring section (BBS 2.97.0 and later) that controls who can read `GET /metrics`, `GET /api/v1/metrics` and `GET /api/v1/health`. See [[Settings]]. Monitoring is off by default.

**With monitoring off**, `/api/v1/metrics` and `/api/v1/health` need an admin token, as they always have, and `/metrics` returns `404`.

**With monitoring on:**

- Callers are admitted by address. The setting holds a list of allowed ranges (CIDR), and each range says whether a token is required. A caller outside every range gets `403`: `Monitoring access denied for 203.0.113.9. Add it to the allowed ranges in Settings → API.`
- Where a range requires a token, send a **monitoring token** or an admin token as `Authorization: Bearer …`. Monitoring tokens are created in Settings → API. They are read-only and open only the monitoring endpoints; any other endpoint rejects them.
- An admin token on `/api/v1/metrics` or `/api/v1/health` is still accepted from any address, so existing automation keeps working.
- Requests are rate-limited per address (12 per minute by default, set in the same section). Over the limit the response is `429` with `Retry-After: 60`.
- Behind a reverse proxy, list the proxy under trusted proxies so BBS reads the caller's address from `X-Forwarded-For`. The header is ignored from any other address.

#### Prometheus Metrics
```
GET /metrics
```

The same data as the metrics snapshot below, in the Prometheus text exposition format (`text/plain; version=0.0.4`). Only available with monitoring turned on.

#### Metrics Snapshot
```
GET /api/v1/metrics
```

A single machine-readable snapshot for health checks, dashboards and time-series tools. Timestamps are returned both as datetime strings and unix epochs so a collector can consume them without parsing.

```json
{
  "generated_at": "2026-08-09T12:00:00-04:00",
  "clients": { "total": 12, "online": 11, "offline": 1, "error": 0, "setup": 0 },
  "queue": { "queued": 0, "running": 1 },
  "backup_jobs_total": [ { "status": "completed", "count": 4821 } ],
  "plans": [
    { "id": 5, "client_id": 3, "name": "daily",
      "last_success_at": "2026-08-09 06:19:41", "last_success_ts": 1786371581,
      "last_success_duration_seconds": 1170, "last_success_bytes": 5368709120 }
  ],
  "repositories": [
    { "id": 12, "client_id": 3, "name": "main", "storage_type": "local", "size_bytes": 128849018880 }
  ]
}
```

`last_success_ts` is the field to alert on — "no successful backup in N hours" is the check most people actually want.

#### Health — v2.78.0
```
GET  /health              (no credentials)
GET  /api/v1/health       (token)
```

For monitoring. The two differ on purpose: `/health` is a liveness probe with no detail, safe to expose and cheap enough to poll every few seconds; `/api/v1/health` is the full picture and needs a token.

```
GET /health  →  {"status":"ok"}          200, or 503 when the app cannot serve
```

```json
GET /api/v1/health
{
  "status": "warning",
  "version": "2.78.0",
  "checked_at": "2026-08-11T06:29:23-04:00",
  "problems": ["clients: 1 of 24 client(s) offline"],
  "checks": {
    "database":    { "status": "ok", "message": "Reachable" },
    "scheduler":   { "status": "ok", "message": "Running", "last_run": "…", "seconds_ago": 14 },
    "storage":     { "status": "ok", "message": "2 location(s) with space available",
                     "locations": [ { "name": "Default", "status": "ok", "used_percent": 62.4,
                                      "total_bytes": 0, "free_bytes": 0 } ] },
    "catalog":     { "status": "ok", "message": "Reachable" },
    "clients":     { "status": "warning", "message": "1 of 24 client(s) offline",
                     "counts": { "online": 23, "offline": 1, "error": 0, "setup": 0 } },
    "backups":     { "status": "warning",
                     "message": "1 client(s) overdue: laptop-04 (59h, allows 48h)",
                     "overdue_clients": 1,
                     "overdue": [ { "client_id": 19, "client": "laptop-04",
                                    "last_success": "2026-08-13 16:24:21",
                                    "hours_since": 59, "allowed_hours": 48 } ],
                     "default_overdue_hours": 48,
                     "failed_24h": 0, "stalled": 0, "in_queue": 2 },
    "maintenance": { "status": "ok", "message": "Off", "enabled": false }
  }
}
```

Each check is `ok`, `warning` or `critical`, and the overall status is the worst of them. **The HTTP status follows it: 200 for ok and warning, 503 for critical** — so a check that only reads the status code still alerts on the things that stop backups and stays quiet for the things that don't.

What raises each:

| Check | Warning | Critical |
|---|---|---|
| scheduler | 5 minutes late | 15 minutes late, or never run |
| storage | 85% full | 95% full |
| database | — | not reachable |
| catalog | not reachable (browsing and restore only) | — |
| clients | offline or reporting an error | — |
| backups | a client overdue for a successful backup, or jobs with no progress past the stall timeout | — |
| maintenance | maintenance mode left on | — |

Storage thresholds default to 85 and 95 percent; override with the `health_storage_warn_percent` and `health_storage_critical_percent` settings.

##### The `backups` check — v2.91.0

This used to warn whenever any backup had failed in the last 24 hours, which made the endpoint unusable for a fleet containing anything that gets switched off: a laptop away for the weekend fails its scheduled runs, and the endpoint went yellow every Monday.

It now asks, per client, whether that machine has gone longer than **its profile allows** without a *successful* backup — see [[Client Profiles]]. Two weeks for laptops, a day for a database server, falling back to the `backup_overdue_hours` setting (default 48).

- `overdue[]` names each client that is past its allowance, with `client_id` so a row can link straight to `GET /api/v1/clients/{id}`, how long it has been, and what it was allowed.
- **`failed_24h` no longer affects the status.** It is still reported and still accurate, but a failure inside a client's allowance is exactly what the allowance is for. Anything that raises an alert from that number will disagree with `status`.
- `stalled` still warns on its own — a job making no progress is a different problem from a client that is switched off.
- Clients with **no enabled backup plan** are excluded. One of those is not overdue, it is unconfigured.

This is deliberately more than "is the web app up" — agents keep backing up on their own poll, so a dead scheduler leaves the site perfectly responsive while every server-side job silently stops being queued.

#### Server Stats — v2.91.1
```
GET /api/v1/server-stats
```

CPU, memory, network and disk for the machine BBS runs on. **Admin-only** (403 otherwise).

Its own endpoint rather than more keys on `/api/v1/dashboard`, for the reason the web splits them: this is the part worth polling on a short timer, and it shells out to read the system.

```json
{
  "cpu":     { "percent": 27.8, "load_1min": 1.11, "cores": 4 },
  "memory":  { "percent": 8, "used_bytes": 2679644160, "total_bytes": 33656217600 },
  "network": { "rx_bytes_per_sec": 42220, "tx_bytes_per_sec": 5673 },
  "partitions": [
    { "mount": "/",         "used_bytes": 59654615040,   "total_bytes": 209064382464,  "percent": 30 },
    { "mount": "/var/bbs",  "used_bytes": 4219641307136, "total_bytes": 5283294392320, "percent": 84 }
  ],
  "featured_mount": "/var/bbs"
}
```

- **Numbers, not formatted strings.** The web's equivalent formats server-side because its JavaScript only swaps text; anything drawing a meter needs the figures.
- `network` values are **`null`**, not `0`, when throughput cannot be read on the host — so "idle" and "unavailable" stay distinguishable. Render a dash rather than "0 B/s" for null.
- `memory.percent`, `memory.used_bytes` and `memory.total_bytes` follow the same rule: `null` when the server cannot read its memory figures.
- `featured_mount` is the partition worth showing first: the default storage location in hosted mode, else `/var/bbs`, else `/`. It is sent rather than described so a client doesn't reimplement that fallback and pick a different one.
- A partition that `df` lists but cannot be measured in bytes returns `null` byte figures with `percent` still filled, so a meter can render either way.

---

#### Fleet Summary
```
GET /api/v1/summary
```

Every client with its plans and each plan's most recent backup result, nested — one request instead of fanning out per client.

```json
{
  "clients": [
    { "id": 3, "name": "web-01", "status": "online",
      "backup_plans": [
        { "id": 5, "name": "daily", "enabled": true,
          "repository_id": 12, "repository_name": "main",
          "last_backup": { "job_id": 9101, "result": "completed",
                           "duration_seconds": 1170,
                           "queued_at": "...", "started_at": "...", "completed_at": "..." } }
      ] }
  ]
}
```

`last_backup` is `null` for a plan that has never run.

---

### Dashboard

#### Dashboard Summary — v2.73.0
```
GET /api/v1/dashboard
```

Everything a status screen needs in one round trip, scoped to the caller's clients.

**Response:**
```json
{
  "clients": { "total": 12, "online": 11, "offline": 1, "error": 0, "setup": 0 },
  "jobs": { "running": 2, "queued": 3, "failed_24h": 1, "completed_24h": 47 },
  "storage": { "used_bytes": 0, "total_bytes": 0, "locations": 2 },
  "active": [
    { "id": 88, "client": "web-01", "client_id": 3, "repo": "daily",
      "task_type": "backup", "status": "running",
      "bytes_processed": 0, "bytes_total": 0,
      "files_processed": 0, "files_total": 0, "started_at": "..." }
  ],
  "notifications_unread": 4,
  "maintenance_mode": false,
  "updates": { "server_available": false, "agents_outdated": 3 },

  "archives": {
    "recovery_points": 912,
    "original_bytes": 171639683998541,
    "deduplicated_bytes": 4178435768320,
    "on_disk_bytes": 4226652281692,
    "dedup_savings_percent": 97.5,
    "last_backup_at": "2026-08-16 11:42:07"
  },

  "jobs_24h": [
    { "hour": "2026-08-15 13:00:00", "backup": 5, "restore": 0, "s3_sync": 0, "failed": 0 },
    { "hour": "2026-08-15 14:00:00", "backup": 1, "restore": 0, "s3_sync": 0, "failed": 0 }
  ],

  "generated_at": "2026-08-09T12:00:00-04:00"
}
```

`updates` is **admin-only** and is `null` for everyone else. It exists so a client can show an "upgrade available" indicator without a second request. Where both are set, treat a server update as taking precedence over the agent count — that's what the web UI does.

**`archives`** — v2.91.1. Totals for the caller's clients, for a "backup summary" panel.

- `on_disk_bytes` is what the repositories occupy, which is *not* the sum of `deduplicated_bytes`: compaction and pruning move one without the other, so expect them to differ by a percent or so.
- `dedup_savings_percent` is computed and clamped server-side at 99.9. Rounding can otherwise reach 100 while dedup is still non-zero, and "100% saved" reads as a bug. Use the number rather than dividing, so every client rounds identically.
- `last_backup_at` is null on an install that has never completed one.

**`jobs_24h`** — v2.91.1. Twenty-four hourly buckets for a bar chart, oldest first.

- **Always 24 entries**, including hours with nothing in them. A chart with gaps is a different shape from a chart with zeroes, and filling the gaps client-side means re-deriving them against a clock the client does not share with the server.
- `hour` is the naive-UTC datetime the bucket starts, like every other datetime in this API.
- A **failed** job is counted in `failed` only, never also in its own type — the four series are meant to stack, and counting a job twice would overstate the bar.
- Note this counts *failed jobs*. The web dashboard's red bars are a different measure: unresolved `error` rows in the server log, so that chart agrees with the "Errors (24h)" tile and the log page it links to (#240). The two will not match, and neither is wrong.

---

### Notifications

#### List Notifications — v2.73.0
```
GET /api/v1/notifications
```

Same visibility rules as the web notification bell: global notifications, the caller's own, and client-scoped ones for clients they can access.

**Query parameters:** `limit` (default 50, max 200), `offset`

**Response:**
```json
{
  "notifications": [
    { "id": 91, "agent_id": 3, "level": "critical", "title": "Backup failed",
      "message": "...", "occurrence_count": 2,
      "read_at": null, "resolved_at": null, "created_at": "..." }
  ],
  "unread": 4,
  "limit": 50,
  "offset": 0
}
```

#### Mark Read — v2.73.0
```
POST /api/v1/notifications/{id}/read
POST /api/v1/notifications/read-all
```

---

### Catalog & Restore

#### Browse Archive Files — v2.73.0
```
GET /api/v1/clients/{id}/repositories/{repo_id}/archives/{archive_id}/files
```

Paginated catalog browse. Archives routinely hold millions of rows, so this is keyset-paginated rather than offset-paginated.

**Query parameters:**
- `path` — directory prefix to list (default: the archive root)
- `limit` — page size
- `cursor` — opaque cursor from the previous page's `next_cursor`

**Response:**
```json
{
  "path": "/var/www",
  "dirs": ["/var/www/html", "/var/www/logs"],
  "files": [
    { "file_name": "index.php", "path": "/var/www/index.php", "file_size": 4096, "mtime": "2026-05-30 20:34:33" }
  ],
  "next_cursor": "aW5kZXgucGhw"
}
```

`next_cursor` is present only while more rows exist — pass it back as `cursor` for the next page. **Directories are returned on the first page only** (when `cursor` is unset); subsequent pages contain files alone.

Since **v2.78.0** the response also carries the catalog's state, so an archive that has not been catalogued yet is distinguishable from one that is genuinely empty:

```json
{ "catalog": { "status": "pending", "synced_at": null, "job_id": 4188 } }
```

`ready` · `pending` (still building — `job_id` is set when a rebuild is already queued) · `unavailable` (the catalog engine is not reachable; browsing and search are unavailable, backups are unaffected). Request a rebuild with `POST .../repositories/{repo_id}/catalog/sync`.

#### Restore Files — v2.73.0
```
POST /api/v1/clients/{id}/restore
```

Queues a file restore. Requires the **restore** permission on the client.

**Request:**
```json
{
  "archive_id": 812,
  "paths": ["/var/www/html", "/etc/nginx/nginx.conf"],
  "destination": "/restore/2026-08-09"
}
```

**Response:** the queued job, so the caller can poll `GET /api/v1/jobs/{id}` for progress.

#### Search the Catalog — v2.78.0
```
GET /api/v1/clients/{id}/catalog/search?q=nginx.conf&archive_id=88&limit=100
```

Finds files without walking the tree — the practical way to locate something when you don't know the path. Reads the pre-built catalog, so it is a lookup rather than a scan of the archive.

`archive_id` is optional; omitted searches **every** restore point, which answers "which backup still has this file?".

```json
{
  "results": [
    { "file_path": "/etc/nginx/nginx.conf", "file_name": "nginx.conf",
      "file_size": 2048, "mtime": "2026-08-09 20:34:33",
      "archive_id": 88, "archive_name": "plan12-2026-08-09_02-00-01" }
  ],
  "truncated": false,
  "catalog": { "status": "ready" }
}
```

`truncated` is accurate rather than inferred — the query fetches one row more than requested. `limit` defaults to 100, maximum 200.

#### Download a Selection — v2.78.0
```
POST /api/v1/clients/{id}/download
```

Extracts a selection and streams it back as a `.tar.gz`. Requires the **restore** permission. This is the same extraction the web page performs.

**Request:** `{"archive_id": 88, "paths": ["/etc/nginx", "/var/www/site"]}` — empty `paths` takes the whole archive.

Errors are JSON and arrive **before** streaming begins; once the body is flowing the status has already been sent. When the server's staging area can't hold the selection it returns `507` with the figures:

```json
{ "error": "Not enough space to prepare this download…",
  "reason": "insufficient_space",
  "needed_bytes": 184549376, "free_bytes": 52428800 }
```

#### Database Connectors — v2.78.0
```
GET /api/v1/clients/{id}/db-connectors
```

The database configurations a restore can target. Credentials are never returned.

```json
{ "connectors": [ { "id": 3, "name": "Primary MySQL", "type": "mysql",
                    "host": "localhost", "port": 3306, "database": "app" } ] }
```

`type` is `mysql`, `postgres` or `mongo`.

#### Restore a Database — v2.78.0
```
POST /api/v1/clients/{id}/restore-db
```

One endpoint for every engine — the connector's type decides which task runs. Requires the **restore** permission.

```json
{ "connector_id": 3, "archive_id": 88,
  "databases": [ { "name": "app_db", "mode": "replace" },
                 { "name": "wordpress", "mode": "rename", "target_name": "wordpress_copy" } ] }
```

`mode` is `replace` or `rename`; `target_name` applies to `rename` and is sanitised server-side. Returns `202 {"job_id": 4212, "task_type": "restore_mysql", "status": "queued"}`.

Restoring from an archive that holds no dumps returns `409`. Use the databases endpoint above to see what a restore point contains.

---

## Session API

Endpoints for signing a *user* in, rather than using a pre-minted admin token. Anything that can hold a bearer token can use them.

### Discover a Server — v2.73.0
```
GET /api/v1/auth/discover
```

Unauthenticated. Confirms a hostname really is a BBS server and reports which sign-in methods it offers, so a client can render the right controls before asking for a password.

**Response:**
```json
{
  "product": "Borg Backup Server",
  "server_name": "Acme Backups",
  "version": "2.74.0",
  "api_version": 1,
  "local_login_enabled": true,
  "oidc_enabled": true,
  "oidc_button_label": "Login with SSO",
  "logo_url": "/branding/icon/180",
  "default_theme": "dark"
}
```

Returns nothing an anonymous visitor can't already see on the login page. Rate limited.

### Sign In — v2.73.0
```
POST /api/v1/auth/login
```

**Request:**
```json
{ "username": "jsmith", "password": "...", "device_name": "Ops phone", "device_id": "5F2C..." }
```

`device_id` is a stable identifier the client generates once and keeps. Signing in again from the same device replaces that device's previous token instead of accumulating rows.

**Response (signed in):**
```json
{
  "status": "ok",
  "token": "bbs_tok_...",
  "expires_at": null,
  "user": { "id": 1, "username": "jsmith", "email": "jsmith@example.com",
            "role": "admin", "timezone": "America/New_York",
            "time_format": "12h", "theme": "dark", "all_clients": true }
}
```

**Response (two-factor required):**
```json
{ "status": "2fa_required", "challenge": "<opaque>", "expires_in": 300 }
```

**Errors:** `401` bad credentials · `403` local login disabled · `429` rate limited (5 attempts / 5 minutes, same limiter as the web form).

When the server has "Require 2FA" on (`force_2fa`) and a local account has not set up two-factor authentication yet, the password alone does not get a token. The response is `403`:

```json
{ "error": "Two-factor authentication is required on this server. Set it up in the web interface first.",
  "code": "2fa_setup_required" }
```

SSO accounts are not affected. This applies from BBS 2.98.3.

### Complete Two-Factor — v2.73.0
```
POST /api/v1/auth/2fa
```

The `challenge` is the credential; it is single-use and expires in 300 seconds.

**Request:**
```json
{ "challenge": "<opaque>", "code": "123456", "device_name": "...", "device_id": "..." }
```

`code` is either a 6-digit TOTP or an `XXXX-XXXX` recovery code. On success the response matches the login success shape, plus `recovery_codes_remaining` when a recovery code was spent.

**Errors:** `401` bad code · `410` challenge expired or already used · `429` rate limited.

### Single Sign-On — v2.73.0
```
GET  /api/v1/auth/oidc/start?device_id=...&device_name=...&redirect=...
POST /api/v1/auth/oidc/exchange
```

SSO is brokered by the server, so **no identity-provider configuration changes are needed** — BBS remains the confidential OIDC client and the calling client never becomes a second one.

Open `oidc/start` in a system browser. After the provider returns, the server redirects to the client's registered scheme with a one-time code (60s, single use), which is exchanged over TLS for the real token:

```json
{ "code": "...", "state": "...", "device_id": "...", "device_name": "..." }
```

The extra hop keeps the long-lived token out of a redirect URL, which is not a private channel on most platforms. `redirect` must be an allow-listed application scheme; anything else is rejected rather than followed.

### Session Management — v2.73.0

| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/auth/me` | The current user plus `capabilities.{is_admin, all_clients}`. Use it on start-up to validate a stored token. |
| POST | `/api/v1/auth/logout` | Deletes the calling token. Always `204`, even if already gone. |
| GET | `/api/v1/auth/sessions` | This user's session tokens: `id`, `device_name`, `created_at`, `last_used_at`, `last_seen_ip`, `current`. |
| DELETE | `/api/v1/auth/sessions/{id}` | Revokes one — including remotely wiping a lost device. |

### Push Registration — v2.73.0
```
POST   /api/v1/push/register
DELETE /api/v1/push/register
```

Registers a device for push notification of backup failures.

**Request:** `{device_id, push_token, platform, device_name, events}` — `apns_token` is accepted as an alias for `push_token`. `events` selects which notifications this device receives; omitted, it defaults to failures only.

#### Registered Devices — v2.78.0
```
GET   /api/v1/push/devices?device_id=…
PATCH /api/v1/push/devices/{device_id}
```

The calling user's own devices — not admin data, and scoped to that user.

```json
{ "devices": [ { "device_id": "…", "device_name": "Ops phone", "platform": "ios",
                 "events": { "backup_failed": true, "backup_warning": false },
                 "enabled": true, "created_at": "…", "updated_at": "…",
                 "is_current": false } ] }
```

`is_current` marks the device whose id was passed as the `device_id` query parameter — a session token is per-user, not per-device, so that parameter is the only way the server can tell which handset is asking. Push tokens are never returned.

`PATCH` takes `{"events": {…}}` or `{"enabled": false}` and returns the updated device. Disabling keeps the registration and stops delivery.

---

## My Profile

The account settings of the **calling user**. Available since **v2.74.0**. Every endpoint works with either token kind and needs no special role — a user administers their own account.

### Get Profile
```
GET /api/v1/profile
```

**Response:**
```json
{
  "user": {
    "id": 1, "username": "admin", "email": "admin@example.com",
    "role": "admin", "all_clients": true,
    "timezone": "America/New_York", "time_format": "24h", "theme": "dark",
    "auth_provider": "local",
    "created_at": "2026-02-07 14:22:10"
  },
  "storage_alerts": { "mode": "percent", "value": 90 },
  "two_factor": { "enabled": true, "enabled_at": "2026-03-01 09:00:00", "recovery_codes_remaining": 6 },
  "reports": { "enabled": true, "hour": 6, "frequency": "daily", "day": 1, "smtp_enabled": true }
}
```

`auth_provider` is `local` or `oidc`. SSO accounts have no password, so password-backed actions (password change, 2FA disable, recovery-code regeneration) return `400` for them.

### Update Profile
```
PATCH /api/v1/profile
```

Partial — send only what changed. Returns the updated `user` object.

```json
{ "email": "...", "timezone": "America/Denver", "time_format": "24h", "theme": "dark" }
```

**Errors:** `422` for an unknown timezone, an invalid `time_format`/`theme`, or an email already in use.

> Changing `timezone` affects **display only**. Schedules keep their own declared timezone and their own next run — a timezone change never moves when a backup fires.

### Timezone List
```
GET /api/v1/profile/timezones
```

Every zone with the offset **in effect now**, so a client with no timezone database can render and sort a picker.

```json
{
  "timezones": [
    { "id": "America/New_York", "label": "New York", "region": "America",
      "offset_minutes": -240, "offset_label": "GMT-4" }
  ],
  "detected": null
}
```

### Change Password
```
POST /api/v1/profile/password
```

```json
{ "current_password": "...", "new_password": "..." }
```

Minimum 6 characters. **Changing the password revokes the user's other session tokens** and reports how many; the calling token stays alive, so the client that made the change is not signed out of itself.

```json
{ "status": "ok", "other_sessions_revoked": 3 }
```

**Errors:** `401` wrong current password · `422` new password too short.

### Low-Storage Alerts
```
PUT /api/v1/profile/storage-alerts
```

```json
{ "mode": "percent", "value": 90 }
```

`mode` is `percent`, `gb_free` or `disabled`. `value` is clamped to 1–100 for `percent`, and ≥1 otherwise.

### Two-Factor Authentication

| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/api/v1/profile/2fa/setup` | — | `{ "secret": "...", "otpauth_uri": "otpauth://totp/...", "expires_in": 600 }` |
| POST | `/api/v1/profile/2fa/enable` | `{ "code": "123456" }` | `{ "recovery_codes": ["ABCD-1234", ...] }` |
| POST | `/api/v1/profile/2fa/disable` | `{ "password": "..." }` | `{ "status": "ok" }` |
| POST | `/api/v1/profile/2fa/recovery-codes` | `{ "password": "..." }` | `{ "recovery_codes": [...] }` |

- `setup` returns the **`otpauth` URI, not a rendered QR image**, so a client can draw its own QR and offer the key for manual entry.
- The pending enrolment secret is held **server-side** for 10 minutes. `enable` therefore needs only the `code` — it never trusts a secret sent back by the client. Enabling after that window returns `410`.
- **Recovery codes are shown once and cannot be retrieved again.** Capture them from the response.
- Regenerating recovery codes requires the account password, unlike the web page — an unlocked device should not be able to rotate them silently.

### Reports

| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/profile/reports` | Preferences, `smtp_enabled`, and recent reports |
| PUT | `/api/v1/profile/reports/preferences` | `{enabled, hour, frequency, day}` |
| GET | `/api/v1/reports/{id}` | The stored report data |
| POST | `/api/v1/reports/generate` | Generates one now; returns `{"id": 13}` |
| POST | `/api/v1/reports/{id}/email` | Optional `{"email": "..."}`; defaults to the caller |

`hour` is 0–23 **in the user's timezone**; `day` is 0–6 with Sunday = 0 and only applies when `frequency` is `weekly`.

`GET /api/v1/reports/{id}` returns the report's structured data rather than rendered HTML, so a client can present it natively. **It is filtered to the clients the caller can access** — the stored report covers every client on the server, and the summary is recomputed over the caller's own scope. Whole-server storage figures are included for admins only.

---

## Server Settings

Server-wide configuration, so **every endpoint in this section is admin-only** and returns `403` otherwise.

Three rules hold throughout:

1. **`PATCH` is genuinely partial.** Only keys present in the body are written; absent keys are left alone. A client can save one section without round-tripping fields it never displayed.
2. **Values are typed.** The settings store keeps everything as strings; the API casts on the way out, so `"1"` becomes `true` and `"587"` becomes `587`.
3. **Secrets are write-only.** Send a value to set it, omit it to keep the stored one. Secrets are never returned — they appear as `*_set` booleans instead.
4. **Values are effective, not raw.** A setting that has never been saved is returned as the default the server actually uses, not as `0`/`false`. What you read is what will happen.

### Get All Settings
```
GET /api/v1/settings
```

Returns all four sections at once.

```json
{
  "general": {
    "max_queue": 4, "s3_max_concurrent": 4, "agent_poll_interval": 30, "stall_timeout_minutes": 120,
    "agent_offline_notify_minutes": 30, "auto_retry_failed_backups": true,
    "auto_retry_max_attempts": 3, "auto_update_agents": false,
    "job_offline_grace_minutes": 5, "auto_retry_backoff_minutes": 5,
    "precount_files": true,
    "auto_compact_day": 0, "auto_compact_hour": 3,
    "self_backup_enabled": true, "self_backup_catalogs": false, "self_backup_retention": 14,
    "maintenance_mode": false, "debug_mode": false, "default_theme": "dark",
    "server_host": "backup.example.com", "url_protocol": "https", "ssh_port": 22,
    "session_timeout_hours": 24, "notification_retention_days": 30,
    "storage_alert_threshold": 90,
    "force_2fa": false, "telemetry_opt_out": false
  },
  "email": {
    "smtp_host": "mail.example.com", "smtp_port": 587, "smtp_user": "bbs@example.com",
    "smtp_secure": "tls", "smtp_from": "bbs@example.com", "smtp_pass_set": true,
    "inapp_notify_success_events": false,
    "email_on_backup_failed": true, "email_on_backup_warning": true,
    "email_on_agent_offline": true, "email_on_storage_low": true,
    "email_on_missed_schedule": false,
    "apprise_urls": "", "apprise_on_backup_failed": true,
    "apprise_on_backup_warning": false, "apprise_on_agent_offline": true,
    "apprise_on_storage_low": true, "apprise_on_missed_schedule": false,
    "email_on_repo_locked": true, "apprise_on_repo_locked": true
  },
  "auth": {
    "oidc_enabled": false, "oidc_provider_url": "", "oidc_client_id": "",
    "oidc_client_secret_set": false, "oidc_redirect_url": "",
    "oidc_scopes": "openid profile email", "oidc_button_label": "Sign in with SSO",
    "oidc_new_user_policy": "deny", "oidc_template_user_id": null,
    "oidc_logout_enabled": false
  },
  "branding": {
    "login_theme": "dark", "icon_url": "/branding/icon/180",
    "app_icon_url": null, "login_logo_url": null,
    "navbar_icon_set": true, "login_logo_set": false
  }
}
```

### Update a Section
```
PATCH /api/v1/settings/{section}
```

`section` is `general`, `email`, `auth` or `branding`. Returns the updated section.

```
PATCH /api/v1/settings/general
{ "maintenance_mode": true, "max_queue": 6 }
```

Write-only secrets: `smtp_pass` on the `email` section, `oidc_client_secret` on `auth`. Send either to set it; omit it to leave the stored value alone.

`s3_max_concurrent` is the most offsite sync and offsite restore jobs that run at once (default 4, `0` for no limit). Jobs above the limit wait without holding up backups or prunes.

`server_host` must be a hostname or IP address, optionally with `:port`. Anything else returns `422`: `server_host must be a hostname or IP address, optionally with :port`. The per-client `server_host_override` on `PUT /api/v1/clients/{id}` follows the same rule, without a port.

**Changing `server_host` has side effects.** Repository paths bake the host in at creation time, so changing it rewrites the repository paths of every client without a per-client host override, and rewrites `APP_URL`. The response reports what happened:

```json
{ "general": { "...": "..." }, "side_effects": { "repo_paths_rewritten": 24 } }
```

### Send a Test Email
```
POST /api/v1/settings/email/test
```

Optional `{"to": "..."}`; defaults to the caller's address. Returns `{"status":"ok"}`, `409` if SMTP isn't configured, or `502` with the failure.

---

### Client Profiles

A profile is a named kind of machine — Laptops, DB Servers, Registers — carrying the settings a new client of that kind starts with. See [[Client Profiles]] for what they are and how they behave.

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/v1/client-profiles` | — | profiles, each with `client_count` |
| POST | `/api/v1/client-profiles` | profile fields | the created profile, `201` |
| GET | `/api/v1/client-profiles/{id}` | — | one profile, plus `apply_impact` |
| PATCH | `/api/v1/client-profiles/{id}` | partial | the updated profile |
| DELETE | `/api/v1/client-profiles/{id}` | — | `204`; `409` on the default profile |
| POST | `/api/v1/client-profiles/{id}/apply` | `{"confirm": true}` | what was overwritten |

```json
{
  "id": 4, "name": "Laptops", "description": "Field machines that sleep mid-backup",
  "is_default": false, "template_id": 3, "template_name": "Minimal (System Config)",
  "schedule": { "frequency": "weekly", "times": "23:30",
                "timezone": null, "timezone_effective": "UTC",
                "day_of_week": 6, "day_of_month": null },
  "retention": { "minutes": 0, "hours": 0, "days": 9, "weeks": 2, "months": 6, "years": 0 },
  "failure_handling": {
    "max_retry_attempts": null, "give_up_after_minutes": 45,
    "retry_backoff_minutes": null, "backup_overdue_hours": 336
  },
  "failure_handling_effective": {
    "max_retry_attempts": 3, "give_up_after_minutes": 45,
    "retry_backoff_minutes": 5, "backup_overdue_hours": 336
  },
  "client_count": 12
}
```

`failure_handling` is what the profile stores, where `null` means "follow the server-wide setting" in `GET /api/v1/settings`. `backup_overdue_hours` is how long a client of this kind may go without a successful backup before `GET /api/v1/health` reports it overdue — two weeks for a laptop, a day for a server. `failure_handling_effective` is what will actually be used. Retention counts are per interval; `0` keeps none, `-1` keeps every one.

`schedule.timezone` — v2.91.1 — is the zone the run hours are stated in. `null` means the server's own zone, and `timezone_effective` is what an apply would actually write onto each schedule. It exists because a schedule stores its own timezone: without it, applying one profile wrote the same `01:00` into schedules that each read it differently, and the same profile appeared to run hours apart on different clients (#411).

`PATCH` updates the model only and deliberately leaves existing clients alone. The exception is failure handling, which is read live — change it and every client in the profile is treated with the new patience straight away.

**Apply is destructive.** It overwrites directories, excludes, options, retention and each schedule's frequency, run times and timezone on every client in the profile, leaving repository, plugins and existing archives alone. It requires `{"confirm": true}`; without it the call returns `422` and the impact instead:

```json
{
  "error": "confirm must be true — this overwrites settings on every client in the profile",
  "apply_impact": { "clients": 12, "plans": 14, "schedules": 14 }
}
```

`GET` on a single profile returns the same `apply_impact`, so the numbers can be shown before the user commits. Every apply is written to the server log. There is no undo.

Clients carry `client_profile_id` and `client_profile_name` in `GET /api/v1/clients` and `GET /api/v1/clients/{id}`, `POST /api/v1/clients` accepts `client_profile_id` to create one in a profile, and `PUT /api/v1/clients/{id}` accepts it to move one. New plans start from the client's profile (see [Create Plan](#create-plan)).

---

### Push Notification Service

Whether this install is opted in to the push notification service, which brokers delivery to mobile devices. Distinct from `POST /api/v1/push/register`, which registers one *device*; this is the install-wide opt-in that has to happen first.

```
GET /api/v1/settings/push
PUT /api/v1/settings/push
```

```json
{
  "push": {
    "enabled": true,
    "relay_url": "https://push.borgbackupserver.com",
    "registered": true,
    "server_id": "srv_dc8e8e3138af0f6a"
  }
}
```

`enabled` is the administrator's choice; `registered` is whether the install actually holds relay credentials. They can differ, and enabled-but-unregistered is the state worth showing.

`PUT` takes `{"enabled": true|false, "relay_url": "https://…"}`. `enabled` is required (`422` otherwise); `relay_url` is optional and must be https (`422` otherwise).

Turning it on is not simply a value being written — it registers this install with the relay, which is the first thing that ever leaves the server on its behalf. That is why it has its own endpoint rather than being a key inside a section `PATCH`, where a bulk save could enable it by accident.

| Outcome | Status | Body |
|---|---|---|
| Disabled | 200 | `push.enabled: false`; nothing further is sent to the service |
| Enabled and registered | 200 | `registered_ok: true` and a `message` |
| Enabled, registration failed | 502 | `registered_ok: false` and a `message` explaining why |

On failure the flag is deliberately left **on**, so a transient problem is retryable rather than silently reverting.

---

### Notification Services

Apprise notification targets — Discord, Slack, Telegram, ntfy and many others. Not to be confused with push notification to a mobile device, which is `POST /api/v1/push/register`.

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/v1/notification-services` | — | services + event types |
| POST | `/api/v1/notification-services` | `{name, apprise_url, events, enabled}` | the created service |
| PATCH | `/api/v1/notification-services/{id}` | partial | the updated service |
| DELETE | `/api/v1/notification-services/{id}` | — | `204` |
| POST | `/api/v1/notification-services/{id}/test` | — | `{"status":"ok"}` or `502` |

```json
{
  "services": [
    { "id": 3, "name": "Ops Slack", "service_type": "slack", "enabled": true,
      "url_hint": "slack://...T0A1B",
      "events": { "backup_failed": true, "backup_completed": false },
      "last_used_at": "...", "created_at": "..." }
  ],
  "event_types": {
    "backup_completed": "Backup Completed",
    "backup_warning": "Backup Completed with Warnings",
    "backup_failed": "Backup Failed",
    "restore_completed": "Restore Completed",
    "restore_failed": "Restore Failed",
    "agent_offline": "Client Offline",
    "agent_online": "Client Online",
    "repo_check_failed": "Check Failed",
    "repo_compact_done": "Compact Done",
    "repo_locked": "Repository Locked",
    "storage_low": "Storage Low",
    "certificate_expiring": "SSL Certificate Expiring",
    "s3_sync_failed": "Offsite Sync Failed",
    "s3_sync_done": "Offsite Sync Done",
    "missed_schedule": "Missed Schedule"
  }
}
```

- **`apprise_url` is a secret** — it embeds a webhook credential and is never returned. `url_hint` is a redacted form for telling two targets apart. Sending an empty `apprise_url` on a `PATCH` keeps the stored one; it never clears it.
- `service_type` is derived server-side from the URL scheme.
- `event_types` ships with the response rather than being hard-coded in a client — the list has grown more than once, and a stale copy silently drops new events from an editor.

---

### Backup Templates

Reusable plan definitions.

| Method | Path | Body |
|---|---|---|
| GET | `/api/v1/backup-templates` | — |
| POST | `/api/v1/backup-templates` | `{name, description, directories, excludes, advanced_options}` |
| PATCH | `/api/v1/backup-templates/{id}` | partial |
| DELETE | `/api/v1/backup-templates/{id}` | — |

```json
{ "templates": [
  { "id": 2, "name": "Web server", "description": "docroot and vhosts",
    "directories": "/var/www\n/etc/nginx", "excludes": "*.log",
    "advanced_options": null, "usage_count": 3,
    "created_at": "...", "updated_at": "..." }
] }
```

`directories` and `excludes` are newline-separated, exactly as stored. `usage_count` reports how many plans were created from the template — worth checking before deleting one.

---

### API Tokens

Manage the tokens described at the top of this page.

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/v1/tokens` | — | `{ "tokens": [...] }` |
| POST | `/api/v1/tokens` | `{name, can_read_secrets}` | `{ "id": 9, "token": "bbs_tok_..." }` |
| DELETE | `/api/v1/tokens/{id}` | — | `204` |

```json
{ "tokens": [
  { "id": 9, "name": "Grafana", "kind": "user", "can_read_secrets": false,
    "user_id": 1, "username": "admin",
    "created_at": "...", "last_used_at": "...", "last_seen_ip": "10.0.0.4",
    "expires_at": null, "device_name": null, "is_current": false }
] }
```

- **The token value is returned once, at creation, and never again.**
- **`is_current`** marks the token making the request. Revoking it signs the caller out, and a list of `bbs_tok_...` rows is otherwise indistinguishable — check this before offering a revoke button.
- **A session token cannot create a `can_read_secrets` token** (`403`). Session tokens are barred from reading secrets, and minting one would walk around that.
- The hosted platform's own token cannot be revoked here (`403`).
- Duplicate names return `409`.

---

### Updates

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/v1/updates` | — | server and agent update state |
| POST | `/api/v1/updates/check` | — | forces a release check, then the same shape |
| POST | `/api/v1/clients/{id}/upgrade-agent` | — | queues one agent upgrade |
| POST | `/api/v1/updates/upgrade-agents` | `{client_ids?}` | queues several |
| POST | `/api/v1/updates/upgrade-server` | — | upgrades BBS itself |

```json
{
  "server": {
    "current_version": "2.74.0",
    "latest_version": "2.75.0",
    "update_available": true,
    "release_notes": "...",
    "release_url": "https://github.com/marcpope/borgbackupserver/releases/tag/v2.75.0",
    "include_prereleases": false,
    "checked_at": "2026-08-10 03:21:36"
  },
  "agents": {
    "bundled_version": "2.74.0",
    "outdated": [ { "id": 7, "name": "web-01", "agent_version": "2.70.1" } ]
  }
}
```

Agents that already have a pending upgrade job are skipped rather than double-queued; the response reports how many were actually queued. Omit `client_ids` to upgrade every outdated agent.

#### Upgrade the server

```
POST /api/v1/updates/upgrade-server
→ 202 { "status": "started", "target": "2.92.1" }
```

Upgrades to the release the last check found. There is no way to name a target or a branch — that is a developer action and stays in the web UI.

The upgrade restarts the application, so **the response races the restart**: it returns as soon as the upgrade has been started, and the connection may drop immediately afterwards. Treat a dropped connection after a 202 as success, wait a minute, and re-read `/api/v1/updates`. Warn the user before calling it.

**Errors:**
- 409 — an upgrade is already running, or backup and server jobs are still going. Both mean "not now"; the message says which.
- 422 — no update information recorded, or already up to date. Call `/api/v1/updates/check` first.
- 403 — the token is not an admin token.

### SSL Certificate

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/api/v1/ssl` | — | certificate status |
| POST | `/api/v1/ssl/renew` | `{force?}` | certbot's output |
| PUT | `/api/v1/ssl/email` | `{email}` | the stored contact address |
| PUT | `/api/v1/ssl/external` | `{external}` | `{"status": "ok", "external": true}` |

```json
{
  "installed": true,
  "domains": ["backups.example.com"],
  "issuer": "R11",
  "expires_at": "2026-11-04 09:12:00",
  "days_remaining": 74,
  "expiring_soon": false,
  "expired": false,
  "auto_renewal": "active",
  "self_signed": false,
  "email": "admin@example.com",
  "external": false
}
```

- `days_remaining` is the field to alert on. It is `null` when `installed` is false, which is correct for a server behind a proxy that terminates TLS elsewhere — not a fault.
- `auto_renewal` is `active`, `cron`, `none` or `unknown`. **`none` means nothing will renew the certificate and it will expire**, which is worth surfacing more loudly than a comfortable `days_remaining`.
- `self_signed: true` means renewal is impossible; don't offer it.
- `email` is the contact address on the Let's Encrypt account. An empty string means none is set. Let's Encrypt stopped sending expiry warnings in June 2025, so this address does not warn you about expiry — BBS raises its own `certificate_expiring` notification for that.

`POST /api/v1/ssl/renew` without `force` returns certbot's refusal when more than 30 days remain. That is the correct answer rather than a failure; show `output` as it comes back. `force` re-issues anyway and is rate-limited by Let's Encrypt, not by BBS.

`PUT /api/v1/ssl/email` takes an empty string to clear the address. A malformed address is a 422.

`external` is the "This certificate is not the one clients see" switch, for a server behind a reverse proxy whose local certificate only covers the hop from the proxy. While it is `true`, BBS does not warn when the local certificate expires. `PUT /api/v1/ssl/external` takes `{"external": true}` or `{"external": false}` (a JSON boolean; anything else is a 422). Turning it on also clears any expiry warning already raised.

### Replace a Client's API Key

```
POST /api/v1/clients/{id}/rotate-key
```

```json
{
  "status": "ok",
  "client_id": 3,
  "api_key": "…",
  "previous_key_revoked": true,
  "reconfigure_location": "/etc/bbs-agent/config.ini, then restart the agent",
  "reconfigure_instructions": "Set api_key under [server], then: sudo systemctl restart bbs-agent\nA containerised agent takes its key from BBS_API_KEY — update that and recreate the container."
}
```

Issues a new agent key and stops accepting the old one at once — there is no grace period, because the point is to revoke a key that has leaked. Nothing else about the client changes: plans, schedules, repositories, jobs and the file catalogue are untouched.

**The client cannot report until the new key is on the machine.** `reconfigure_location` is written to be shown to a person; say it before the action, not after.

### Change a Repository Passphrase

```
POST /api/v1/repositories/{id}/passphrase
```

```json
{ "passphrase": "a-new-one" }
```

Omit `passphrase` to have one generated. borg re-encrypts the repository key in place, so every archive stays where it is, and clients need no change — they are given the passphrase with each job.

**Response (200):**
```json
{ "status": "ok", "repository_id": 14,
  "passphrase": "47b9db267554e61260727c90a04951de",
  "message": "Passphrase changed. Backups continue as normal — clients are given the passphrase with each job." }
```

`passphrase` is returned **only when the server generated it**; a caller that supplied one gets `null`.

**Errors — and they are not alike:**

| Status | Meaning |
|---|---|
| 422 | Nothing happened. A job is queued or running on this repository, the repository is unencrypted, the stored passphrase would not decrypt, or borg refused. The current passphrase still works. |
| 500 with `"orphaned": true` | **borg changed the passphrase and the server could not store it.** The repository is intact and nothing knows how to open it. |

In the 500 case `error` carries the new passphrase as plain text and it is the only copy that exists. Record it immediately. Do not render that as a message that disappears.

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
| 403 | Not permitted: an admin-only endpoint called by a non-admin, a client the caller can't access, or a missing per-client permission |
| 404 | Resource not found (including a client outside the caller's scope) |
| 409 | Conflict (duplicate name/path, or a precondition such as SMTP not configured) |
| 422 | Unprocessable entity (invalid field value, or rejected by deployment policy) |
| 429 | Rate limited (too many failed auth attempts) |
| 410 | Gone (a single-use challenge or setup window has expired) |
| 500 | Server error |

All errors return:
```json
{"error": "Description of the problem"}
```
