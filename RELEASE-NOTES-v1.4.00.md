# Sophos Security Assistant 1.4.00

<p align="center">
  <img src="https://github.com/eslamifar/SophosSecurityAssistant-Releases/releases/latest/download/SecurityAssistantIcon.png" width="96" alt="Sophos Security Assistant icon">
</p>

> Sleep more peacefully with Sophos Security Assistant.

## Highlights

- Adds a protected standalone Threat Collector payload to the offline repair cache.
- Adds a temporary Recovery Collector that can restore UDP 514 collection when Windows leaves the primary service name pending deletion.
- Manager and Widget recognize the active Recovery Collector, and Setup retires it after normal repair succeeds.
- Captures bounded process, file-system, registry, and deletion evidence under `%ProgramData%\SophosSecurityAssistant\Repair` for service-failure diagnosis.
- Preserves the improved handling of stopped, starting, continuing, stopping, paused, and pause-pending service states.

`Network > Rules` remains **Experimental**. Verify detected rule types and values before applying changes.

Privacy-protected diagnostic reporting remains available only in `Manage > Config`; Endpoint, Client ID, and Secret are not exposed in the UI.

## Verification

- Release build: 0 errors, 0 warnings
- Automated tests: 158 passed, 0 failed
- NuGet vulnerability audit: no vulnerable direct or transitive packages reported
- Packaged Manager and Widget smoke tests: passed
- Upgrade from 1.3.99 and final installed-version checks: passed
- Threat Collector and Repair Watchdog: Running and Automatic
- Service recovery: restart after 10/30/60 seconds with non-crash recovery enabled
- Windows Firewall inbound UDP 514 rule, protected recovery payload, and installed Help: verified
- Installed ProductVersion: `1.4.00+3313484cf576e5d8f529f5cd1df2f90d2786f962`

## Code-signing notice

**Status: NotSigned.** No publicly trusted Code Signing certificate with a private key was available. Windows may show Unknown publisher or Microsoft Defender SmartScreen. This explicit unsigned build permits offline recovery only from the exact Setup cached by elevated installation after protected SHA-256 verification.

## SHA-256

```text
C39980057DC1DC1D2090EED3F4595DBB1F377CCA0C4269E310A5C556C1DEF7C4  SophosSecurityAssistant-Setup-1.4.00-win-x64.exe
C50B7AF0FC276A3E52268D9AEBE48F3C69625221399B38F0E3A2BF8842693911  SophosSecurityAssistant-Help-v1.4.00.chm
```

Source commit: `3313484cf576e5d8f529f5cd1df2f90d2786f962`
