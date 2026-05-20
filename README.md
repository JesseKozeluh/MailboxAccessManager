# Mailbox Access Manager

A Windows desktop application for managing Microsoft Exchange mailbox permissions, supporting both **Exchange On-Premises** (via PowerShell remoting) and **Exchange Online** (via the ExchangeOnlineManagement module).

## Download

Get the latest installer from the [Releases](https://github.com/JesseKozeluh/MailboxAccessManager/releases) page.

---

## Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Connecting to Exchange](#connecting-to-exchange)
- [Access Management](#access-management)
- [Manage Mailboxes](#manage-mailboxes)
- [History](#history)
- [Settings](#settings)
- [Troubleshooting](#troubleshooting)

---

## Overview

Mailbox Access Manager lets you grant, remove, and view the following permission types:

| Permission | Description |
|---|---|
| **Full Access** | Allows a user to open and read a mailbox |
| **Send As** | Allows a user to send email as the mailbox owner |
| **Send On Behalf** | Allows a user to send email on behalf of the mailbox owner — recipients see "from X on behalf of Y" |
| **Calendar** | Delegates calendar access at a chosen permission level (Reviewer, Author, Editor, etc.) |

---

## Requirements

- Windows 10 or Windows Server 2016 or later (64-bit)
- .NET 8 Runtime (bundled with the installer)
- **Exchange On-Premises:** network access to your Exchange server; domain membership for Kerberos authentication
- **Exchange Online:** the ExchangeOnlineManagement PowerShell module

**Installing ExchangeOnlineManagement:**
```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

---

## Connecting to Exchange

### Exchange On-Premises

1. Open **Settings** and enter the PowerShell remoting URI for your Exchange server (e.g. `http://mail.contoso.com/PowerShell`).
2. Select the appropriate **Authentication Mechanism** — Kerberos is recommended for domain-joined machines.
3. Click **Connect to Exchange On-Prem** on the main window.
4. The status indicator turns green when connected.

> **Kerberos:** No username or password is required. The application uses your current Windows session credentials.

### Exchange Online

1. Ensure the ExchangeOnlineManagement module is installed (see [Requirements](#requirements)).
2. Click **Connect to Exchange Online**.
3. A browser window will open for Microsoft modern authentication. Sign in with your Microsoft 365 account.
4. Once authenticated, the status indicator turns green.

> **Security:** Credentials are never stored by this application. Exchange Online uses browser-based modern authentication; on-premises connections use your active Kerberos session.

### Disconnecting

Click the **Disconnect** button for the relevant connection. For Exchange Online this also calls `Disconnect-ExchangeOnline` to cleanly close the session.

---

## Access Management

### Selecting a Mailbox

In the **Access Management** tab, select a mailbox from the dropdown or type a mailbox address directly into the field. The dropdown is populated from the **Manage Mailboxes** tab.

### Entering a User

Enter the **User** whose access you want to grant or remove. This can be a UPN (`user@contoso.com`), a display name, or a SAM account name.

### Permission Types

| Permission | What it allows |
|---|---|
| Full Access | Open and manage the target mailbox |
| Send As | Send email that appears to come from the target mailbox |
| Send On Behalf | Send email showing "on behalf of" the target mailbox |
| Calendar Access | Grant a specific calendar permission level (see below) |

#### Calendar Permission Levels

| Level | What the delegate can do |
|---|---|
| Reviewer | View calendar items |
| Author | View and create calendar items |
| Editor | View, create, and modify calendar items |
| PublishingAuthor | Author + create subfolders |
| PublishingEditor | Editor + create and delete subfolders |

### Granting Permissions

1. Select the mailbox and enter the user.
2. Check the permissions to grant.
3. If granting calendar access, select the desired level.
4. Click **Grant Permissions**.

### Removing Permissions

1. Select the mailbox and enter the user.
2. Check the permissions to remove.
3. Click **Remove Permissions**.

### Viewing Current Access

Click **View Current Access** to see all users who currently have permissions on the selected mailbox. Results are displayed in a table showing the user, access type, and permission level.

---

## Manage Mailboxes

The **Manage Mailboxes** tab lets you build a list of frequently used mailboxes. These appear in the dropdown on the Access Management tab.

- **Add Mailbox** — type an address and click Add
- **Remove** — select a mailbox in the list and click Remove

The mailbox list is stored in `%APPDATA%\MailboxAccessManager\mailboxes.txt`.

---

## History

The **History** tab shows a log of all permission changes made in the current session. Each entry shows the timestamp, operation (Grant/Remove), mailbox, user, and permission types affected.

History is session-only. For a persistent audit log, see `%APPDATA%\MailboxAccessManager\MailboxAccessManager.log`.

---

## Settings

| Setting | Description |
|---|---|
| Exchange PowerShell URI | The WS-Management endpoint for Exchange On-Premises (e.g. `http://mail.contoso.com/PowerShell`) |
| Authentication Mechanism | Kerberos (default) uses your Windows session. Negotiate auto-selects Kerberos or NTLM. Basic requires credentials (not recommended). Default uses the WinRM default. |
| Theme | Choose Light or Dark mode. The change takes effect immediately. |

Settings are saved to `%APPDATA%\MailboxAccessManager\settings.txt`.

---

## Troubleshooting

### Cannot connect to Exchange On-Premises

- Verify the PowerShell URI in Settings matches your Exchange server's WS-Management endpoint.
- Ensure your machine is domain-joined and you are logged in with a domain account.
- Confirm WS-Management is enabled on the Exchange server: `winrm quickconfig`
- Check your account has Exchange management permissions.

### Cannot connect to Exchange Online — module not found

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
```

### Cannot connect to Exchange Online — authentication fails

- Ensure you have an active internet connection.
- Confirm your Microsoft 365 account has Exchange Online access.
- If MFA is required, complete the prompt in the browser window that opens.

### Permission change returns an error

- Verify the mailbox address and user are correct.
- Ensure your connected account has the necessary Exchange permissions (Organisation Management or Recipient Management).
- For Send As on Exchange On-Premises, Active Directory permissions are used — ensure your account can modify AD objects.

### Viewing the application log

The application writes a detailed log to:

```
%APPDATA%\MailboxAccessManager\MailboxAccessManager.log
```

This log includes connection stages, errors with full stack traces, and PowerShell output. Share this file when reporting issues.

---

*Mailbox Access Manager — Version 1.0 — Copyright © 2026 RNTT PTY LTD*
