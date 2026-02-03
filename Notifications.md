# Notifications

BBS provides a comprehensive notification system to alert you of critical events, failed backups, and system issues. Notifications appear in the web interface and can optionally be sent via email.

## Notification Types

BBS monitors your backup infrastructure and generates notifications for these events:

### 1. Backup Failed (Critical)

**When Generated**: A backup job completes with `failed` status

**Severity**: Critical (red)

**Message**: "Backup failed for {client_name} - {backup_plan_name}"

**Details**:
- Client name
- Backup plan name
- Error message summary
- Link to job detail page

**Auto-Resolve**: Does not auto-resolve (requires manual acknowledgment)

**Actions**:
- Review job detail error log
- Fix underlying issue (permissions, disk space, etc.)
- Retry the backup job

---

### 2. Agent Offline (Critical)

**When Generated**: Agent hasn't sent a heartbeat in 3x the configured poll interval

**Severity**: Critical (red)

**Message**: "{client_name} is offline"

**Details**:
- Client name
- Last seen timestamp
- Expected poll interval

**Auto-Resolve**: Yes — resolves automatically when agent reconnects

**Actions**:
- Check if agent service is running on client
- Verify network connectivity
- Check API key validity
- Review agent logs

---

### 3. Storage Low (Warning)

**When Generated**: Repository storage usage exceeds the threshold (default: 90%)

**Severity**: Warning (yellow)

**Message**: "Low storage for {client_name} - {usage}% used"

**Details**:
- Client name
- Current storage usage percentage
- Total space and used space
- Repository path

**Auto-Resolve**: Yes — resolves when usage drops below threshold

**Actions**:
- Run prune jobs to remove old archives
- Run compact jobs to reclaim space
- Add more disk capacity
- Adjust retention policies

---

### 4. Missed Schedule (Warning)

**When Generated**: A scheduled backup hasn't run within the expected window

**Severity**: Warning (yellow)

**Message**: "Missed scheduled backup for {client_name} - {backup_plan_name}"

**Details**:
- Client name
- Backup plan name
- Expected run time
- Last successful backup time

**Auto-Resolve**: Yes — resolves when next backup runs successfully

**Actions**:
- Check if agent is online
- Verify backup plan schedule is correct
- Check for overlapping or long-running jobs
- Review job queue for backlog

---

## Notification Bell (Web Interface)

### Viewing Notifications

The notification bell icon appears in the top navigation bar:

- **Badge Count**: Shows number of unread notifications
- **Red Indicator**: At least one critical notification
- **Click to Open**: Dropdown shows recent notifications

> **Screenshot:** Notification bell with badge count in navbar

### Notification Dropdown

Click the bell to see recent notifications:

- **Title**: Brief description of the event
- **Timestamp**: When the notification was created
- **Severity Indicator**: Color-coded badge (red/yellow)
- **Mark as Read**: Click to dismiss individual notification
- **View All**: Link to full notification page

> **Screenshot:** Notification dropdown showing multiple notifications

### Notification States

- **Unread**: Bold text, included in badge count
- **Read**: Normal text, grayed out
- **Resolved**: Auto-resolved notifications are automatically marked as read

## Notification Page

Access the full notification list at `/notifications` or via "View All" in the dropdown.

### Notification List

Displays all notifications with filtering and management options:

| Column | Description |
|--------|-------------|
| **Type** | Icon indicating notification type (backup, agent, storage, schedule) |
| **Message** | Full notification message with details |
| **Client** | Client name (linked to client detail) |
| **Severity** | Critical or Warning badge |
| **Created** | Timestamp when notification was generated |
| **Count** | Number of occurrences (aggregated notifications) |
| **Status** | Unread, Read, or Resolved |
| **Actions** | Mark as read, view related job/client |

> **Screenshot:** Notification page showing list of notifications

### Filtering Notifications

Filter by:
- **Status**: Unread, Read, Resolved, All
- **Severity**: Critical, Warning, All
- **Type**: Backup Failed, Agent Offline, Storage Low, Missed Schedule
- **Client**: Dropdown to filter by specific client

> **Screenshot:** Notification filters at top of page

### Managing Notifications

**Mark as Read**:
- Click the checkmark icon next to a notification
- Notification moves to "Read" status and is removed from unread count

**Mark All as Read**:
- Button at top of page
- Marks all unread notifications as read in one click

**Delete Notification**:
- Click the trash icon
- Permanently removes the notification (admin only)

> **Screenshot:** Notification management actions (mark read, delete buttons)

## Notification Aggregation

BBS aggregates repeated notifications to prevent spam:

### How Aggregation Works

If the same event occurs multiple times (e.g., same backup fails repeatedly):

1. First occurrence creates a new notification
2. Subsequent occurrences increment the **count** field
3. Timestamp updates to latest occurrence
4. Only one notification appears in the list

**Example**:
- Backup fails at 10:00 AM (notification created, count: 1)
- Same backup fails at 10:30 AM (notification updated, count: 2)
- Same backup fails at 11:00 AM (notification updated, count: 3)
- Result: One notification with count of 3, timestamp 11:00 AM

### Viewing Aggregated Details

Click on an aggregated notification to see:
- Full occurrence history with timestamps
- Link to each related job
- Pattern analysis (e.g., "Failed 3 times in 1 hour")

> **Screenshot:** Aggregated notification showing occurrence count

## Auto-Resolve Behavior

Some notifications resolve automatically when the underlying issue is fixed:

### Agent Offline

**Trigger**: Agent hasn't polled in 3x interval

**Auto-Resolve**: When agent sends next heartbeat

**Timeline**:
1. Agent goes offline → notification created (critical)
2. Agent comes back online → notification resolved automatically
3. Notification status changes to "Resolved" and is marked as read

---

### Storage Low

**Trigger**: Storage usage exceeds threshold (default 90%)

**Auto-Resolve**: When usage drops below threshold

**Timeline**:
1. Storage hits 91% → notification created (warning)
2. Prune job runs, storage drops to 85% → notification resolved
3. Notification marked as resolved

---

### Missed Schedule

**Trigger**: Scheduled backup doesn't run within expected window

**Auto-Resolve**: When next backup runs successfully

**Timeline**:
1. Scheduled backup at 2:00 AM doesn't run → notification at 3:00 AM (warning)
2. Backup runs successfully at 9:00 AM → notification resolved
3. Notification marked as resolved

## Email Notifications

BBS can send email alerts for critical notifications.

### Configuring SMTP

1. Navigate to **Settings** → **Email** tab
2. Fill in SMTP configuration:
   - **SMTP Host**: Your mail server hostname (e.g., `smtp.gmail.com`)
   - **SMTP Port**: Port number (25, 587, or 465)
   - **SMTP Username**: Email account username
   - **SMTP Password**: Email account password
   - **From Address**: Email address to send from (e.g., `bbs@example.com`)
   - **From Name**: Display name (e.g., "BBS Backup Server")
   - **Encryption**: None, TLS, or SSL
3. Click **Test Email** to verify configuration
4. Save settings

> **Screenshot:** Settings → Email tab with SMTP configuration form

### SMTP Configuration Examples

#### Gmail

```
SMTP Host: smtp.gmail.com
SMTP Port: 587
Encryption: TLS
Username: your-email@gmail.com
Password: your-app-password (not regular password)
From Address: your-email@gmail.com
```

**Note**: Gmail requires an "App Password" if 2FA is enabled. Generate at: https://myaccount.google.com/apppasswords

#### Microsoft 365

```
SMTP Host: smtp.office365.com
SMTP Port: 587
Encryption: TLS
Username: your-email@yourdomain.com
Password: your-password
From Address: your-email@yourdomain.com
```

#### SendGrid

```
SMTP Host: smtp.sendgrid.net
SMTP Port: 587
Encryption: TLS
Username: apikey
Password: YOUR_SENDGRID_API_KEY
From Address: noreply@yourdomain.com
```

#### Mailgun

```
SMTP Host: smtp.mailgun.org
SMTP Port: 587
Encryption: TLS
Username: postmaster@mg.yourdomain.com
Password: YOUR_MAILGUN_SMTP_PASSWORD
From Address: noreply@yourdomain.com
```

### Email Notification Toggles

Configure which notification types trigger email alerts:

| Notification Type | Default | Recommended |
|-------------------|---------|-------------|
| **Backup Failed** | Enabled | Enabled (critical issue) |
| **Agent Offline** | Enabled | Enabled (infrastructure issue) |
| **Storage Low** | Enabled | Enabled (proactive maintenance) |
| **Missed Schedule** | Disabled | Optional (may be noisy) |

> **Screenshot:** Email notification toggles on Settings → Email tab

### Email Format

Email notifications include:

**Subject**: `[BBS] {Notification Type}: {Client Name}`

**Body**:
- Notification message
- Severity level
- Timestamp
- Client details
- Link to BBS web interface for more details
- Suggested actions

**Example Email**:

```
Subject: [BBS] Backup Failed: web-server-01

Severity: Critical
Time: 2024-01-15 10:30:00 UTC

Backup failed for web-server-01 (Daily Backup plan).

Error: Directory not found: /var/www/html

View details: https://bbs.example.com/queue/12345

Suggested Actions:
- Verify the backup directory exists on the client
- Check directory permissions
- Review job error log for more details
```

### Testing Email Configuration

Use the **Test Email** button to send a test message:

1. Click **Test Email** on Settings → Email tab
2. BBS sends a test email to your configured from address
3. Check inbox for test message
4. If not received:
   - Verify SMTP credentials
   - Check spam/junk folder
   - Review server logs: `/var/log/apache2/error.log`
   - Ensure firewall allows outbound SMTP traffic

> **Screenshot:** Test Email button and success confirmation

## Toast Notifications (Browser)

In addition to the notification bell, BBS shows real-time toast popups for immediate alerts.

### When Toast Appears

- New critical notification is generated while you're logged in
- Appears in top-right corner of screen
- Auto-dismisses after 5 seconds (or click to dismiss)
- Click to view notification detail

> **Screenshot:** Toast notification popup in top-right corner

### Toast Behavior

- **Critical Notifications**: Red background, alert icon
- **Warning Notifications**: Yellow background, warning icon
- **Multiple Toasts**: Stack vertically
- **Persistence**: Remains in notification list after toast dismisses

### Disabling Toasts

User preference option to disable browser toast notifications:

1. Go to **Profile** → **Preferences**
2. Toggle **Show Browser Notifications** to off
3. Save

## Notification Preferences (Per-User)

Each user can customize their notification preferences:

### Email Preferences

1. Navigate to **Profile** → **Notifications**
2. Configure:
   - **Receive Email Notifications**: Master toggle for email alerts
   - **Notification Types**: Select which types to receive via email
   - **Digest Mode**: Receive daily summary instead of individual emails
   - **Digest Time**: When to send daily digest (e.g., 8:00 AM)
3. Save preferences

> **Screenshot:** User notification preferences page

### Per-Client Notification Settings (Admin)

Admins can configure notification rules per client:

1. Client detail → **Settings** tab
2. Configure:
   - **Notification Recipients**: Additional email addresses for this client's alerts
   - **Escalation**: Send to different recipients after X failures
   - **Quiet Hours**: Don't send notifications during specified hours
3. Save

> **Screenshot:** Per-client notification settings

## Notification API (Advanced)

BBS provides an API endpoint for external monitoring systems:

### GET /api/notifications

Returns unread notifications in JSON format.

**Authentication**: API key required

**Example Request**:
```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://bbs.example.com/api/notifications
```

**Example Response**:
```json
{
  "unread_count": 3,
  "notifications": [
    {
      "id": 123,
      "type": "backup_failed",
      "severity": "critical",
      "client_id": 5,
      "client_name": "web-server-01",
      "message": "Backup failed for web-server-01 - Daily Backup",
      "created_at": "2024-01-15T10:30:00Z",
      "count": 1,
      "job_id": 456
    }
  ]
}
```

### POST /api/notifications/{id}/read

Mark a notification as read via API.

**Example**:
```bash
curl -X POST -H "Authorization: Bearer YOUR_API_KEY" \
  https://bbs.example.com/api/notifications/123/read
```

## Troubleshooting

### Emails Not Sending

**Possible Causes**:
- SMTP credentials incorrect
- Firewall blocking outbound SMTP (port 25, 587, or 465)
- From address not authorized by SMTP provider
- BBS server IP blacklisted

**Solutions**:
- Verify SMTP settings with **Test Email** button
- Check `/var/log/apache2/error.log` for SMTP errors
- Ensure firewall allows outbound SMTP: `telnet smtp.example.com 587`
- Check SMTP provider's logs or dashboard
- Verify from address is authorized sender

---

### Notification Bell Not Updating

**Possible Causes**:
- Browser cache issue
- JavaScript error on page
- Session expired

**Solutions**:
- Hard refresh browser: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)
- Check browser console for JavaScript errors
- Log out and log back in
- Clear browser cache

---

### Duplicate Notifications

**Possible Causes**:
- Same event triggering multiple notification rules
- Notification aggregation not working

**Solutions**:
- Review notification rules for overlaps
- Check database for duplicate notification entries
- Contact support if issue persists

---

### Missed Notifications

**Possible Causes**:
- Notifications disabled for that type
- Email filtered to spam
- Quiet hours configured

**Solutions**:
- Check Settings → Email → verify notification type is enabled
- Check spam/junk folder, whitelist BBS from address
- Review user notification preferences
- Check client-specific notification settings

---

## Best Practices

### Email Configuration

- **Use Dedicated Account**: Create a dedicated email account for BBS (e.g., `bbs@example.com`)
- **Authenticate Properly**: Use app passwords or OAuth when available
- **Test Regularly**: Periodically test email delivery
- **Monitor Spam**: Ensure BBS emails aren't filtered as spam

### Notification Management

- **Review Daily**: Check notification page daily for issues
- **Act on Critical**: Address critical notifications immediately
- **Mark as Read**: Keep notification list clean by marking resolved issues
- **Adjust Thresholds**: If storage low notifications are too frequent, adjust threshold in Settings

### Alert Fatigue

- **Tune Sensitivity**: Adjust storage threshold to reduce false positives
- **Use Digest Mode**: Receive daily summary instead of individual emails
- **Escalate Appropriately**: Only send critical notifications to on-call staff
- **Auto-Resolve**: Rely on auto-resolve for transient issues (agent offline, storage low)

### Integration

- **API Integration**: Use notification API to feed external monitoring (Nagios, Prometheus, etc.)
- **Webhooks**: Configure webhook notifications for Slack, PagerDuty, etc. (custom development)
- **SIEM Integration**: Export notification data to security information and event management systems

## Related Documentation

- [[Queue-and-Jobs]] — Understanding job failures that trigger notifications
- [[Settings]] — Configuring SMTP and notification preferences
- [[Troubleshooting]] — Resolving issues that cause notifications
- [[User-Management]] — Per-user notification settings
