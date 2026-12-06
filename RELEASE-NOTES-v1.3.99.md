# Sophos Security Assistant 1.3.99

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Improves Windows-service recovery for the Threat Collector.
- Handles `StartPending`, `ContinuePending`, `StopPending`, paused, and pause-pending service states explicitly.
- Prevents the Repair Watchdog from waiting for a starting service to become stopped, avoiding false timeouts and unnecessary repair attempts.
- Adds automated coverage for healthy, stale, stopped, transitional, and paused Windows service states.
- Makes CHM generation reliable when the source checkout is located below a hidden or dotted directory.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes.

Privacy-protected diagnostic reporting remains available only in `Manage > Config`; Endpoint, Client ID, and Secret are not exposed in the UI.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 158 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged and installed Manager/Widget smoke tests: passed
- Upgrade from 1.3.98, complete uninstall, fresh install, and final installed-version checks: passed
- User configuration files remained unchanged during upgrade
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall Syslog rule and installed Help: verified

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show Unknown publisher or Microsoft Defender SmartScreen. This explicit unsigned build permits offline recovery only from the exact Setup cached by elevated installation after protected SHA-256 verification. Signed builds additionally require valid Authenticode and the same signer for Setup and Watchdog.

## SHA-256

```text
402AA389C34B0FF11AFF632CE02A29C3A5CE8F16E7FE4ED75298A49288E8BD40  SophosSecurityAssistant-Setup-1.3.99-win-x64.exe
F9CD741821EF4CC854B59E32A138538352CF5DA9674F95DEFC9900E51264244B  SophosSecurityAssistant-Help-v1.3.99.chm
```

Source commit: `ad8199e045b03032377fb282e0b6f10e7df85fcf`
