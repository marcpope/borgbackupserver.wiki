# Backup Plans

A backup plan defines what to back up, where to store it, when to run backups, and how long to keep them. Each plan belongs to a specific client and targets one repository.

## What is a Backup Plan?

A backup plan consists of:

- **Source paths**: Directories and files to back up
- **Exclusions**: Patterns for files/directories to skip
- **Repository**: Where to store the backup archives
- **Schedule**: When to run backups automatically
- **Retention policy**: How many backups to keep and for how long
- **Plugins**: Optional pre/post backup hooks (database dumps, S3 sync, etc.)

## Creating a Backup Plan

To create a new backup plan:

1. Navigate to the client detail page
2. Click the **Schedules** tab
3. Click **Create New Plan**
4. Configure the plan settings (see below)
5. Click **Save Plan**

![Backup plan creation form showing all configuration options](img/create-plan.jpg)

### Plan Name

A descriptive name for the plan (e.g., "Daily System Backup", "Hourly Database Snapshots", "Weekly Full Backup").

### Repository

Select the target repository from the dropdown. The list shows only repositories that belong to the current client.

If you haven't created a repository yet, see [[Repositories]] for instructions.

### Directories

Specify the paths to back up. You can enter paths in two formats:

**One path per line:**
```
/etc
/var/www
/home
```

**Space-separated on a single line:**
```
/etc /var/www /home
```

NEW FEATURE: Browse directories. Connect to the agent and stream folders/files to BBS for easier selection. May take 30-seconds to establish the initial connection, then it keeps a faster connection until closed. 

**Tips:**
- Use absolute paths (starting with `/`)
- Include parent directories rather than many individual files (more efficient)
- Consider using backup templates (see below) for common directory sets

### Exclusions

Specify files and directories to exclude from the backup using borg patterns. Common patterns:

**Exclude specific directories:**
```
*/node_modules
*/__pycache__
*/.cache
*/tmp
```

**Exclude by extension:**
```
*.log
*.tmp
*.swp
*.pyc
```

**Exclude hidden files:**
```
.*
```

**Exclude system directories:**
```
/proc
/sys
/dev
/run
/tmp
```

**Pattern syntax:**
- `*` matches anything except `/`
- `**` matches anything including `/`
- `?` matches any single character
- `[abc]` matches any character in the set
- Patterns are matched against the full path

For more information, see the [BorgBackup patterns documentation](https://borgbackup.readthedocs.io/en/stable/usage/help.html#borg-help-patterns).

### Compression

BBS supports all borg compression specs. The compression field accepts a free-text value with autocomplete suggestions for common options:

| Spec | Description |
|------|-------------|
| `lz4` | Very fast, low compression (default) |
| `zstd` | Balanced speed and compression (default level 3) |
| `zstd,N` | Zstandard with level 1-22 (e.g., `zstd,10` for higher compression) |
| `zlib` | Medium speed, medium compression (default level 6) |
| `zlib,N` | Zlib with level 0-9 |
| `lzma` | Slow, high compression (default level 6) |
| `lzma,N` | LZMA with level 0-9 (e.g., `lzma,6` for ~4x space reduction over lz4) |
| `auto,C,L` | Auto-detect: only compress compressible data (e.g., `auto,lzma,6`) |
| `obfuscate,S,C` | Add size obfuscation with encryption (e.g., `obfuscate,110,none`) |
| `none` | No compression |

Click the **Help** link next to the compression field for the full [borg compression documentation](https://borgbackup.readthedocs.io/en/stable/usage/help.html#borg-help-compression).

**Tips:**
- `lz4` is a good default — fast with minimal CPU impact
- `zstd` or `zstd,3` offers a good balance for most workloads
- `lzma,6` gives the best compression ratio but is significantly slower
- `auto,*` modes skip compression for already-compressed data (images, videos, archives), saving CPU time

### Back up from a snapshot

*BBS 2.95.0, agent 2.95.0 or newer.*

With this option on, the agent takes a snapshot of every volume that holds one of the plan's directories, runs borg against the snapshot, and removes the snapshot when the job ends. Borg then sees the filesystem as it was at one instant, so files that are written to during the backup (databases, mail spools, VM images, log files) do not land half-written in the archive.

**What it needs**

- A Linux client with the agent running as root. The default agent install does. macOS and Windows agents cannot take snapshots.
- The plan's directories on one of:

| Volume type | How the snapshot is taken | Requirement |
|---|---|---|
| LVM logical volume | `lvcreate -s`, mounted read-only | Free space in the volume group: 10% of the volume, at least 512 MB, capped by what the group has free |
| btrfs subvolume | read-only subvolume snapshot | `btrfs` tools installed; the subvolume mounted read-write |
| ZFS dataset | `zfs snapshot`, read through `.zfs/snapshot` | `zfs` tools installed |

The agent reports what its host can snapshot with its system information, on registration and every hour after that. On a client that can, the header shows a **Snapshots: LVM** badge (or BTRFS, ZFS, or several) and the checkbox in the plan editor is enabled. On a client that cannot, the checkbox is disabled and its tooltip says why, for example "LVM volume group vg0 has no free space for a snapshot". Agents older than 2.95.0 have not reported, so the checkbox stays disabled until the agent updates.

Subvolumes nested inside a snapshotted volume, without a mount of their own, get their own snapshot too (agent 2.102.1 or newer). A btrfs snapshot shows nested subvolumes as empty directories, so older agents backed up nothing from them. With `--one-file-system` in the plan's options they are left out, as borg leaves them out of a live backup.

For the Docker agent, see [[Docker Agent Setup#backing-up-from-a-snapshot]].

**Checking an LVM host**

Run `sudo vgs`. The `VFree` column is what the snapshot can use. Distribution installers often allocate the whole disk to one logical volume, which leaves nothing. To make room, shrink a logical volume that has spare space (for ext4, `lvresize --resizefs -L -20G vg0/home`), or add a disk to the volume group with `pvcreate` and `vgextend`. A few gigabytes is plenty for a nightly backup; the copy-on-write area only has to hold the blocks that change while borg runs. If it fills up, the kernel drops the snapshot and the job fails, so give busy volumes more.

**Mixed hosts**

A plan can span volumes the agent can snapshot and volumes it cannot, for example an LVM root and a plain ext4 `/boot`. The ones it cannot snapshot are backed up live, read-only, so the archive is still complete. The job's activity log says which volumes came from a snapshot and which were live:

```
LVM snapshot bbs-snap-1234-1 of / (5.0 GB for copy-on-write), mounted read-only
/boot backed up live: ext4 on /dev/sda1 is not a snapshot-capable volume
snapshots removed
```

**What ends up in the archive**

Paths are stored the same as a live backup of the same directories: `/home/alice` from a snapshot is stored as `home/alice`, as it always was. The catalog, the file browser, and restores do not know or care whether an archive came from a snapshot. You can turn the option on for an existing plan and keep the same repository; deduplication carries on as before.

**When something goes wrong**

A snapshot that cannot be taken fails the job. The agent never falls back to a live backup of a volume it was supposed to snapshot, since a quiet fallback would defeat the point. Snapshots and mounts are removed when the job ends, including on failure, and the agent removes anything a crashed job left behind when it next starts. Nothing stays on the client between runs.

The snapshot tree is mounted under `/run/bbs-agent/` while the job runs. There is no setting for its location, snapshot size, or method; the agent picks the method per volume from the filesystem.

### Priority

*BBS 2.96.0, agent 2.96.0.*

How much CPU and disk the backup may take from other work on the client. **Normal** runs borg as it always has. **Low** runs it under `nice 10` with the best-effort I/O class at its lowest level, so other processes win contention but the backup still moves when the machine is idle. **Idle** runs it under `nice 19` with the idle I/O class, so borg only gets CPU and disk when nothing else wants them; on a busy host an Idle backup can take much longer. The job's activity log says which priority applied.

Linux and macOS agents honour it; macOS applies nice only, since it has no ionice. Windows agents ignore it. Prune and compact run on the server and are unaffected.

### Schedule Frequency

Choose when backups should run automatically:

#### Manual
- No automatic scheduling
- Backups run only when triggered manually via "Run Now" button
- Useful for on-demand backups or testing

#### Hourly
- Runs at specified minutes past each hour
- Options: 0, 15, 30, or 45 minutes past the hour
- Example: "15" runs at 00:15, 01:15, 02:15, etc.

#### Daily
- Runs once per day at a specified time
- Enter time in 24-hour format (e.g., "03:00" for 3 AM)
- Best for most production backups

#### Weekly
- Runs on the days you pick, at one time of day
- Click the day buttons (Sun through Sat) under **Days & Time** to turn days on or off. Any mix works, for example Mon to Fri for weekdays only, or Mon, Wed, Fri. At least one day stays selected.
- Enter time in 24-hour format
- The plan card shows the days and time, for example `Mon, Tue, Wed, Thu, Fri @ 03:00`

#### Monthly
- Runs on the chosen day of the month at one time of day
- Day options: 1st of Month, 7th, 15th, 21st, 1st & 15th, 8th & 23rd, or Last Day of Month (which follows the month's length)
- Useful for long-term archive snapshots

**Note:** All times are in the server's timezone. Scheduled jobs are queued by the BBS scheduler (cron-driven), and the agent picks them up on its next poll cycle.

### Retention Policy

The retention policy determines how long backups are kept using borg's prune command. BBS supports these retention options:

- **Keep last N minutes**: Number of minutely archives to keep (default: 0)
- **Keep last N hours**: Number of hourly archives to keep (default: 0)
- **Keep last N days**: Number of daily archives to keep (default: 7)
- **Keep last N weeks**: Number of weekly archives to keep (default: 4)
- **Keep last N months**: Number of monthly archives to keep (default: 6)
- **Keep last N years**: Number of yearly archives to keep (default: 0)

> **Note:** Recovery points that have been **locked** on the repository's detail page are never pruned, regardless of the retention policy. See [[Repositories]] → Recovery Point Locking.

**How retention works:**

After each backup, borg automatically runs the prune command with your specified retention policy. Borg intelligently selects which archives to keep based on:

1. The time interval (minute, hour, day, week, month, year)
2. The number you specified for each interval
3. The archive timestamps

Example retention policy:
```
Keep last 7 days: 7
Keep last 4 weeks: 4
Keep last 6 months: 6
```

This keeps:
- 7 most recent daily backups
- 4 weekly backups (one per week for the last 4 weeks)
- 6 monthly backups (one per month for the last 6 months)

Older archives are automatically deleted during the prune operation.

**Best Practices:**
- Match retention to your recovery time objectives (RTO) and recovery point objectives (RPO)
- Consider regulatory requirements for data retention
- Balance storage costs against the need for long-term recovery points
- For critical data, keep at least 7 days, 4 weeks, and 6 months
- For databases with frequent changes, consider hourly retention

### Plugins

Optionally attach plugins to extend backup functionality:

#### MySQL Database Backup
Automatically dumps MySQL/MariaDB databases before the backup runs:
- Select databases to dump (or dump all)
- Dumps are stored in `/tmp/bbs-mysql-dump/` and included in the backup
- Dumps are automatically cleaned up after backup completes

#### PostgreSQL Database Backup
Automatically dumps PostgreSQL databases before the backup runs:
- Select databases to dump (or dump all)
- Dumps are stored in `/tmp/bbs-pg-dump/` and included in the backup
- Dumps are automatically cleaned up after backup completes

#### Shell Hooks
Run custom scripts before or after backups:
- **Pre-backup script**: Runs before borg create (e.g., stop services, flush caches)
- **Post-backup script**: Runs after borg create (e.g., restart services, send notifications)
- Scripts run as root on the client machine

#### S3 Sync
Automatically sync the repository to Amazon S3 or compatible storage after backup completes:
- Requires AWS credentials or compatible S3 service
- Provides off-site backup redundancy
- Runs asynchronously (backup completes before sync)

#### Email Notifications
Send email alerts on backup success or failure:
- Configure recipient addresses
- Choose notification triggers (failure only, or success and failure)

#### Health Checks
Ping external monitoring services (e.g., healthchecks.io) after successful backups:
- Provides external monitoring and alerting
- Helps ensure backups are running even if BBS has issues

**Using Plugin Configurations:**

Plugins use reusable configurations. For example, you can create a "Production MySQL" configuration once and attach it to multiple backup plans. To create a plugin configuration:

1. Go to **Settings** → **Plugin Configurations**
2. Click **Add Configuration**
3. Choose the plugin type
4. Enter configuration details
5. Save with a descriptive name

Then, when creating a backup plan, you can select this saved configuration from the dropdown.

## Backup Templates

Administrators can create reusable directory and exclusion templates in **Settings** → **Backup Templates**. Templates provide pre-configured sets of paths and exclusions for common scenarios:

- **Web Server**: `/var/www`, `/etc/apache2`, `/etc/nginx`, with exclusions for logs and caches
- **Database Server**: `/var/lib/mysql`, `/etc/mysql`, with exclusions for temp files
- **User Home Directories**: `/home`, with exclusions for caches and temporary files

To use a template when creating a backup plan:

1. Click **Load Template** on the plan creation form
2. Select a template from the dropdown
3. The directories and exclusions fields are populated automatically
4. Customize as needed

## Editing Backup Plans

To edit an existing backup plan:

1. Navigate to the client detail page and go to the **Plans** tab
2. Click **Edit** next to the plan
3. Modify any settings
4. Click **Save Changes**

Changes to the schedule frequency or retention policy take effect immediately. The next scheduled backup will use the updated configuration.

## Toggling Schedules On/Off

You can temporarily disable a backup plan's schedule without deleting the plan:

1. Navigate to the client detail page and go to the **Plans** tab
2. Click the **toggle switch** next to the plan name
3. When disabled, automatic backups will not run, but you can still trigger manual backups

This is useful for:
- Temporarily pausing backups during maintenance
- Testing configuration changes without affecting the schedule
- Disabling backups for decommissioned systems without losing the configuration

## Running a Backup Manually

To trigger an immediate backup regardless of the schedule:

1. Open the client detail page and go to the **Plans** tab
2. Open the plan's menu (three dots) and choose **Run Now**
3. The backup is queued immediately
4. The agent picks up the job on its next poll cycle (typically within 30 seconds)

Manual backups follow the same configuration as scheduled backups (same directories, exclusions, retention policy, etc.).

## Dry Runs

A dry run shows what a plan would back up without backing anything up. The agent runs the plan's `borg create` command with `--dry-run`: borg walks the plan's directories and applies its exclusions, but writes nothing to the repository and creates no archive. Use it to test exclusion patterns before the next real backup.

Plugins do not run during a dry run, so there are no database dumps and no shell hooks. If the plan has **Back up from a snapshot** on, the dry run takes the snapshot the same way a backup does.

### Starting a Dry Run

1. Navigate to the client detail page and go to the **Plans** tab
2. Open the plan's menu (the three dots on the plan card) and click **Dry Run**
3. BBS queues a **Dry run** job and opens its job page

Starting a dry run needs the Trigger Backup permission on the client. It is refused while the plan already has a job queued or running.

### Reading the Results

When the job finishes, the job page has a **Dry Run Results** card with:

- How many items would be backed up, and their size on disk before compression and deduplication
- How many items the exclusion patterns removed
- **Excluded items** and **Items that would be backed up**: click either to expand the first 200 paths of each list

Directories are not counted, only the files and other entries inside them. The size comes from the files on the client, since borg reads no file contents in a dry run. Expect the real archive to be smaller after compression and deduplication.

### The Full List

*BBS 2.98.6, agent 2.98.6 or newer.*

The card also has a **Download full list** button with the file size. The download is a text file with one line per entry:

```
included /etc/hosts
excluded /var/www/site/node_modules
```

Backslashes and line breaks inside a path are written as `\\` and `\n`, so every entry stays on one line.

The list is kept for one day; the card shows **Kept until** with the time it expires. After that the card says the list is no longer available. **Delete list** removes it sooner and needs the Trigger Backup permission. The API has the same two actions: `GET` and `DELETE /api/v1/queue/{id}/dry-run-log`.

Agents older than 2.98.6 report the counts and the first 200 paths only, with no size and no full list.

## What Happens During a Backup

When a backup job runs, the following sequence occurs:

### 1. Job Queued
- BBS creates a backup job in the `backup_jobs` table with status `queued`
- The job includes all plan settings (directories, exclusions, retention, etc.)

### 2. Job Sent to Agent
- On the agent's next poll cycle, BBS returns the job with status `sent`
- Agent acknowledges receipt and marks the job as `running`

### 3. Pre-Backup Plugins
- If configured, the agent runs pre-backup plugins:
  - Database dumps (MySQL/PostgreSQL)
  - Pre-backup shell hooks
- Any errors in plugins cause the backup to fail immediately

### 3a. Snapshot (optional)
- If the plan has **Back up from a snapshot** on, the agent snapshots each volume behind the plan's directories and mounts the snapshots read-only under `/run/bbs-agent/`
- Volumes that cannot be snapshotted are bind-mounted live; the activity log lists each one
- A snapshot that fails stops the job here

### 4. Borg Create
- Agent executes `borg create` with the configured directories and exclusions (from the snapshot tree when one was taken)
- Borg reads all specified files, deduplicates data, compresses, encrypts, and transfers to the repository
- Progress updates are sent to BBS every 10 seconds
- Archive name format: `{hostname}-{timestamp}` (e.g., `webserver-2026-02-02T03:00:00`)

### 5. Borg Prune
- Agent executes `borg prune` with the configured retention policy
- Old archives beyond the retention limits are marked for deletion
- Repository space is not reclaimed yet (happens during compact)

### 6. Borg Compact
- Agent executes `borg compact` to reclaim space from deleted archives
- This step can be skipped for faster backups if space reclamation isn't urgent

### 7. Post-Backup Plugins
- If configured, the agent runs post-backup plugins:
  - S3 sync (asynchronous, doesn't block job completion)
  - Post-backup shell hooks
  - Health check pings
  - Email notifications

### 8. Job Completed
- Agent marks the job as `completed` (or `failed` if errors occurred)
- Job statistics are recorded (duration, bytes transferred, files processed, etc.)
- The client's "Last Backup" timestamp is updated

### 9. Cleanup
- Snapshots are unmounted and removed
- Temporary files (database dumps, etc.) are removed
- SSH connections are closed
- The agent returns to polling for new tasks

**Typical Duration:**

Backup duration depends on:
- Amount of data to back up
- Change rate since last backup (incremental)
- Network speed (if repository is remote)
- CPU performance (compression/encryption)
- Disk I/O speed

First backup (full): Several minutes to hours
Subsequent backups (incremental): Seconds to minutes

---

**Next:** [[Restoring-Files]] | [[Repositories]] | [[Client Profiles]]
