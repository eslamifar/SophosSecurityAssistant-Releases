# Sophos Security Assistant Help

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

Version **1.4.06** · Sophos Firewall 17.5 or later · Windows x64

> **Sleep more peacefully at night with Sophos Security Assistant.**

This browser-readable guide is provided with every release so users can review the application before installing it. The GitHub Release also includes the complete searchable Microsoft Compiled HTML Help file, `SophosSecurityAssistant-Help-v1.4.06.chm`.

## WAN audit in 1.4.06

Connect to Sophos, open **Network > Rules**, then select **WAN audit**. This read-only report does not create rules or change exclusions. If group inventory is unavailable, check access and reload the rules before drawing conclusions.

- **WAN / Any** includes WAN, Any and unknown source zones across destinations. A WARNING identifies missing group exclusions in the returned policy. Unverified means the response did not establish the exclusions. Compare the public IP, service, destination and rule order in Sophos. A BLACKHOLE candidate is a possible match, not proof that it intercepts the traffic.
- **Membership** compares active SSA entries with the returned group members. Verify the address directly when only the host name matches. An exact address confirms membership only.
- **Hits** counts retained threat events by source IP, including repeats. Before and Since use the earliest currently active membership for that IP. Without an active membership the events appear under NoActiveBlock. KnownConnectionIDs counts distinct nonzero IDs. Hits after membership do not establish that traffic passed.
- **Firewall evidence** shows selected actions from the latest 3,000 activity records. Compare the timestamp, rule and action with the original firewall log. Current rule names and actions can differ from historical values.

Resize the window to wrap the tabs. Scroll the notes or the grid to view long group lists. After upgrading, reconnect and compare the same IP and time range in both systems.

## 🛡️ Automatic Rule resilience

Automatic Rules now use a persistent bounded queue that survives service restarts, prioritizes recent high-severity sources, reuses one Sophos connection and inventory snapshot per batch, and verifies saved memberships against the live firewall before treating an IP as managed. The Widget reports credential problems and aged backlogs. The Watchdog repairs damaged Automation/Rules permissions and malformed primary Collector registration before falling back to a Recovery Collector. Group-family rollover from 1.4.04 remains available.

If application files are missing, the watchdog can use the last successful Setup cached in protected ProgramData storage. Before unattended repair it always verifies the cached SHA-256. Signed releases additionally require valid Authenticode and a Setup signer matching the watchdog signer. Explicit unsigned builds are restricted to the exact Setup cached by elevated installation. Repair attempts are limited to one per hour and three per 24 hours.

> **Unsigned-build limitation:** Windows may display an Unknown publisher or SmartScreen warning. A publicly trusted code-signing certificate remains strongly recommended for distributed releases.

The guarded recovery controls from 1.3.98 remain active, including protected SHA-256 verification, strict signer matching for signed builds, bounded repair attempts, pending-deletion detection, and duplicate-incident suppression.

## 🧭 Contents

- [Requirements and installation](#requirements-and-installation)
- [Home and connection](#home-and-connection)
- [Hosts](#hosts)
- [Network](#network)
- [Threats and automatic Rules](#threats-and-automatic-rules)
- [Required firewall hardening](#required-firewall-hardening)
- [Manage](#manage)
- [Logging](#logging)
- [Desktop Widget](#desktop-widget)
- [Updates](#updates)
- [Troubleshooting](#troubleshooting)

## 📦 Requirements and installation

- Windows 10 or Windows 11 x64.
- Administrator approval is required when Manager starts and for installation or service control.
- Sophos Firewall 17.5 or later with XML API enabled and the Manager computer's IP allowed.
- UDP 514 Syslog forwarding is required for Threats and performance monitoring. Forward IPS/ATP, Firewall, and System Health events.
- Setup validates the collector executable, creates/configures and starts `SophosSecurityAssistantThreatCollector`, checks every Windows Service Control result, and creates its Windows Firewall rule. Setup logging is enabled for installation diagnostics.
- Upgrades preserve user settings and stop Manager, Widget, and the collector safely before replacing files.

⬇️ Download the latest Setup and standalone CHM from the **[latest GitHub Release](https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest)**.

## Home and connection

Enter the Sophos host/IP address, HTTPS port, XML API username and password, optional SFOS 22 REST API key, group capacity, auto-disconnect choice, and SSL verification preference. The recommended maximum capacity is **500 IP addresses per group**, and a first installation defaults to 500.

Password and REST API key values are protected with Windows DPAPI for the current Windows user and are not stored as plain text. Existing legacy plain-text settings are migrated automatically.

Manager tests compatibility after connection and enables supported management areas. The optional REST key is used only for the official SFOS 22 REST capability probe; the primary management workflow uses XML API.

After connecting, **Home > Information** shows firewall identity and the latest CPU, memory, disk, and per-interface performance received from Sophos System Health Syslog. The collector persists these records while Manager is closed; Manager refreshes the view every minute and marks data older than five minutes as stale. Two consecutive high or critical CPU, memory, or disk samples trigger one Windows notification; a healthy sample resets the alert state. If no data appears, enable Sophos System Health Usage logging to this computer on UDP 514.

## Hosts

### IPs

- Import IPv4 addresses from a TXT file or online source.
- Select an existing target group before analysis/import.
- Respect the configured group capacity.
- Use Dry Run before changing Sophos.
- Stop safely after the current batch or roll back the last supported batch.
- The selected target-group list is locked while an import is running.

### Groups

Browse IP groups and memberships, search, export, add groups or IP/network objects, edit host name and address, and remove selected members. Multiple removals use the bulk-capable workflow and can be cancelled between requests. Double-click an IP to edit it; deletion requires confirmation.

MAC and FQDN pages provide equivalent supported object-management workflows.

## Network

View and manage supported interfaces, gateways, static routes, and firewall rules. While connected, interfaces, gateway health, and routes refresh every minute from one network snapshot. The Widget uses the same gateway state.

> **Experimental:** The **Network > Rules** workspace is still being validated across SFOS versions. It provides ROOT/group navigation and readable rule details, but you should verify the detected rule type and values before using an available add, edit, delete, enable, or disable operation.

The Rules page follows the firewall position order and displays both rule groups and individual rules with ID, group, source, destination, service, action, feature, status, and group-count details. WebAdmin group metadata is reconciled with collapsed rule records so the left tree uses the real Sophos group names and displays every member. Named XML records can be inspected and changed when the connected API supports those operations; group rows never expose rule-only mutations. On SFOS 17.5, Manager automatically uses the validated WebAdmin Controller inventory and detail requests when the XML API returns only an empty FirewallRule template; those fallback records are read-only unless their change operation has been separately validated.

## Threats and automatic Rules

The collector stores IPS/ATP events continuously even when Manager is closed. Threat tables group events by source IP and support exact From/To filtering, sortable columns, Excel-compatible export, and a Live mode that advances To every five seconds.

The All, Critical, Major, and Moderate tables provide **Previous day** and **Next day** before From to select complete adjacent days; Next day is disabled on today. Separate paging controls below each table show up to 100 source IPs per page. Sorting and export still apply to the complete filtered result. If the collector was unavailable, export IPS/IDP or ATP rows as CSV from Sophos Log viewer and use **Rules > Import threat CSV**. Import validates the source, preserves each event's severity, skips events already stored through Syslog or an earlier import, and requests catch-up evaluation across every enabled automatic Rule. No target Rule is selected during import; each Rule applies its own severity criteria and target group.

Threats > Trends also provides Previous day and Next day before From. They select complete adjacent days, leave Live mode, disable future navigation, and keep Next day disabled on today.

Severity tabs are created dynamically. All retains the Severity column; individual severity tabs show Destination IP after Source IP. Double-click an IP to open its combined Timeline of attacks, automatic membership changes, expirations, and enforcement failures.

Rules can match Critical, Major, and Moderate events by attack count and rolling minute/hour/day windows. Automatic Rules:

- run in configured order through the Windows service;
- preserve existing memberships;
- promote an IP to its highest matching severity;
- suppress lower-severity downgrades;
- allow a stronger same-group Rule to extend, but never shorten, expiration;
- retain host objects after expiry;
- record automatic additions in severity CSV archives.

In the Rules grid, green identifies an enabled automatic Rule that is genuinely managed by a running, configured, unpaused and recently reporting Windows service. Selecting Automation alone is not sufficient. After a successful Add, Edit, Delete, Enable or Disable, Manager reloads the persisted shared Rule list once so the table matches the state visible to the service. Three consecutive failures pause automation; the service then tests the Sophos connection with bounded backoff and automatically resumes and requests catch-up evaluation after recovery.

Select **Enabled** to save a Rule's state immediately, edit **Order** directly or drag rows to reorder them, and double-click a Rule row to edit it. Use **Import threat CSV** to import duplicate-safe IPS/IDP or ATP exports from Sophos Log Viewer. Imported events retain their severities and request catch-up across all enabled automatic Rules; each Rule uses its own criteria and target group.

Use **Manage > Config > Set up automatic Rules** to save protected service credentials, configure trusted IP/CIDR exclusions, set the change-rate limit, and optionally catch up stored threats still inside Rule windows. If the main Sophos host, port, username, or password changes later, Manager keeps an action-required warning visible until **Test and enable** succeeds with the current credentials.

**Expirations** reloads shared Rule state every 60 seconds. **Trends** supports live or fixed date ranges and lists every attacking IP for a selected day. **Logs** displays Windows-service Rule actions with live or fixed filtering.

## Required firewall hardening

Adding a source IP to a Hacker group does not by itself guarantee that Sophos Business Application rules will reject it.

For every enabled WAN-to-LAN Business Application rule that publishes an internal server or service, add all four groups to **Blocked client networks**:

- `Hacker-Manual`
- `Hacker-Moderate`
- `Hacker-Major`
- `Hacker-Critical`

Keep the top-level WAN-to-LAN drop rule and IPS protection as additional layers. Apply the per-rule setting to every published HTTP, HTTPS, mail, VPN, and other relevant service.

Enable Firewall log forwarding to the collector. Version 1.3.73 parses both conventional FirewallRule containers and alternate/legacy flattened records used across SFOS versions, and falls back to the validated WebAdmin inventory on SFOS 17.5 when XML returns only a template. Business Application detection uses stable feature fields instead of relying only on a version-specific type label. If no matching rule can be identified, the warning reports returned-rule and classification counts; per-rule rejection reasons, field names and safe element paths are written to Logging > Application logs. It also inspects allowed Firewall events after an IP has become an active managed membership. A newly allowed connection is recorded as **ENFORCEMENT FAILURE**, included in the IP Timeline and collector report, and can trigger a critical-alert email.

A short interval exists between the first event and completed group membership. Connections established before membership may continue until they close or expire.

## Manage

### Backup / Restore

Request supported Local, FTP, or Email backups and restore supported configuration files. A successful FTP backup can also be copied to the configured local folder and optionally emailed after verification.

### Config

Control the collector service, open Windows Services, configure automatic Rules, select archive folders, and choose application-log retention from 14 through 365 days. **Restart service** waits for Windows to confirm a complete stop before starting the collector again and verifies that it reaches Running.

Automatic blocked-IP archives are maintained as `Critical.csv`, `Major.csv`, and `Moderate.csv`. Missing folders or files are recreated. Rows include source/destination IP, block time, blocked-until value, severity, Rule, and target group when available.

### Email

Configure SMTP with None, STARTTLS, or implicit SSL/TLS encryption. Test delivery before saving. Notification choices include Critical attacks, daily summaries, Rule failures, service/backup failures, capacity warnings, gateway changes, enforcement failures through Critical alerts, and verified FTP backup attachments.

### Tools

Tools is the final Manage tab enabled after connection. It remains disabled until the initial Hosts, Network, and Threats loads have completed successfully, and it is disabled immediately on disconnect or reconnect.

Use **Scan unused hosts** to preview IP and MAC host objects for which Sophos reports Usage 0. Usage 0 means the object is not referenced by a Rule, group, or another configuration. On SFOS 17.5, where object-usage statistics are unavailable, compatibility mode reads User/Network and Business Application firewall Rules and excludes host names found in their source, destination, or blocked-client networks. It also excludes system and grouped IP hosts. Deletion repeats the live inventory and Rule scan and submits each remaining object separately; Sophos rejects any object still referenced by another configuration. Groups, group members, and Rules are never changed. The Tools tab shows every exclusion count, success or rejection, and overall progress.

Editing a MAC host name on SFOS 17.5 uses the same direct WebAdmin update operation as the firewall interface. The existing object identity and its Rule or configuration references are retained; Manager does not create a replacement object or delete the original as part of Rename.

## Logging

Logging reads all retained daily application logs over an exact From/To range. Live mode advances To automatically. Filter by Connection/API, Hosts/Groups, Network, Threats/Rules, Backup/Restore, Updates, Email, or Application. Logs record application runtime and Sophos connection duration.

Use **Privacy-protected diagnostic reporting** only in **Manage > Config** to preview the exact pending JSON and manually send it directly to `https://api.eslamifar.com`. Endpoint, client-ID, and secret configuration are deliberately not exposed in the UI. Version 1.4.04 retains per-installation HMAC enrollment only after manual approval or explicit automatic-upload consent; use **Repair access** if protected local credentials are unavailable. A separate explicit opt-in permits automatic uploads after application errors, once daily at a chosen local time, at startup, and at exit; enable each trigger independently and withdraw consent at any time. The scheduled/start/exit triggers only send already-pending Error/Fatal diagnostics and do not generate usage or lifecycle telemetry.

The payload is deliberately restricted to application/version, component/category, severity, exception type, a sanitized stack trace, timestamps, occurrence count, generic OS/.NET versions, and cryptographic identifiers. It does not include exception messages or raw logs. Client sanitization and server-side validation remove or reject usernames, passwords, secrets, tokens, IPv4/IPv6 addresses, MAC addresses, email addresses, URLs, hostnames, user paths, and raw client IDs.

This protects report content but cannot make a direct HTTPS connection invisible: IIS, a reverse proxy, and the network transport can inherently observe the source IP. The Receiver report database does not persist that source IP. Review the preview before a manual send and apply an appropriate IIS/proxy access-log retention policy.

Use Manage > Config to retain 14, 30, 60, 90, 120, 180, 270, or 365 days.

## Desktop Widget

The independent Widget shows Manager connection state, gateway health, the latest backup, and threat/collector status. The Threats card also checks the automatic Rule heartbeat and reports a stopped collector, unavailable or stale Rule status, missing credentials, paused automation, failures, or no enabled automatic Rules. During recovery it shows the next retry countdown. A changed failure condition produces one Windows notification instead of repeating every refresh. Its cards open Manager at the related workspace. Closing Manager does not close the Widget or stop the collector service.

## Updates

Manager checks the dedicated release repository:

- once at startup;
- every 10 minutes while open;
- manually from About.

Unchanged releases use a lightweight conditional ETag request. Failed background checks back off to 20, 40, and at most 60 minutes, then return to 10 minutes after success. The automatic prompt appears once per discovered version; the title retains the update notice.

Downloaded Setup files are SHA-256 verified. Downloads support progress, pause/resume, and cancellation. The update cache preserves the installed/current target and newest applicable previous version while cleaning older folders.

Use **About > Reinstall** to download and SHA-256 verify the latest installer again when the installed version is already current. The application asks for confirmation before closing and starting Setup. Home connection settings remain locked while connected; disconnect before changing values used by the active API session.

## Troubleshooting

- **No threats:** confirm the collector is Running, UDP 514 is reachable, and IPS/ATP forwarding uses a threshold that includes Moderate events.
- **No enforcement verification:** enable Firewall logs for the SSM Syslog destination.
- **IP remains able to access a published service:** add all Hacker groups to the Business Application rule's Blocked client networks, then review Configuration Audit and Timeline.
- **Automatic Rules do not run:** repeat automatic Rule setup, verify protected service credentials, confirm the service is running, and inspect Threats > Logs.
- **Windows keeps collector records pending deletion during upgrade or Reinstall:** version 1.4.04 selects the first available protected Recovery Collector. Confirm that Manager reports a Recovery Collector as Running; the Repair Watchdog returns to the primary service after Windows releases the stale records.
- **Reinstall reports an incomplete Recovery Collector record:** the next maintenance release can select a secondary protected Recovery Collector when Windows retains both the primary and first recovery names. Restart Windows before retrying an older Setup that does not contain this correction.
- **Update check fails:** verify Windows date/time, DNS, HTTPS access to GitHub, proxy/VPN, and TLS inspection.
- **Saved secrets unavailable:** sign in with the Windows account that saved them or enter and save them again.
- **FTP copy fails:** provide the FTP password during the current Manager session and verify the configured local folder.

For searchable offline documentation, download and open `SophosSecurityAssistant-Help-v1.4.06.chm` from the Release assets.

