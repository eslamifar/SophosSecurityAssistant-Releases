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
252044F4406AF721A1E449DF59627A6C9BB098FDEB7BECB4060A1D4AF1980C7F  SophosSecurityAssistant-Setup-1.3.99-win-x64.exe
E1EEB07FA335D74AF3A259B27F3221652FF238355F51850D3B84B7E40694AF8F  SophosSecurityAssistant-Help-v1.3.99.chm
```

Source commit: `bbad0b2ff9ff004d0f35e7d358a418d5ba26c395`
