# Sophos Security Assistant 1.3.98

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Improves Windows-service recovery and reports a Threat Collector pending-deletion state as requiring a Windows restart instead of repeatedly attempting repair.
- Prevents normal Threat Collector cancellation from being recorded as a false service failure.
- Makes System Health snapshot persistence resilient to short-lived file locks without interrupting Syslog processing.
- Preserves privacy-report API field names in the obfuscated release build.
- Reduces duplicate Watchdog incident email to once per 24 hours for the same unresolved condition.
- Adds explicit protected SHA-256 verification for deliberately unsigned builds; signed builds retain SHA-256, Authenticode, and matching-signer enforcement.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes.

Privacy-protected diagnostic reporting remains available only in `Manage > Config`; Endpoint, Client ID, and Secret are not exposed in the UI.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 150 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged and installed Manager/Widget smoke tests: passed
- Upgrade from 1.3.97, complete uninstall, fresh install, and final installed-version checks: passed
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall Syslog rule and installed Help: verified

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show Unknown publisher or Microsoft Defender SmartScreen. This explicit unsigned build permits offline recovery only from the exact Setup cached by elevated installation after protected SHA-256 verification. Signed builds additionally require valid Authenticode and the same signer for Setup and Watchdog.

## SHA-256

```text
3410A673B0A126BA8188D1CD055D6522962E723E4707069F07B8F9E002A5EE48  SophosSecurityAssistant-Setup-1.3.98-win-x64.exe
8ABF96D4B3CA51548AC3892253E812F5C326C7994A4B4E082147A0913A29A8CD  SophosSecurityAssistant-Help-v1.3.98.chm
```

Source commit: `83c8adc218820a27f9218b44cb218ee0fbcd810e`
