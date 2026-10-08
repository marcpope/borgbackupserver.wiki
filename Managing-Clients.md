# Managing Clients

Clients represent the individual machines you want to back up. Each client runs the BBS agent software, which communicates with the BBS server to execute backup and restore jobs.

## Client List Page

The client list page (`/clients`) provides an overview of all registered backup clients.

![Client list page showing search bar, stat cards, and client table](img/clients-list.jpg)

### Features

- **Search bar**: Filter clients by name, hostname, IP address, or operating system
- **Stat cards**: Quick summary of total clients, online count, offline count, and total storage
- **Client table**: Displays all clients with the following columns:
  - **Name**: Client display name, with the client's location under it when one is set
  - **Agent Version**: Currently installed agent version
  - **Last Successful**: When the last backup succeeded
  - **Missed Since Success**: Backup attempts that failed since the last successful one
  - **Restore Points**: Number of archives across the client's repositories
  - **Size**: Combined size of all repositories for this client
  - **Schedules** (calendar icon): Number of backup plans
  - **Repositories** (disk icon): Number of repositories. Under the count, the storage locations and Remote SSH hosts those repositories live on, by name.
  - **Profile**: The client's [[client profile|Client Profiles]], if any
  - **Owner**: The user who owns the client
  - **Status**: Online, offline, setup or error

### Status Indicators

- **Green (online)**: Agent has checked in within the last 5 minutes
- **Gray (offline)**: Agent hasn't been seen for more than 5 minutes
- **Blue (setup)**: Client is newly created and agent hasn't connected yet
- **Red (error)**: Agent reported an error or is in a problematic state

## Adding a Client

To add a new backup client:

![Add new client](img/add-client.jpg)

1. Click the **Add Client** button on the client list page
2. Enter a **Name** for the client (e.g., "Web Server 01", "Database Server - Production")
3. Optionally enter a **Location** (up to 100 characters, e.g. "Frankfurt DC, rack 4"). It shows under the client name in the client list and in the client page header.
4. Choose a **Client Profile** — the kind of machine this is. The profile decides what this client's first backup plan is filled in with and how patient BBS is when it drops out mid-backup. See [[Client Profiles]].
5. If you're an administrator, you can pick a user under **Assign to User** (which user account owns this client). A non-admin user who has been allowed to add clients always owns the clients they add. See [[User Management]].
6. Click **Create Client**

Upon creation, BBS automatically generates:
- A unique **API key** for agent authentication
- An SSH key pair (Ed25519) for secure borg repository access
- A dedicated Unix user account (`bbs-{agent-id}`) on the server

The API key is displayed once after creation. You'll need this key to configure the agent on the client machine. See [[Linux Agent Setup|Agent Setup]] for installation instructions.

## Client Detail Page

Click on any client in the list to access the detailed client view. The detail page is organized into tabs:

![Client Overview](img/client-overview.jpg)

### Overview Tab

Displays system information and current status:

- **System Information**:
  - Hostname
  - Operating system and version
  - Last heartbeat timestamp
  - Current IP address
  - Uptime

- **Software Versions**:
  - BBS agent version (with "Update Available" indicator if outdated)
  - BorgBackup version
  - Python version

- **Statistics**:
  - Total repositories
  - Total backup size
  - Total archives
  - Last successful backup

### Plugins Tab

![Plugins Tab](img/client-plugins.jpg)

Configure and enable plugins for this specific client. Plugins extend BBS functionality with features like:

- **MySQL Database Backup**: Automatically dump MySQL databases before backup
- **PostgreSQL Database Backup**: Automatically dump PostgreSQL databases before backup
- **Shell Hooks**: Run custom scripts before/after backup
- **S3 Sync**: Automatically sync backups to Amazon S3 or compatible storage
- **Email Notifications**: Send email alerts on backup success/failure
- **Health Checks**: Ping external monitoring services (e.g., healthchecks.io)

For each plugin:
- **Enable/Disable** toggle
- **Configure** button to set plugin-specific settings
- Link to saved configurations (plugin configs can be reused across multiple clients)

### Repositories Tab

![Repo Tab](img/client-repos.jpg)

Lists all BorgBackup repositories configured for this client. See [[Repositories]] for detailed information about creating and managing repositories.

Features:
- **Create New Repository** button
- Repository list showing:
  - Repository name
  - Encryption mode
  - Size
  - Archive count
  - Last backup timestamp
- Actions: View, Edit, Delete

### Schedules Tab

![Schedule Tab](img/client-plans.jpg)

Manages backup plans and schedules. See [[Backup-Plans]] for detailed information about creating and configuring backup plans.

Features:
- **Create New Plan** button
- List of configured backup plans showing:
  - Plan name
  - Repository
  - Schedule frequency
  - Last run time
  - Next run time
  - Status (enabled/disabled)
- Actions for each plan:
  - **Run Now**: Trigger an immediate backup
  - **Edit**: Modify plan settings
  - **Toggle**: Enable/disable the schedule
  - **Delete**: Remove the plan

### Restore Tab

![Restore Tab](img/client-restore.jpg)

Browse backup archives and restore files. See [[Restoring-Files]] for detailed information about the restore process.

Features:
- List of all recovery points (archives)
- File browser for exploring archive contents
- File search across all archives
- Restore options (original location, alternate directory, or download)

## Editing Clients

![Client detail page](img/client-overview.jpg)


To edit a client:

1. Navigate to the client detail page
2. Click the **Edit** button
3. Modify the client name or owner, override server hostname and port, enable WAKE ON LAN for clients on same network as BBS.
4. Click **Save**

The Edit Client window has these fields. Users without admin rights see only Client Name and Location.

| Field | Description |
|-------|-------------|
| **Client Name** | Display name |
| **Location** | Optional, up to 100 characters. Shown under the name in the client list and in the client header. Clear it to remove it. |
| **Client Profile** | See [[Client Profiles]] (admins only) |
| **Owner** | The user who owns this client (admins only) |
| **Alert when offline** | On by default. Turn it off for laptops and desktops that are switched off by design. With it off, BBS sends no offline alert for this client and no "back online" alert. Backups and missed-backup alerts still work as usual. The client header shows "Offline alerts off" while it is off. (Admins only) |
| **Server Host Override** | The address this client's agent uses to reach the server, for agents connecting from outside your network. Hostname or IP address only: no `http://`, port or path. Leave empty to use the global setting. (Admins only) |
| **SSH Port Override** | The SSH port this client's agent uses, when it differs from the global setting (admins only) |
| **Wake-on-LAN** | Wake the client with a magic packet when a backup is due. Only works when the BBS server is on the same network as the client. (Admins only) |

## Deleting Clients

To delete a client:

1. Navigate to the client detail page
2. Click the **Delete** button
3. Confirm the deletion

**Warning**: Deleting a client will delete all data associated with that client. Make sure you want to do that. 

## Updating Agent or Borg Version

BBS can remotely update the agent or BorgBackup software on client machines:

1. Navigate to the client detail page (Overview tab)
2. If an update is available, you'll see an **Update Available** badge
3. Click **Update Agent** or **Update Borg**
4. Confirm the update

The update is queued as a task, and the agent will download and install the new version on its next poll cycle. The agent will automatically restart after updating itself.

Only an admin or the client's owner can update the agent or borg on a client. Other users who have access to the client don't see the update buttons.

---

**Next:** [[Linux Agent Setup|Agent Setup]] | [[Client Profiles]] | [[Repositories]] | [[Backup-Plans]]
