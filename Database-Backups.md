# Database Backups

BBS provides dedicated plugins for backing up MySQL and PostgreSQL databases. These plugins automatically dump databases before each backup operation, ensuring consistent, point-in-time database backups.

## Overview

Database backup plugins work by:
1. Running a database dump (mysqldump or pg_dump) before Borg creates the backup archive
2. Saving the dump files to a specified directory on the client machine
3. Including those dump files in the regular Borg backup
4. Allowing one-click restoration through the BBS web interface

## MySQL Backups (mysql_dump)

### Enabling MySQL Backups

1. Navigate to the client detail page
2. Click the **Plugins** tab
3. Toggle **MySQL Backup** to enabled

> **Screenshot:** Plugins tab showing MySQL Backup plugin toggle switch

### Creating a MySQL Plugin Configuration

1. On the Plugins tab, click **Add Configuration** under MySQL Backup
2. Fill in the configuration details:
   - **Configuration Name**: A descriptive name (e.g., "Production MySQL", "WordPress DB")
   - **Database Host**: Hostname or IP address (default: localhost)
   - **Port**: MySQL port (default: 3306)
   - **Username**: MySQL user with appropriate privileges
   - **Password**: MySQL password
   - **Databases**: Comma-separated database names, or "all" for all databases
   - **Dump Directory**: Local path where dumps will be stored (e.g., /var/backups/mysql)
3. Click **Save Configuration**

> **Screenshot:** MySQL plugin configuration form with all fields filled in

### Configuration Fields Explained

| Field | Description | Example |
|-------|-------------|---------|
| Database Host | MySQL server hostname or IP | `localhost`, `db.example.com` |
| Port | MySQL server port | `3306` |
| Username | MySQL user with SELECT, LOCK TABLES, SHOW VIEW privileges | `backup_user` |
| Password | MySQL password (encrypted in BBS) | `••••••••` |
| Databases | Comma-separated list or "all" | `wordpress,joomla` or `all` |
| Dump Directory | Local directory for dump files | `/var/backups/mysql` |

### Attaching MySQL Config to a Backup Plan

1. Go to the client detail page → **Backup Plans** tab
2. Create a new backup plan or edit an existing one
3. In the **Plugins** section, select your MySQL configuration from the dropdown
4. Ensure the backup plan includes the dump directory in its directory list
5. Save the backup plan

> **Screenshot:** Backup plan editor showing plugin configuration dropdown

### How MySQL Backups Work

When a backup job runs with a MySQL plugin attached:

1. Agent receives the backup job with plugin instructions
2. Before running `borg create`, the agent executes `mysqldump`:
   ```bash
   mysqldump -h HOST -P PORT -u USERNAME -pPASSWORD --single-transaction \
     --routines --triggers DATABASE > /dump/dir/DATABASE.sql
   ```
3. One `.sql` file is created per database
4. Borg then backs up the dump directory along with all other specified directories
5. The SQL dump files are included in the Borg archive

### Restoring MySQL Databases

1. Navigate to client detail → **Restore** tab
2. Select a backup archive that contains database dumps (indicated by a database icon)
3. Click **Restore Database**
4. Fill in the restore form:
   - **Select Databases**: Choose which databases to restore
   - **Target MySQL Server**: Hostname/IP of the MySQL server (can be different from original)
   - **Port**: Target MySQL port
   - **Username**: MySQL user with CREATE DATABASE and INSERT privileges
   - **Password**: Target MySQL password
   - **Rename Databases** (optional): Rename databases during restore (e.g., `prod_db` → `restored_db`)
5. Click **Restore**

> **Screenshot:** MySQL restore dialog with database selection and target credentials

The restore process:
- Downloads the SQL dump files from the Borg archive
- Connects to the target MySQL server
- Creates databases (or drops/recreates if they exist)
- Imports the SQL dump: `mysql -h HOST -P PORT -u USER -pPASS DATABASE < dump.sql`

## PostgreSQL Backups (pg_dump)

### Enabling PostgreSQL Backups

1. Navigate to the client detail page
2. Click the **Plugins** tab
3. Toggle **PostgreSQL Backup** to enabled

> **Screenshot:** Plugins tab showing PostgreSQL Backup plugin toggle switch

### Creating a PostgreSQL Plugin Configuration

1. On the Plugins tab, click **Add Configuration** under PostgreSQL Backup
2. Fill in the configuration details:
   - **Configuration Name**: A descriptive name (e.g., "Production PostgreSQL")
   - **Database Host**: Hostname or IP address (default: localhost)
   - **Port**: PostgreSQL port (default: 5432)
   - **Username**: PostgreSQL user with appropriate privileges
   - **Password**: PostgreSQL password
   - **Databases**: Comma-separated database names, or "all" for all databases
   - **Dump Directory**: Local path where dumps will be stored (e.g., /var/backups/postgresql)
3. Click **Save Configuration**

> **Screenshot:** PostgreSQL plugin configuration form

### Configuration Fields Explained

| Field | Description | Example |
|-------|-------------|---------|
| Database Host | PostgreSQL server hostname or IP | `localhost`, `pg.example.com` |
| Port | PostgreSQL server port | `5432` |
| Username | PostgreSQL user | `postgres` |
| Password | PostgreSQL password (encrypted in BBS) | `••••••••` |
| Databases | Comma-separated list or "all" | `app_db,analytics` or `all` |
| Dump Directory | Local directory for dump files | `/var/backups/postgresql` |

### Attaching PostgreSQL Config to a Backup Plan

Follow the same process as MySQL:

1. Create or edit a backup plan
2. Select your PostgreSQL configuration in the **Plugins** section
3. Ensure the dump directory is included in the backup directories
4. Save the plan

### How PostgreSQL Backups Work

When a backup job runs with a PostgreSQL plugin attached:

1. Before running `borg create`, the agent executes `pg_dump`:
   ```bash
   PGPASSWORD=PASSWORD pg_dump -h HOST -p PORT -U USERNAME \
     -Fc -f /dump/dir/DATABASE.dump DATABASE
   ```
2. One `.dump` file is created per database (using custom format with `-Fc`)
3. Borg backs up the dump directory
4. The dump files are included in the archive

### Restoring PostgreSQL Databases

1. Navigate to client detail → **Restore** tab
2. Select an archive with PostgreSQL dumps (database icon indicator)
3. Click **Restore Database**
4. Fill in the restore form:
   - **Select Databases**: Choose which databases to restore
   - **Target PostgreSQL Server**: Hostname/IP
   - **Port**: Target PostgreSQL port
   - **Username**: PostgreSQL user with CREATEDB privileges
   - **Password**: Target password
   - **Rename Databases** (optional): Rename during restore
5. Click **Restore**

> **Screenshot:** PostgreSQL restore dialog

The restore process:
- Downloads the dump files from the archive
- Connects to the target PostgreSQL server
- Creates databases if needed
- Restores using `pg_restore`:
  ```bash
  PGPASSWORD=PASSWORD pg_restore -h HOST -p PORT -U USERNAME \
    -d DATABASE /path/to/dump.dump
  ```

## Testing Plugin Configurations

Before running your first backup, test your database plugin configuration:

1. On the Plugins tab, find your saved configuration
2. Click the **Test** button next to the configuration
3. BBS queues a `plugin_test` job
4. Navigate to **Queue** to monitor the test
5. Review the test results:
   - **Success**: Plugin is configured correctly, dumps were created
   - **Failure**: Check the error log for connection issues, permission problems, or incorrect credentials

> **Screenshot:** Plugin configuration card with Test button highlighted

Common test failure reasons:
- **Connection refused**: Database server not reachable, firewall blocking connection
- **Access denied**: Incorrect username/password, or user lacks necessary privileges
- **Directory not writable**: Dump directory doesn't exist or agent user lacks write permissions
- **Database not found**: Specified database doesn't exist on the server

## Best Practices

### For MySQL Backups

- Use a dedicated backup user with minimal privileges:
  ```sql
  CREATE USER 'backup'@'localhost' IDENTIFIED BY 'password';
  GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER ON *.* TO 'backup'@'localhost';
  FLUSH PRIVILEGES;
  ```
- Use `--single-transaction` for InnoDB tables (automatically included)
- Ensure the dump directory has sufficient space (estimate database size)
- Consider backing up `all` databases to capture mysql.user and system tables

### For PostgreSQL Backups

- Use a dedicated backup role:
  ```sql
  CREATE ROLE backup WITH LOGIN PASSWORD 'password';
  GRANT CONNECT ON DATABASE your_db TO backup;
  GRANT SELECT ON ALL TABLES IN SCHEMA public TO backup;
  ```
- The custom format (`-Fc`) provides compression and selective restore capabilities
- Ensure `pg_dump` and `pg_restore` are installed on the client machine

### General Best Practices

- **Named Configurations**: Create reusable named configs for each database server. Share configs across multiple backup plans.
- **Dump Directory**: Use a dedicated directory outside web roots (e.g., `/var/backups/mysql`, not `/var/www/dumps`)
- **Encryption**: BBS encrypts all database passwords using the APP_KEY
- **Test Regularly**: Run test jobs after changing credentials or database structure
- **Monitor Space**: Database dumps can be large. Monitor disk space on both client and backup storage.
- **Retention**: Borg's deduplication handles dump file changes efficiently, but old dumps are only removed when archives are pruned

## Troubleshooting

### MySQL Issues

| Problem | Solution |
|---------|----------|
| Access denied for user | Verify username/password, check MySQL user permissions |
| Can't connect to MySQL server | Check host/port, ensure MySQL is running, verify firewall rules |
| Unknown database | Verify database names are correct, check for typos |
| Dump directory not found | Create the directory on the client, ensure agent user has write access |
| Lock wait timeout | Reduce concurrent connections, consider --skip-lock-tables for non-InnoDB |

### PostgreSQL Issues

| Problem | Solution |
|---------|----------|
| password authentication failed | Verify username/password, check pg_hba.conf settings |
| could not connect to server | Check host/port, ensure PostgreSQL is running, verify firewall |
| database does not exist | Verify database names, check spelling |
| permission denied | Grant SELECT on all tables in schema to backup user |
| pg_dump: command not found | Install postgresql-client package on the agent machine |

### Restore Issues

| Problem | Solution |
|---------|----------|
| Restore fails with "database exists" | Drop the database first, or enable force/overwrite option |
| Access denied during restore | Target user needs CREATE DATABASE and INSERT privileges |
| Syntax errors during restore | Version mismatch between dump and target server |
| Restore incomplete | Check target disk space, review restore job logs |

## Related Documentation

- [[Plugins]] — Overview of all BBS plugin types
- [[Queue-and-Jobs]] — Monitoring backup and restore jobs
- [[Troubleshooting]] — General BBS troubleshooting guide
