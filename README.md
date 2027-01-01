# Sophos Security Assistant

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

Sophos Security Assistant is a Windows x64 desktop application for managing supported Sophos Firewall features through the XML API. It combines host/group workflows, network configuration, backup settings, application logging, automatic updates, continuous IPS/ATP Syslog collection, and an optional standalone desktop status widget.

Source: [github.com/eslamifar/SophosSecurityAssistant](https://github.com/eslamifar/SophosSecurityAssistant) · Releases: [github.com/eslamifar/SophosSecurityAssistant-Releases](https://github.com/eslamifar/SophosSecurityAssistant-Releases)

⬇️ Download: **[Latest Sophos Security Assistant release](https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest)**

Manager requires Windows Administrator approval at startup. If elevation is unavailable or the UAC request is cancelled, Manager closes without opening. The independent Widget does not require elevation merely to display status.

Documented version: **1.4.06**

> **Sleep more peacefully at night with Sophos Security Assistant.**

Supported firewall baseline: **Sophos Firewall 17.5 or later**

## 1.4.06

- Inspect WAN and Any source rules in **Network > Rules > WAN audit**. Check group exclusions and possible BLACKHOLE gaps without changing the firewall.
- Compare IP membership and retained hits before and after the earliest active membership. Repeated events count separately.
- Resize the audit dialog to wrap tabs and scroll long notes.
- Setup waits for the existing collector to stop before replacement. See [Help](HELP.md#wan-audit-in-1406) for interpretation and upgrade checks.



> [!IMPORTANT]
> If the public Setup is distributed without a trusted code-signing certificate, Windows may show SmartScreen/Unknown publisher. An explicit unsigned build records its verification mode during elevated installation and permits offline repair only from the exact protected Setup cache after SHA-256 verification. Signed builds additionally require valid Authenticode and the same signer for Setup and Watchdog. A publicly trusted certificate remains strongly recommended.

The guarded offline-repair protections from 1.3.98 remain in place: protected SHA-256 verification for explicit unsigned builds, strict Authenticode signer matching for signed builds, pending-deletion detection, bounded repair attempts, and duplicate-incident suppression.

## 🧭 Main workspaces

### Home

- Configure the firewall host/IP, HTTPS port, username, password, group capacity, SSL verification, and inactivity timeout. The recommended maximum group capacity is **500 IP addresses**, and 500 is the first-install default. The import target group is selected from the connected firewall's group list in Hosts > IPs.
- Open the entered Sophos Web Admin address directly, before or after saving settings.
- Verify the XML API connection and display hostname, model, negotiated API version, compatibility profile, and connected duration.
- After connecting, open **Home > Information** to review firewall identity plus the latest CPU, memory, disk, and per-interface performance received from Sophos System Health Syslog. Performance refreshes every minute, reports missing or stale data, and raises a Windows notification only after two consecutive high or critical CPU, memory, or disk samples.
- Keep the Home connection-settings group locked while connected; disconnect before changing the active host, credentials, capacity, timeout, or certificate setting.
- Automatically disconnect after a configurable inactivity period.
- Show sequential initial-load progress for Hosts, MAC/FQDN, Network, Threats, and Manage.
- Disable operational workspaces until connection and their first successful data load; disable them again after disconnect.
- Check GitHub for updates at startup and from About.
- Use **Reinstall** in About to download and SHA-256 verify the latest installer again even when the installed version is already current.
- Use the compact icon dashboard for About, Help, Widget, Web Admin, Save Settings, and Connect/Disconnect; connection, update, and initial-load messages share the dedicated status row.
- Minimize Manager to the Windows notification area without disconnecting; double-click its tray icon or choose **Show Manager** to restore it, or choose **Exit** to close it. Launching the Manager shortcut again detects the existing elevated process before requesting UAC and restores that same window instead of starting another Manager.

### Hosts

- Import IPv4 addresses from a TXT file or an online source.
- Preview valid, unique, and invalid entries before changing Sophos.
- Run a dry-run analysis and use guarded Safe/Fast batch modes.
- Require backup confirmation before production import.
- Stop safely after the current batch and roll back the last successful batch when available.
- List, search, sort, create, update, and remove IP hosts and groups.
- Treat Sophos system-generated hosts (including interface and built-in `#`/`##` objects) as read-only even when they appear in the virtual inventory.
- Edit a selected IPv4 host or network while preserving its Sophos object name.
- Support individual IPv4 hosts and canonical IPv4 network objects in CIDR notation.
- Provide virtual `# ALL` and `# DUPLICATES` inventory views.
- Select multiple group members and choose whether to remove only their group membership or also delete their IP host objects. Multiple memberships are removed with one group update; optional host-object deletions continue individually and can be cancelled between API requests. Sophos may reject host deletion when another group or policy still references the object.

#### MAC subtab

- Load MAC host objects directly from Sophos.
- Search MAC objects by host name, MAC address, or description.
- Create or edit a named MAC host containing one address or a validated list of addresses separated by commas or new lines.
- Delete a selected MAC host when Sophos confirms it is not blocked by a dependent configuration.

#### FQDN subtab

- Load FQDN hosts and FQDN host groups directly from Sophos.
- Search the selected FQDN view or group by object name, address, or group membership.
- Filter the virtual FQDN inventory by all, grouped, or ungrouped membership and edit the selected FQDN while preserving its object name and group memberships.
- Provide `ALL` and `DUPLICATE` categorized views followed by the real FQDN groups.
- Accept either an FQDN or a complete URL; complete URLs are normalized to their hostname because Sophos stores FQDN values rather than URL paths.
- Create an independent FQDN object from `ALL`, or add it to the selected Sophos FQDN group.
- Create new FQDN groups, remove a selected object from a group without deleting it, and delete independent objects when they are not referenced.

### Manage > Tools

- Tools remains disabled during connection startup and is unlocked only after Hosts, Network, and Threats have completed their initial load.
- Scan Sophos object-usage statistics and preview IP and MAC host objects with Usage 0. On SFOS 17.5, use compatibility mode: exclude system/grouped IP hosts and let Sophos validate every deletion individually so referenced objects remain untouched.
- Rename SFOS 17.5 MAC hosts through the firewall's direct WebAdmin update operation, preserving the object identity and existing Rule/configuration references instead of creating and deleting replacement objects.
- Re-scan immediately before deletion, exclude system IP hosts and grouped IP hosts, require explicit confirmation, and show per-object progress and API results in the Tools tab.
- On legacy SFOS without usage statistics, exclude hosts referenced by User/Network or Business Application firewall Rules, exclude system/grouped IP hosts, and retain Sophos' per-object dependency validation; rejected objects remain untouched and are reported.

## Development

UI changes must follow the responsive layout contract in [DEVELOPMENT.md](DEVELOPMENT.md), including resize, low-resolution RDP, DPI-scaling, wrapping, scrolling, and owned-dialog checks.

### Network

- View interfaces, interface status, zones, IP assignment, addresses, netmasks/prefixes, gateway details, MTU, and admin state.
- Edit supported interface properties while keeping the physical interface identity read-only.
- View gateway connectivity with healthy/unhealthy visual status.
- Refresh interfaces, gateway health, and static routes automatically every minute while connected, updating the Network tables and Widget from the same snapshot.
- Fall back to interface configuration when dedicated gateway entities are unavailable, and preserve the last known Widget state when a refresh returns no gateways.
- Create, edit, and delete API-managed gateways when supported; interface-managed WAN gateways must be edited through their interface.
- View, create, edit, and delete supported static routes.
- View Sophos firewall rules and rule groups in their firewall position order with ID, group, source, destination, service, action, feature, status, and group-count details. WebAdmin group metadata is reconciled with collapsed rule records so the left tree uses the real Sophos group names and lists every member; edit or delete supported rule records and enable or disable them, with automatic refresh after successful changes.
- **Experimental:** Network > Rules is still being validated across SFOS versions. Review the detected rule type and details carefully before using any available write action.
- On SFOS 17.5, automatically fall back to the validated WebAdmin rule inventory/detail protocol when the XML API returns only an empty FirewallRule template. WebAdmin-sourced rules remain read-only unless a mutation protocol has been separately validated; newer firmware continues using supported official APIs.
- Select interfaces, zones, IP families, and prefixes from validated lists.
- Availability and writable fields depend on the XML API capabilities exposed by the connected Sophos version.

### Threats

- Browse suspicious source IPs in separate All, Critical, Major, Moderate, and dynamically discovered historical severity tabs; standard severity tabs remain visible even when empty.
- Keep Severity in the All table; severity-specific tables replace that redundant column with the latest event's Destination IP immediately after Source IP.
- Show suspicious public source IPs collected from Sophos IPS and ATP Syslog events.
- Filter by **Critical**, **Major**, and optional **Moderate** severity and a configurable calendar-day period. Manager reads the firewall's configured time zone from its XML API at each connection, uses that zone to determine today's date, and preserves the calendar date carried by each Sophos event even when its reported UTC offset differs from Windows.
- Group repeated events by source IP and show attack count, latest threat, last-seen time, country, action, and interface.
- Use fixed severity colors in **All** (Critical red, Major yellow, Moderate blue); inside an individual severity tab use attack-count colors (3 or more red, 2 yellow, 1 blue), independent of sorting.
- Place the All and dynamic severity tabs above their exact From/To date-time and Target group controls. Rules and Logs use the same top navigation; Logs has its own date-time range.
- Sort each threat inventory by Last seen descending initially; select any column header to switch sorting to that field and toggle ascending/descending order.
- Show attack-event counts in the Widget and every Threats tab, matching Sophos Reports. The Threats table still groups repeated events by IP and shows both event and unique-IP totals in its footer.
- Show whether each exact IP or containing CIDR network object already belongs to Sophos groups.
- Select one or more public IPs and add them to an existing Sophos IP group.
- Follow per-IP group-addition progress and cancel remaining operations after the current request finishes.
- Use the first Target group entry as an explicit selection prompt; adding selected IPs is blocked until a real Sophos group is selected.
- Review current timed Rule memberships, upcoming expirations, overdue entries, and recent expiration outcomes in **Expirations**, which reloads shared Rule state every 60 seconds while visible.
- In **Rules**, a green row means the enabled automatic Rule is genuinely managed by a running, configured, unpaused and recently reporting Windows service; the Automation checkbox alone does not make a row green. Add, Edit, Delete, Enable and Disable reload the persisted shared list after success. Each failure can trigger the separately configured Rule-failure email. Three consecutive failures pause automation; the service then retries the Sophos connection with bounded backoff and automatically resumes and requests catch-up evaluation after recovery.
- Double-click an IP in a threat or membership table to view its complete stored attack history and Rule-automation activity.
- Review All, Critical, Major, and Moderate threats over an exact From/To date-time range. **Previous day** and **Next day**, placed before From, select a complete adjacent day; Next day is disabled on today. Live resets From to today at 00:00:00 and advances To to the current time on every 5-second auto refresh, including across midnight; changing either timestamp manually preserves a fixed historical range.
- Chart daily Critical, Major, Moderate, and other threat-event trends over an exact From/To date-time range in **Trends**. Previous day and Next day select a complete adjacent day and Next day is disabled on today. Live mode advances To to the current time every 30 seconds, while disabling it preserves a fixed historical range; click a day to display its exact severity totals and every attacking IP, then double-click an IP for its full history.
- View the Windows collector service state and controls in Manage > Config.
- Verify that Sophos Log settings target this computer, use UDP 514, enable IPS/ATP, Firewall, and System Health forwarding, and use a severity threshold suitable for Moderate events.
- Distinguish explicit Sophos detection severity from Syslog transport priority. Legacy IPS records use `rule_priority` when detection severity is absent; transport priority remains the final fallback.
- Report received, stored, non-threat, missing-source, unknown-severity, and other rejected message counts, plus total stored events, unique source IPs, current-service accepted events, and last packet/threat times.

#### Threat Collector setup

The installer creates the `SophosSecurityAssistantThreatCollector` Windows service, starts it automatically, adds a Windows Firewall inbound rule for UDP 514, and configures restart recovery after unexpected service failures. The service continues collecting while the desktop application is closed. A separate automation heartbeat lets Manager and Widget detect a stopped Rule worker even when the Windows service itself is still running.

In Sophos Web Admin:

1. Open **System services > Log settings**.
2. Add or edit a Syslog server whose address is the management computer's Sophos-facing IP.
3. Set the port to **514** and the severity to **Information** if Moderate events are required.
4. Enable the Syslog destination for **IPS > Anomaly**, **IPS > Signatures**, and **Advanced threat protection > ATP events**.
5. Apply the settings. Setup restarts the collector during an upgrade; use Manage > Config if the diagnostic counters do not appear.

Important behavior:

- The Sophos Reports page reads historical data stored on the firewall; the collector only receives events forwarded after Syslog was configured and the service was running.
- Existing historical report rows cannot be backfilled through Syslog.
- Export IPS/IDP or ATP rows from Sophos **Log viewer** as CSV, then use **Threats > Rules > Import threat CSV** to backfill local Threat history. The importer validates rows, preserves each event's severity, skips duplicates, reports rejected rows, and requests a catch-up evaluation across every enabled automatic Rule. Each Rule continues to use its own severity criteria and target group.
- Firewall, web, antivirus, and other non-IPS/ATP messages may be received but are counted as non-threat logs and are not added to the Threat IP table.
- Threat data is stored at `%ProgramData%\SophosSecurityAssistant\Threats\threats.jsonl`.
- Collector diagnostics are stored in the same Threats directory; limited rejected-message samples are written under `%ProgramData%\SophosSecurityAssistant\Logs`.

### Threat Rules

- Rules is followed by Logs in Threats. Edit Order directly or drag rows to reorder them; select Enabled to save the state immediately, and double-click a Rule row to edit it. The service evaluates enabled automatic Rules in that order. Logs shows Windows-service Rule activity with date and search filters.
- Rules act on threat source IPs and Sophos groups only; there are no email-action Rules yet.

> **Required Sophos rule hardening:** Adding a detected IP to a Hacker group does not, by itself, guarantee that Sophos Business Application rules for published servers will reject it. On every WAN-to-LAN Business Application rule that publishes an internal service, add `Hacker-Manual`, `Hacker-Moderate`, `Hacker-Major`, and `Hacker-Critical` to **Blocked client networks**. Keep IPS enabled as an additional layer. The audit supports conventional and alternate/legacy FirewallRule XML layouts. Some SFOS/API combinations return only an empty FirewallRule template instead of the configured rule inventory; the application identifies that as **audit unavailable**, not as proof that a WAN rule is missing or disabled, and asks for Web Admin verification. The top-level WAN-to-LAN drop rule should also be retained, but it is not a substitute for the per-rule blocked-client setting on legacy SFOS releases. There is a short interval between the first detected event and automatic group membership, and connections established before membership may remain active until they close or expire. Enable **Firewall** log forwarding to the collector as well as IPS/ATP logs; post-block verification records an **ENFORCEMENT FAILURE** when Sophos subsequently allows a new connection from an actively blocked IP.

### Manage

- Organize management features into **Backup / Restore**, **Device Power**, **Service**, and **Email** subtabs.
- View and control the Threat Collector Windows service from the Service subtab.
- Load existing Sophos backup settings.
- Configure and apply Local, Email, or FTP backup modes and Never/Daily/Weekly/Monthly schedules.
- Preserve stored Sophos encryption and FTP passwords unless a replacement is entered.
- Request an immediate configuration backup.
- Persist the latest successful in-app backup request and its Local, Email, or FTP type in the local widget state.
- Show only the backup date/time and Local, Email, or FTP type on the Widget's Last backup card.
- Treat Widget history as optional local metadata: a history write/read failure is logged and does not change a successful Sophos backup result.
- Refresh backup status every 10 seconds. After the FTP password is entered once, Manager protects it for the current Windows user and can count remote files and archive later FTP backups without requiring it again each session. Sophos itself does not return stored FTP passwords through XML API.
- Open the configured FTP destination in Windows Explorer without placing credentials in the URL.
- Restart, shutdown, direct backup download, and restore-file upload remain unavailable when they are not exposed by the supported XML API; use Sophos Web Admin for those operations.
- Create, double-click to edit, duplicate, enable/disable from the Enabled cell, drag to reorder, and delete up to 10 locally stored threat rules.
- Keep the visibly selected Rule synchronized with Edit, Duplicate, Enable/Disable, Delete, and Preview / Apply actions after the grid refreshes.
- Match public source IPv4 addresses by attack count, selected Critical/Major/Moderate severities, and a rolling minute/hour/day window.
- Preview matching IPs and their current Sophos memberships before manually applying a rule to its target IP group.
- A Rule uses its own rolling time window, independent of the Threats From/To filter. If every match already belongs to the target group, Preview reports that no changes are needed and does not offer Apply.
- When no IP matches, explain the severity totals inside the selected rolling window and whether the configured attack threshold was reached.
- Keep existing group memberships intact, reuse existing host objects, and support permanent or expiring rule-created memberships.
- Process expired memberships after a successful connection or before applying another rule, without removing memberships still required by another rule.
- Optionally run enabled rules automatically in the Windows service whenever a matching-severity threat arrives.
- Keep one effective automatic severity per IP: higher-severity matches promote the IP and remove lower-severity group memberships, lower-severity matches cannot downgrade it, and stronger same-group Rules may extend but never shorten its expiration.
- Auto-refresh Threats Logs every 60 seconds while visible; Live mode advances To to the current time, while disabling it preserves a fixed historical range.
- Browse All, Critical, Major, and Moderate threat tables in pages of 100 source IPs using the separate Previous and Next controls below the table; sorting is applied to the full result set and Export includes every row, not only the visible page.
- Use **Manage > Config > Set up automatic Rules** for an administrator-approved connection test and protected service-credential setup. The form supports an IPv4/CIDR allowlist, per-minute change limit, and optional catch-up evaluation of stored threats within Rule windows. If the main Sophos host, port, username, or password changes after automation is configured, Manager shows a persistent action-required warning until **Test and enable** succeeds with the current credentials.
- Max changes / minute delays excess queued additions until the next minute; the IP/CIDR allowlist excludes trusted addresses and networks; stored-threat catch-up is a one-time evaluation of events still inside enabled Rule windows.
- Create, edit, preview, manually apply, and enable automatic shared Rules from the elevated Manager. Both Manager and the Threat Collector use `%ProgramData%\SophosSecurityAssistant\Rules`.
- Rename a selected IP host group from Hosts > Groups using the Edit button or by double-clicking the group. Members are preserved, and matching Rule targets and tracked timed memberships are migrated to the new name.
- Service credentials and automation configuration stay protected under `%ProgramData%\SophosSecurityAssistant\Automation`. Once configured and unpaused, enabled automatic Rules run in the service without Manager elevation or an open Manager window. The Rule checkbox alone does not configure service credentials; use the setup button once. If shared Rules storage is unavailable, Manager falls back to personal manual-only Rules.
- Local Windows users with access to the shared Rules directory can change automatic Rules, which may cause the service to make Sophos changes using its configured credentials. Grant this access only on trusted workstations.
- Deduplicate queued IP/severity evaluations, avoid changing existing manual memberships, maintain expirations while Manager is closed, and pause automatically after three consecutive failures.
- Manage > Config shows the collector status, Start/Restart/Stop/Windows Services controls, the automatic-Rule setup button, and configurable folders for automatic-block CSV history and FTP backup copies. Restart waits for Windows to confirm a complete stop before starting the service again, then verifies that it reaches Running. Automatic-block CSV rows include source and destination IPs; older rows receive a blank destination during schema migration. If Critical.csv, Major.csv, or Moderate.csv is moved or deleted, the running service recreates the missing file with the correct header within about ten seconds. Manager itself now requires Administrator approval at startup; automatic service execution continues independently after Manager closes.
- The Windows-service section now shows credential readiness and searchable per-IP automatic-Rule activity, including the exact expiry date and whether an expired IP was removed from its group or retained by another Rule. Last run in the Rules grid refreshes while the tab is open when the service updates a Rule.
- Service activity excludes manual Apply; it records automatic additions, failures, expiry removals, and matching IPs already managed or already in the target group. It remains empty until the service has automation credentials and checks a matching automatic Rule. The Last report timestamp is historical, not a live-error indicator.
- Filter Service activity to the last 24 hours, 7 days (default), 30 days, or all time. The grid displays at most the newest 100 matches and reads history newest-first.
- If an IP is already in the target group, automatic evaluation preserves its existing membership and duration. A Rule expiry is created only when that Rule actually adds the IP.
- After each successful IP addition, Manager reloads Sophos membership and refreshes every Threats severity tab; it also detects service-side additions and expiry removals while Threats or Manage > Config is open.
- Successful automatic service additions are appended to separate Critical, Major, and Moderate CSV files with block time, block-until time (or Permanent), source IP, Rule, and group. Existing tracked automatic memberships fill missing rows on their next evaluation, without duplicate CSV entries. Older CSV files are migrated and historical expiry values that cannot be reconstructed are marked Unknown. The folder is configured in Manage > Config.
- Before an immediate FTP backup, Manager requires the FTP password when no protected copy exists; cancelling the password prompt cancels the backup request. A successful request is copied from the FTP destination into the configured local archive folder, and the password is protected for the current Windows user for later copies.
- If Sophos or the FTP server still has the new backup file locked, Manager retries the local copy every five seconds for up to two minutes instead of failing on the first busy-file response.
- Manual Preview / Apply displays each IP's outcome as it happens; Cancel stops before the next IP after any in-flight request completes. A completed run shows OK and preserves partial results.
- Manage > Email saves SMTP host, port, encryption mode, authentication, sender, reply-to, default recipients, timeout, and an optional one-line site heading. Every Manager and Threat Collector email includes that heading and a footer identifying the Sophos URL, reported model, configured device address, API version, compatibility profile, and firewall time zone. The SMTP password is encrypted for the current Windows user.
- Choose the local delivery hour for the previous day's threat summary from 00:00 through 23:00; the Threat Collector sends it on its first check at or after that hour, once per day.
- Optionally email when an existing gateway changes between connected and disconnected states. Initial discovery does not generate an alert; the message includes the gateway identity, interface, previous/current state, raw Sophos status, and event time.
- Email headings combine the configured site name with the message title (and date where applicable) for daily summaries, backup results, and attack alerts.

### Logging

- View application logs over an exact From/To date-time range with automatic refresh and optional Live mode.
- Filter entries by Connection/API, Hosts/Groups, Network, Threats/Rules, Backup/Restore, Updates, Email, or Application category.
- Refresh manually, copy all displayed text, clear only the view, or open the log folder.
- Open **Privacy-protected diagnostic reporting** only in **Manage > Config** to preview the exact pending JSON and manually send it directly to `https://api.eslamifar.com`. Endpoint, client-ID, and secret configuration are deliberately not exposed in the UI. Version 1.4.04 retains secure per-installation HMAC enrollment only after manual approval or explicit automatic-upload consent; **Repair access** can renew missing local access without exposing credentials. A separate explicit opt-in can permit automatic uploads after errors, once daily at a chosen local time, at application startup, and at exit. Each trigger can be enabled independently and consent can be withdrawn at any time. Scheduled/start/exit triggers only send already-pending Error/Fatal diagnostics; they do not create usage or lifecycle telemetry.
- Reports contain only a bounded application/version, component/category, severity, exception type, sanitized stack trace, timestamps, occurrence count, generic OS/.NET versions, and cryptographic identifiers. Exception messages, log text, usernames, passwords, secrets, tokens, IPv4/IPv6 addresses, MAC addresses, email addresses, URLs, hostnames, user paths, and raw client IDs are excluded or rejected by both client and server validation. The per-installation HMAC secret is protected by Windows DPAPI and is never included in a report.
- This is privacy-protected rather than network-anonymous: any direct HTTPS service and its IIS/reverse-proxy layer can inherently observe the connection source IP. The Receiver report database does not store that IP, and raw client IDs are replaced with a server-peppered tag. Review the preview before manual submission and configure IIS/proxy access-log retention according to your privacy policy.
- Application logs are stored under `%LocalAppData%\SophosSecurityAssistant\logs`.
- Logs roll daily; choose a 14, 30, 60, 90, 120, 180, 270, or 365-day retention period under Manage > Config.

### Desktop widget

- Run as an independent process from the main `SophosSecurityAssistant.UI.exe --widget` executable; closing Manager does not close the Widget.
- Show Manager connection heartbeat, gateway health, latest successful in-app backup and its type, and the number of threats received during the current local calendar day in a shorter four-card layout.
- Integrate Threat Collector and automatic Rule-engine health into the Threats card. Show a red actionable state for a stopped collector, unavailable or stale Rule status, missing Rule credentials, paused automation, consecutive failures, or no enabled automatic Rules, and show a deduplicated Windows notification when the condition changes.
- Highlight disconnected gateways, notify when a gateway newly needs attention, and make every status card open Manager directly at Home, Network > Gateways, Manage > Backup / Restore, or Threats as appropriate. Opening Threats from the Widget selects today from 00:00:00 through 23:59:59 and runs Refresh.
- Color the latest backup green up to 10 days old, amber from more than 10 through 30 days, and red when older or unavailable.
- Refresh status every 10 seconds and show a Windows notification when a new threat arrives after the Widget starts.
- Open or close the Widget from Manager, and open or restore Manager from the Widget or its tray menu; controls follow the current process and window state.
- Restore an already-running Manager when it is hidden in the notification area instead of attempting to start another instance.
- Use an embedded multi-resolution Widget window/tray/shortcut icon, show it from the notification-area icon, close it explicitly, and prevent multiple Widget instances.
- Optionally start the Widget with Windows or launch it after Setup. Manager, Widget, and Uninstall shortcuts are grouped under Sophos Security Assistant in the Start Menu; upgrades remove obsolete standalone shortcuts.

### Help

- Open the installed Microsoft Compiled HTML Help (`.chm`) file from Home.
- Read the browser-friendly [pre-installation Help](HELP.md) directly on GitHub.
- Download the versioned standalone Help (`SophosSecurityAssistant-Help-v<version>.chm`) from each GitHub Release without installing the application.
- Browse categorized Home, Hosts (IPs, Groups, MAC and FQDN), Network, Threats, Manage, Logging, setup, and troubleshooting topics.
- Use the built-in table of contents, index, and full-text search.

## Updates

- The application checks the dedicated `SophosSecurityAssistant-Releases` repository.
- Update metadata comes directly from the latest GitHub Release tag and installer asset; no separate `version.json` manifest is used.
- Manager checks at startup and every 10 minutes while it remains open. Unchanged GitHub Releases use a lightweight conditional ETag response. Network failures back off subsequent checks to 20, 40, and at most 60 minutes; a successful check restores the 10-minute interval.
- When a newer version exists, the automatic update prompt is shown once for that version. The title keeps the update notice visible, and About can run another check on demand.
- The main title shows the installed version and keeps an update-available notice visible while a newer release exists.
- Versions are compared numerically, so `1.3.52` is newer than `1.3.51`.
- Downloads support progress, Pause/Resume, and Cancel.
- The update cache keeps only the installed version and the version being downloaded or installed. When no update is pending, it keeps the installed version and only the newest previous version. Active <code>.download</code> files are preserved, while older version folders are removed on a successful update check.
- The installer SHA-256 digest supplied by GitHub is verified before Setup starts.
- If in-app download or verification fails, the direct HTTPS release link is shown for browser download.
- When closing normally with Alt+F4 or the Close button, the application clears its connection state first. The Threat Collector service continues running.

For upgrades, close Manager and Widget, run the new Setup as Administrator, and keep the existing installation directory. Before replacing files, Setup stops the installed Threat Collector and waits for it to finish. If Windows safely stops the primary service, Setup validates the copied executable, creates or reconfigures the service for Automatic startup, restores the UDP 514 firewall rule, and starts it. If Windows instead retains the primary service name in `pending deletion`, Setup completes the upgrade through a protected Recovery Collector so Syslog collection can continue. The maintenance path also recognizes a secondary Recovery Collector when Windows retains the first recovery record. Manager, Widget, and the Repair Watchdog recognize both recovery names and retire them after the primary service returns. Setup logging is enabled. After Setup completes, open Threats and confirm either the primary or a Recovery Collector reports Running.

## Requirements and initial configuration

- Windows x64 and administrator privileges for installation/service control.
- Sophos Firewall 17.5 or later.
- Enable XML API access in Sophos and allow the management computer's IP.
- Configure Syslog as described above to use the Threats workspace.
- Enter firewall-specific credentials locally after installation; redistributable builds do not include `appsettings.json`.

## Known API limitations

The application deliberately disables operations that the supported Sophos XML API does not expose reliably, including device restart/shutdown, downloading a locally stored backup, and uploading/restoring a backup file. Some gateway, interface, route, and backup fields vary by SFOS/API version and are enabled only when supported.

The integration layer keeps the official XML API, the official SFOS 22 REST API, and internal Web Admin Controller requests separate. Firmware/API discovery selects a `SophosCompatibilityProfile` and capability set for SFOS families through version 22; unknown firmware is handled with safe read-only probes. The internal `mode=55` IP-group rename request is version-scoped to its validated SFOS 17.5 profile. Diagnostic Web Admin request capture stores sanitized metadata only and must never be treated as a public, stable Sophos API contract.

## Build

Requirements: Visual Studio 2026 with the .NET desktop development workload (or .NET 10 SDK 10.0.100 or later) and Inno Setup 6. A publicly trusted Authenticode Code Signing certificate is strongly recommended; `-AllowUnsigned` is an explicit fallback for controlled deployments.

```powershell
$env:SSA_SIGNING_CERTIFICATE_THUMBPRINT = 'CERTIFICATE_THUMBPRINT_WITHOUT_SPACES'
build\Build-Installer.cmd -Version 1.4.06
```

The self-contained installer and versioned standalone CHM Help are written to `artifacts\setup`. With a configured code-signing certificate, the release builder signs first-party binaries and Setup with SHA-256 and timestamps them. When the project owner deliberately uses `-AllowUnsigned`, Windows may display an Unknown publisher/SmartScreen warning and that limitation must be disclosed in the GitHub Release notes. Publish Setup and Help as GitHub Release assets. See [CHANGELOG.md](CHANGELOG.md) for version history and [build/README.md](build/README.md) for certificate-store and signing details.

Release builds obfuscate all first-party Manager, Widget, API, Core, Infrastructure, Models, and Services assemblies. The release builder also starts both packaged Manager and Widget modes with strict smoke-test error handling before compiling Setup.
