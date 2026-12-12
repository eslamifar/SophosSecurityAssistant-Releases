# Sophos Security Assistant 1.4.02

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Resolves repeated Upgrade/Reinstall failures when Windows keeps both the primary Threat Collector and the first recovery service in a pending-deletion state.
- Adds a second managed recovery-service path so Setup can complete without requiring an immediate Windows restart.
- Extends Manager, Widget, Repair Watchdog, and Uninstall handling to the complete recovery-service set.
- Preserves consent-gated, privacy-protected diagnostic delivery through `api.eslamifar.com`; Endpoint, Client ID, Secret, credentials, and sensitive network data remain excluded from the UI and sanitized reports.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes. Successful Add, Edit, Delete, Enable, and Disable operations refresh the displayed rule list.

Privacy-protected diagnostic reporting is available only in `Manage > Config`.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 165 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged Manager/Widget startup smoke tests: passed
- Installed Manager/Widget startup smoke tests: passed
- Real upgrade and two consecutive Reinstall operations without Windows restart: passed
- Uninstall and fresh installation with user settings preserved: passed
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall inbound UDP 514 rule and installed Help: verified
- Installed ProductVersion: `1.4.02+ce1a4812bcaea95d615e675db362fa714cbb4219`

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show **Unknown publisher** or Microsoft Defender SmartScreen.

## SHA-256

```text
8B87C95D05F8B3DB09D1AC3B41091A00FD32E8EDC14608021457A6A568BDA792  SophosSecurityAssistant-Setup-1.4.02-win-x64.exe
95D614943E41457A2510BF602C6A8451F8E82FA15BA0EB055F0EFB3CBF57466D  SophosSecurityAssistant-Help-v1.4.02.chm
```

Source commit: `ce1a4812bcaea95d615e675db362fa714cbb4219`
