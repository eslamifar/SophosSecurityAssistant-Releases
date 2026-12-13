# Sophos Security Assistant 1.4.03

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Adds automatic target-group rollover to manual and Windows-service Automatic Rules.
- When the configured target group is full, the application reuses the first available group in the family or creates the next `-000`, `-001`, ... group automatically.
- Prevents duplicate host membership across the group family and records the effective group for expiration processing.
- Keeps a persistent warning until each newly created group is linked to the applicable Sophos firewall rule.
- Adds optional local passcode protection for configured Manager startup, restore, and exit operations.
- Preserves the two protected Recovery Collector names, Repair Watchdog, and privacy-protected diagnostic delivery through `api.eslamifar.com`.
- Receiver enrollment remains strictly consent-gated; Endpoint, Client ID, and Secret are not shown in the UI.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes. Successful Add, Edit, Delete, Enable, and Disable operations refresh the displayed rule list.

Privacy-protected diagnostic reporting is available only in `Manage > Config`.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 175 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged and installed Manager/Widget startup smoke tests: passed
- Real upgrade from 1.4.02 and consecutive Reinstall: passed
- Uninstall and fresh installation: passed
- User diagnostic settings preserved during upgrade
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall inbound UDP 514 rule and installed Help: verified
- Installed ProductVersion: `1.4.03+02983ec9b4182a3746421b37825eea265b4b4013`

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show **Unknown publisher** or Microsoft Defender SmartScreen.

## SHA-256

```text
4A0E1AE93EFC9FD2F12D4047243C10FC583FFED06105FC1F070B9E98A0BB240E  SophosSecurityAssistant-Setup-1.4.03-win-x64.exe
EAF08F5C286BACDD83BC55FB45E86B02F8337124F5F069449FEBE373B20BDEFA  SophosSecurityAssistant-Help-v1.4.03.chm
```

Source commit: `02983ec9b4182a3746421b37825eea265b4b4013`
