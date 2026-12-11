# Sophos Security Assistant 1.4.01

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Improves Windows-service upgrades when Windows retains the primary Threat Collector service in `pending deletion`: Setup completes through the automatic Recovery Collector instead of abandoning the upgrade.
- Corrects Recovery Collector service registration and preserves Syslog collection until the Repair Watchdog can restore the primary service.
- Adds per-installation HMAC enrollment for privacy-protected diagnostic delivery through `api.eslamifar.com`.
- Restricts enrollment requests to manual user approval or explicit automatic-upload consent.
- Protects the generated client secret with Windows DPAPI and keeps Endpoint, Client ID, and Secret out of the UI.
- Adds **Repair access** and service-side credential recovery for consented pending reports.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes. Successful Add, Edit, Delete, Enable, and Disable operations refresh the displayed rule list.

Privacy-protected diagnostic reporting is available only in `Manage > Config`.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 165 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged and installed Manager/Widget smoke tests: passed
- In-place upgrade with preserved diagnostic settings: passed
- Pending-deletion Recovery Collector path: passed
- Uninstall cleanup and fresh installation: passed
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall inbound UDP 514 rule and installed Help: verified
- Installed ProductVersion: `1.4.01+76679bdb04c1ad74fc8954fb09b9792e40f55473`

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show **Unknown publisher** or Microsoft Defender SmartScreen. This explicit unsigned build permits offline recovery only from the exact Setup cached by elevated installation after protected SHA-256 verification.

## SHA-256

```text
B070BDFF82C5E225D78078FA6DE8BAA7320061BD9E662BA8C5A0B8668C46B3D9  SophosSecurityAssistant-Setup-1.4.01-win-x64.exe
E79CE707E2ED26B9FA4FD99B72AAB2E7B65051CADF0F0C8530AC556797D5EE96  SophosSecurityAssistant-Help-v1.4.01.chm
```

Source commit: `76679bdb04c1ad74fc8954fb09b9792e40f55473`
