# Server Backup and Restore

BBS includes built-in tools for backing up the server itself, ensuring you can recover from hardware failure, data corruption, or migration scenarios.

## Overview

The server self-backup system captures:
- Complete MySQL database (all tables, users, agents, configs, jobs, etc.)
- Configuration file (`/var/www/bbs/config/.env`)
- Version file (`/var/www/bbs/VERSION`)

**Critical:** The `APP_KEY` in `.env` encrypts all sensitive data (passphrases, API keys, database passwords). Without a backup of this key, encrypted data is permanently unrecoverable.

---

## Automatic Daily Backups

### Configuration

Daily backups run automatically via the scheduler:

- **Frequency:** Once per day (24-hour interval)
- **Location:** `/var/bbs/backups/` (default)
- **Retention:** 7 most recent backups
- **Process:** Managed by `scheduler.php` cron job

### Backup Files

Backups are stored as compressed archives:

```
/var/bbs/backups/
├── bbs-backup-2026-02-01_120000.tar.gz
├── bbs-backup-2026-01-31_120000.tar.gz
├── bbs-backup-2026-01-30_120000.tar.gz
└── ...
```

**Format:** `bbs-backup-YYYY-MM-DD_HHMMSS.tar.gz`

### Retention Policy

- Keeps the 7 most recent backups
- Older backups are automatically deleted
- Configurable via backup script settings

---

## Manual Server Backup

### Running a Manual Backup

**Default Location:**
```bash
sudo /var/www/bbs/bin/bbs-backup
```

**Custom Location:**
```bash
sudo /var/www/bbs/bin/bbs-backup /path/to/backup/directory
```

### Backup Contents

Each backup archive contains:

| File | Description |
|------|-------------|
| `database.sql` | Full MySQL dump of BBS database |
| `config.env` | Copy of `/var/www/bbs/config/.env` |
| `VERSION` | Server version identifier |

### What Gets Backed Up

**Database:**
- User accounts and passwords
- Client agent records
- Backup plans and schedules
- Plugin configurations
- Repository metadata
- Job history and logs
- Notification settings
- API keys and tokens (encrypted)

**Configuration:**
- `APP_KEY` (master encryption key)
- Database credentials
- SMTP settings
- S3/offsite sync credentials
- Application settings

**What Is NOT Backed Up:**
- Borg repository data (client backups)
- Log files
- Temporary files
- PHP application code (restored from git)

---

## Offsite Backup Sync

### Enabling S3 Sync

To protect against server loss, sync server backups to S3:

1. Navigate to **Settings → Offsite**
2. Configure S3 credentials and bucket
3. Enable **"Sync server backups to S3"**
4. Specify path: e.g., `server-backups/`

> **Screenshot:** Offsite settings with server backup sync enabled

### How S3 Sync Works

- Runs daily after automatic backup completes
- Uses `rclone` to sync `/var/bbs/backups/` to S3
- Only new/changed files are uploaded
- Retention managed on S3 side (lifecycle policies recommended)

### Manual S3 Sync

Trigger immediate sync via:

1. **Web UI:** Settings → Offsite → "Test Connection & Sync Now"
2. **CLI:** Via `bbs-ssh-helper rclone-sync` (internal tool)

---

## Disaster Recovery

### Prerequisites

1. Fresh Ubuntu 22.04+ server
2. BBS installer script
3. Backup archive (from `/var/bbs/backups/` or S3)

### Recovery Process

#### Step 1: Install BBS

Run the installer on the new server:

```bash
sudo bash bbs-install --hostname backup.example.com
```

This creates the base installation at `/var/www/bbs/`.

#### Step 2: Copy Backup Archive

Transfer backup to the new server:

```bash
scp bbs-backup-2026-02-01_120000.tar.gz root@newserver:/tmp/
```

#### Step 3: Run Restore

Execute the restore script:

```bash
sudo /var/www/bbs/bin/bbs-restore /tmp/bbs-backup-2026-02-01_120000.tar.gz
```

#### Step 4: Restore Process

The script performs these operations:

1. **Version Check:**
   - Extracts `VERSION` from backup
   - Checks out matching code from git

2. **Configuration Restore:**
   - Prompts: "Restore config/.env? (y/n)"
   - If yes, overwrites `/var/www/bbs/config/.env`
   - Preserves `APP_KEY` and all encrypted data

3. **Database Restore:**
   - Prompts: "Restore database? (y/n)"
   - If yes, imports `database.sql` into MySQL
   - Drops existing tables, recreates schema and data

4. **Unix User Recreation:**
   - Recreates Unix SSH users for all agents (e.g., `bbs-1`, `bbs-2`)
   - Restores SSH authorized keys
   - Fixes permissions on `/var/bbs/` storage

5. **Update to Latest:**
   - If backup version < current release, runs `bbs-update`
   - Applies any pending migrations
   - Restarts services

### Post-Restore Steps

1. **Verify Database:**
   - Log in to web UI
   - Check clients, plans, schedules

2. **Verify Configuration:**
   - Settings → General (check hostname, etc.)
   - Settings → Email (check SMTP)
   - Settings → Offsite (check S3 credentials)

3. **Verify Agents:**
   - Check agent connectivity
   - Agents should reconnect automatically
   - Update agent server URL if hostname changed

4. **Verify Repositories:**
   - Check repository paths in `/var/bbs/`
   - Borg repositories should be intact
   - Test repository access: `borg list /var/bbs/repos/1`

5. **Update DNS:**
   - Point domain to new server IP
   - Update SSL certificate if needed

---

## Critical Data Protection

### The APP_KEY

The `APP_KEY` in `/var/www/bbs/config/.env` is the master encryption key:

```ini
APP_KEY=base64:abc123...xyz789
```

**What It Encrypts:**
- Repository passphrases
- Database passwords (for plugin configs)
- S3 secret keys
- SMTP passwords
- API tokens

**If Lost:**
- All encrypted data becomes unrecoverable
- Cannot decrypt existing repository passphrases
- Cannot access external databases or S3
- **Must restore from backup**

**Protection Strategy:**
1. Daily automated backups (enabled by default)
2. Offsite S3 sync (strongly recommended)
3. Manual backup before major changes
4. Store backup archive securely offline

### Repository Data

Borg repositories in `/var/bbs/` are NOT included in server backups:

**Why:**
- Repositories can be multi-terabyte
- Client data is already backed up (it IS the backup)
- Repositories have their own integrity checks

**Protection Strategy:**
- Use S3 Offsite Sync for repository data
- Enable per-plan offsite sync in backup plan settings
- Monitor storage health via Settings → Storage

---

## Backup Before Changes

### When to Backup Manually

Always create a manual backup before:

- Major version updates
- Database schema changes
- Configuration changes (especially `APP_KEY` rotation)
- Server migrations
- Disk maintenance

### Quick Pre-Update Backup

```bash
sudo /var/www/bbs/bin/bbs-backup /root/pre-update-backup/
```

---

## Backup Verification

### Test Restore Procedure

Periodically verify backups are restorable:

1. Spin up test VM (Ubuntu 22.04)
2. Install BBS
3. Restore from backup
4. Verify database and config
5. Check agent connectivity (optional)

### Automated Checks

The backup script validates:
- MySQL dump completed successfully
- Archive created without errors
- Archive integrity (tar -tzf)

---

## Troubleshooting

### Backup Fails

**Check disk space:**
```bash
df -h /var/bbs/backups/
```

**Check MySQL connection:**
```bash
sudo mysql -e "SHOW DATABASES;"
```

**Check permissions:**
```bash
ls -ld /var/bbs/backups/
# Should be: drwxr-xr-x www-data www-data
```

### Restore Fails

**Database restore fails:**
- Check MySQL service: `sudo systemctl status mysql`
- Check credentials in `.env`
- Ensure MySQL user has CREATE DATABASE privilege

**Config restore overwrites wrong file:**
- `.env` is backed up as `config.env` in archive
- Manually extract: `tar -xzf backup.tar.gz config.env`

**Version mismatch:**
- Restore checks out matching git tag
- If tag doesn't exist, restore fails
- Manually checkout: `cd /var/www/bbs && sudo git checkout v0.9.3-beta`

### S3 Sync Fails

**Check rclone config:**
```bash
sudo -u www-data rclone config show
```

**Test S3 connection:**
- Settings → Offsite → "Test Connection"
- Check credentials, bucket name, region

**Manual sync:**
```bash
sudo -u www-data rclone sync /var/bbs/backups/ s3:bucket/path/
```

---

## Related Documentation

- [[Updating BBS]] - Update procedures
- [[CLI Reference]] - Command-line tools
- [[S3 Offsite Sync]] - Offsite repository backup
- [[Troubleshooting]] - Common issues
