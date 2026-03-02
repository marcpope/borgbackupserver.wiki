# Storage Setup

> [!NOTE]
> This is a pre-release feature for testing purposes.

BBS supports multiple storage locations, allowing you to spread repositories across different disks, mount points, or network storage. Each repository can be assigned to a specific storage location when it is created.

## Overview

By default, BBS stores all local repositories in a single directory (typically `/var/bbs/home`). With multiple storage locations, you can:

- **Use multiple disks**: Spread repositories across different physical drives
- **Add NFS or network storage**: Mount remote filesystems and use them for borg repositories
- **Separate clients by disk**: Put high-priority clients on fast SSD storage and archival clients on slower, larger drives
- **Scale beyond a single disk**: When one disk fills up, add another location without migrating existing repos

Storage locations only apply to **local** repositories. Remote SSH repositories (rsync.net, BorgBase, etc.) are stored on the remote host and do not use storage locations. See [[Remote Storage]] for remote setup.

## How It Works

Each storage location defines a filesystem path where BBS can create borg repositories. When creating a new local repository, you choose which storage location to use. The repository is then created at:

```
{storage_location_path}/{agent_id}/{repo_name}/
```

The **default** storage location is used automatically when only one location exists or when no location is selected.

Agents connect to repositories over SSH. For repositories on non-default storage locations, BBS uses absolute SSH paths so that `borg serve` can access the correct directory.

## Managing Storage Locations

### Viewing Locations

Navigate to **Storage** in the sidebar (admin only). This page shows:

- **Local Storage**: All configured storage locations with disk usage, repo counts, and management options
- **Remote Storage (SSH)**: Configured remote SSH hosts (managed in [[Settings]])
- **S3 Offsite Sync**: Global S3 configuration status (managed in [[Settings]])

### Adding a Storage Location

1. Go to **Storage** in the sidebar
2. Click **Add Location**
3. Fill in:
   - **Label**: A descriptive name (e.g., "SSD Array", "NFS Backup Volume", "Secondary Disk")
   - **Path**: The absolute filesystem path (e.g., `/mnt/storage2`). This directory must exist and be writable.
   - **Default**: Check this to make it the default location for new repositories. Only one location can be the default.
4. Click **Create**

### Editing a Location

1. Click the three-dot menu on a location card
2. Click **Edit**
3. Modify the label, path, or default setting
4. Click **Save**

> **Note**: You cannot change the path of a location that has repositories. Delete or move the repositories first.

### Deleting a Location

1. Click the three-dot menu on a location card
2. Click **Delete**

Deletion is blocked if:
- The location is the default (change the default first)
- Any repositories exist on the location (delete or move them first)

## Creating a Repository on a Specific Location

1. Go to a client's detail page
2. Click **Add Repository**
3. Select **Local Storage**
4. If more than one storage location exists, a **Storage Location** dropdown appears. Select the desired location.
5. Enter the repository name and encryption settings
6. Click **Create Repository**

If only one storage location exists, the dropdown is hidden and the default location is used automatically.

---

## Setup Guides

### Bare Metal / VM Installation

On a standard BBS server installation, the default storage location is created automatically from the `storage_path` setting (usually `/var/bbs/home`).

#### Adding a Second Local Disk

1. **Mount the disk on the server**:

   ```bash
   # Identify the disk
   lsblk

   # Create a mount point
   mkdir -p /mnt/disk2

   # Mount the disk (replace /dev/sdb1 with your actual partition)
   mount /dev/sdb1 /mnt/disk2

   # Add to /etc/fstab for persistence across reboots
   echo "/dev/sdb1  /mnt/disk2  ext4  defaults  0  2" >> /etc/fstab
   ```

2. **Add the storage location in BBS**:
   - Go to **Storage** in the sidebar
   - Click **Add Location**
   - Label: `Secondary Disk` (or whatever you prefer)
   - Path: `/mnt/disk2`
   - Click **Create**

3. **Create repositories on the new disk**:
   - Go to any client, click **Add Repository**
   - Select the new storage location from the dropdown
   - Create the repository as normal

#### Adding an NFS Mount

1. **Install NFS client** (if not already installed):

   ```bash
   apt install nfs-common
   ```

2. **Create the mount point and mount the share**:

   ```bash
   mkdir -p /mnt/nfs-backup

   # Mount the NFS share
   mount 192.168.1.100:/mnt/pool/backups /mnt/nfs-backup

   # Add to /etc/fstab for persistence
   echo "192.168.1.100:/mnt/pool/backups  /mnt/nfs-backup  nfs  defaults,_netdev  0  0" >> /etc/fstab
   ```

   Replace `192.168.1.100:/mnt/pool/backups` with your NFS server address and export path.

3. **Verify the mount is writable**:

   ```bash
   touch /mnt/nfs-backup/test && rm /mnt/nfs-backup/test && echo "OK"
   ```

4. **Add the storage location in BBS**:
   - Go to **Storage** in the sidebar
   - Click **Add Location**
   - Label: `NFS Backup Volume`
   - Path: `/mnt/nfs-backup`
   - Click **Create**

5. **Create repositories as normal**, selecting the NFS location from the dropdown.

> **NFS Tip**: If you encounter permission errors when creating repositories, check that your NFS export does not have `root_squash` enabled (or configure `no_root_squash` for the BBS server's IP). BBS needs root access to create user-owned directories on the mount.

---

### Docker Installation

In Docker, additional storage paths must be **volume-mounted into the container** before BBS can use them. The path inside the container must match the path you configure in the BBS UI.

#### Adding a Second Local Disk

1. **Mount the disk on the Docker host**:

   ```bash
   mkdir -p /mnt/disk2
   mount /dev/sdb1 /mnt/disk2
   echo "/dev/sdb1  /mnt/disk2  ext4  defaults  0  2" >> /etc/fstab
   ```

2. **Add the volume mount to the container's `docker-compose.yml`**:

   ```yaml
   services:
     bbs:
       volumes:
         - /var/bbs/home:/var/bbs/home        # existing default volume
         - /mnt/disk2:/mnt/disk2              # new storage location
   ```

   The left side is the host path, the right side is the path inside the container. **They must match.**

3. **Restart the container**:

   ```bash
   docker compose up -d
   ```

4. **Add the storage location in BBS**:
   - Go to **Storage** in the sidebar
   - Click **Add Location**
   - Label: `Secondary Disk`
   - Path: `/mnt/disk2`
   - Click **Create**

5. **Create repositories on the new location** from any client's detail page.

#### Adding an NFS Mount

1. **Install NFS client on the Docker host** (not inside the container):

   ```bash
   apt install nfs-common
   ```

2. **Mount the NFS share on the Docker host**:

   ```bash
   mkdir -p /mnt/nfs-backup
   mount 192.168.1.100:/mnt/pool/backups /mnt/nfs-backup
   echo "192.168.1.100:/mnt/pool/backups  /mnt/nfs-backup  nfs  defaults,_netdev  0  0" >> /etc/fstab
   ```

   Replace `192.168.1.100:/mnt/pool/backups` with your NFS server address and export path.

3. **Verify the mount is writable**:

   ```bash
   touch /mnt/nfs-backup/test && rm /mnt/nfs-backup/test && echo "OK"
   ```

4. **Add the volume mount to the container's `docker-compose.yml`**:

   ```yaml
   services:
     bbs:
       volumes:
         - /var/bbs/home:/var/bbs/home            # existing default volume
         - /mnt/nfs-backup:/mnt/nfs-backup        # NFS storage location
   ```

5. **Restart the container**:

   ```bash
   docker compose up -d
   ```

6. **Add the storage location in BBS**:
   - Go to **Storage** in the sidebar
   - Click **Add Location**
   - Label: `NFS Backup Volume`
   - Path: `/mnt/nfs-backup`
   - Click **Create**

7. **Create repositories as normal**, selecting the NFS location from the dropdown.

> **Important**: The NFS share is mounted on the Docker host, then bind-mounted into the container. Do not try to mount NFS directly inside the container.

---

## NFS Considerations

When using NFS storage locations, keep in mind:

- **root_squash**: NFS servers often map root to `nobody` by default, which prevents BBS from creating user-owned directories. Configure `no_root_squash` for the BBS server's IP in your NFS exports, or set the NFS share permissions to be world-writable (`chmod 777`).
- **Network reliability**: NFS mounts depend on network connectivity. If the NFS server goes offline, backup and restore operations targeting that location will fail. Local repositories on other storage locations are not affected.
- **Performance**: NFS adds network latency to every disk operation. For best performance, use a low-latency connection (same LAN, 10GbE) between the BBS server and the NFS server.
- **Locking**: BorgBackup uses file locks for repository safety. NFS supports file locking (NLM), but stale locks can occur if the BBS server loses network connectivity during an operation. Use **Break Lock** on the repository if needed.

## Best Practices

- **Keep the default location on fast local storage** for the best backup and restore performance
- **Use additional locations for overflow or archival storage** when local disk space runs low
- **Label locations clearly** so operators know which physical disk or mount they refer to
- **Monitor disk usage** on the Storage page — each location card shows used/free space
- **Test restores** from repositories on new storage locations to verify everything works end-to-end before relying on them for production backups

---

**Next:** [[Repositories]] | [[Remote-Storage]] | [[S3-Offsite-Sync]]
