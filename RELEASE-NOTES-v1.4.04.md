# Sophos Security Assistant 1.4.04

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Improves automatic Rule group workflows with centered, owned progress windows that block conflicting Manager actions without freezing progress.
- Preserves automatic group-family rollover: full target groups use the first available family member or create the next `-000`, `-001`, ... group.
- Preserves duplicate prevention, effective-group expiration tracking, and persistent notices until new groups are linked to applicable Sophos firewall rules.
- Corrects threat-severity tab counts to match the aggregated source-IP rows displayed in the grids.
- Centers Automation Setup and passcode prompts over the Manager and normalizes pager-button alignment.
- Preserves Windows-service Recovery2 safeguards and consent-gated privacy-protected diagnostic delivery through `api.eslamifar.com`.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes. Successful Add, Edit, Delete, Enable, and Disable operations refresh the displayed rule list.

Privacy-protected diagnostic reporting is available only in `Manage > Config`. Endpoint, Client ID, and Secret are not shown in the UI.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 175 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged and installed Manager/Widget startup smoke tests: passed
- Real upgrade from 1.4.03 and consecutive Reinstall: passed
- Uninstall and fresh installation: passed
- User diagnostic settings preserved during upgrade and uninstall
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall inbound UDP 514 rule and installed Help: verified
- Installed ProductVersion: `1.4.04+d0df4c5af46e53b30bd5c4a7a1b215e185e7451d`

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show **Unknown publisher** or Microsoft Defender SmartScreen.

## SHA-256

```text
2607D0041B055DB8909D4127719A6C3F77600648A802515310667369A3FDF057  SophosSecurityAssistant-Setup-1.4.04-win-x64.exe
44B76797DB40BB1365142EA2A678AD9AFF8DF930B02323DFD3E8F3523970A324  SophosSecurityAssistant-Help-v1.4.04.chm
```

Source commit: `d0df4c5af46e53b30bd5c4a7a1b215e185e7451d`
