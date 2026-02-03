# Repositories

A repository is a BorgBackup storage location on the BBS server that holds deduplicated, compressed backup archives. Each repository belongs to a specific client and contains one or more backup archives (recovery points).

## What is a Repository?

BorgBackup repositories provide:

- **Deduplication**: Only unique data blocks are stored, dramatically reducing storage requirements
- **Compression**: Data is compressed using LZ4, zlib, or zstd algorithms
- **Encryption**: Strong AES-256 encryption with authenticated encryption modes
- **Incremental backups**: Only changed data is transferred and stored
- **Atomic transactions**: Backups are either complete or not recorded (no partial backups)

Each client can have multiple repositories, allowing you to organize backups by purpose (e.g., "System Files", "Databases", "User Data").

## Creating a Repository

To create a new repository:

1. Navigate to the client detail page
2. Click the **Repositories** tab
3. Click **Create Repository**
4. Configure the repository settings

### Repository Settings

#### Name

A descriptive name for the repository (e.g., "System Backup", "Database Archives", "Web Content").

The repository name is used in the storage path, so choose a name that is:
- Descriptive and meaningful
- Filesystem-safe (avoid special characters)
- Unique within the client

#### Encryption Mode

BBS supports three BorgBackup encryption modes:

**repokey-blake2** (Recommended)
- Repository is encrypted with AES-256
- Encryption key is stored inside the repository
- Protected by a passphrase
- Best for most use cases
- Key backup: Export the repokey using `borg key export` if needed

**keyfile-blake2**
- Repository is encrypted with AES-256
- Encryption key is stored separately from the repository
- Protected by a passphrase
- Use when you want the key stored outside the repository for additional security
- Requires manual key backup and management

**none**
- No encryption
- Data stored in plain text
- NOT recommended except for non-sensitive data in trusted environments
- Slightly faster but provides no confidentiality

For production use, always choose **repokey-blake2** unless you have specific requirements for separate key storage.

#### Passphrase

For encrypted repositories, you must provide a passphrase:

- Must be strong (recommended: 20+ characters, mix of letters, numbers, symbols)
- BBS encrypts the passphrase using the application's `APP_KEY` before storing it in the database
- The agent uses this passphrase automatically for all borg operations
- **Important**: If you lose both the passphrase AND the BBS database, your backups cannot be recovered

**Best Practice**: Export and securely store the repository key and passphrase in a password manager or secure vault, separate from the BBS server.

### Repository Creation Process

When you create a repository, BBS:

1. Creates the repository directory at `{storage_path}/{agent_id}/{repo_name}/` on the server
2. Runs `borg init` with your chosen encryption mode and passphrase
3. Configures SSH access for the client's dedicated Unix user
4. Stores the encrypted passphrase in the database
5. Makes the repository available for backup plans

Repository creation typically completes in a few seconds.

## Repository Storage

Repositories are stored on the BBS server filesystem at:

```
{storage_path}/{agent_id}/{repo_name}/
```

Where:
- `{storage_path}` is configured in `/var/www/bbs/config/.env` (default: `/var/lib/bbs/repos`)
- `{agent_id}` is the unique numeric ID of the client
- `{repo_name}` is the repository name you specified

Example:
```
/var/lib/bbs/repos/42/web-server-backup/
```

## SSH Access and Security

Each client has a dedicated Unix user account on the BBS server (named `bbs-{agent-id}`). This user:

- Is restricted to execute ONLY `borg serve` commands via SSH forced commands
- Cannot access any files outside its own repositories
- Cannot execute shell commands or access other clients' data
- Uses SSH key authentication (no password login)

The SSH restriction is configured in `/home/bbs-{agent-id}/.ssh/authorized_keys`:

```
command="borg serve --restrict-to-path /var/lib/bbs/repos/{agent-id}",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA...
```

This security model ensures complete isolation between clients, even though they share the same physical server.

## Monitoring Repositories

The Repositories tab displays key metrics for each repository:

- **Size**: Total storage used by the repository (after deduplication and compression)
- **Archive Count**: Number of backup archives (recovery points) in the repository
- **Last Backup**: Timestamp of the most recent successful backup
- **Oldest Archive**: Date of the oldest retained backup

These metrics are updated automatically after each backup, prune, or compact operation.

## Repository Operations

### Viewing Repository Details

Click on a repository in the list to view:
- All archives (recovery points) with timestamps
- Detailed size and file count statistics
- Repository configuration (encryption mode, location)

### Editing a Repository

You can edit:
- Repository name (note: this does NOT rename the directory on disk)
- Passphrase (if you need to update it)

You cannot change the encryption mode after creation.

### Compacting a Repository

Over time, repositories accumulate unused space from deleted archives. The compact operation reclaims this space:

1. Navigate to the repository detail page
2. Click **Compact Repository**
3. Wait for the operation to complete

BBS automatically runs compact after prune operations when configured in the backup plan.

### Deleting a Repository

**Warning**: Deleting a repository permanently destroys all backup archives and data. This cannot be undone.

To delete a repository:

1. Navigate to the repository detail page
2. Click **Delete Repository**
3. Type the repository name to confirm
4. Click **Confirm Deletion**

BBS will:
1. Remove the repository from the database
2. Delete the repository directory and all data on the server
3. Remove SSH access configuration

## Repository Best Practices

### Naming Conventions

Use clear, descriptive names that indicate the backup content:
- Good: "web-server-files", "mysql-databases", "user-home-directories"
- Avoid: "backup1", "repo", "test"

### Encryption

Always use encryption for production data. Use `repokey-blake2` unless you have specific requirements for `keyfile-blake2`.

### Passphrase Management

- Use a strong, unique passphrase for each repository
- Store passphrases in a secure password manager
- Export and back up repository keys separately from BBS
- Never use the same passphrase for multiple repositories

### Repository Organization

- Create separate repositories for different data types (files, databases, etc.)
- Use separate repositories for different retention requirements
- Consider creating separate repositories for critical vs. non-critical data

### Monitoring

- Regularly check repository size to ensure adequate disk space
- Monitor archive counts to verify retention policies are working correctly
- Review the "Last Backup" timestamp to catch missed or failed backups

---

**Next:** [[Backup-Plans]] | [[Restoring-Files]]
