Windows Update & Windows Security Repair

A Windows maintenance and diagnostic command collection for Windows 10 and Windows 11.

Overview

This guide covers:

- Windows Update service management.
- Background Intelligent Transfer Service (BITS).
- Windows component-store analysis and cleanup.
- Reserved Storage management.
- Hibernation management.
- Windows Security application re-registration.
- Microsoft Defender service diagnostics.
- Windows image repair using DISM.
- Protected system-file repair using SFC.
- Windows Defender event-log diagnostics.
- Final system verification.

Requirements

- Windows 10 or Windows 11.
- Administrator privileges.
- Windows PowerShell or Windows Terminal.
- Internet connection when online repair sources are required.
- Sufficient disk space for Windows servicing operations.

Execution Order

Follow the commands in this order:

Phase | Operation
1 | Stop and restart Windows Update services
2 | Analyze and clean the component store
3 | Check and configure Reserved Storage
4 | Configure hibernation
5 | Re-register Windows Security
6 | Check Windows Security services
7 | Check Microsoft Defender protection
8 | Repair Windows component store
9 | Scan and repair system files
10 | Verify Windows Security services
11 | Inspect Defender event logs
12 | Perform final verification

Main Commands

Windows Update

powershell

net stop wuauserv
net stop bits
net start wuauserv
net start bits


Component Store

powershell

DISM /Online /Cleanup-Image /AnalyzeComponentStore
DISM /Online /Cleanup-Image /StartComponentCleanup


Reserved Storage

powershell

DISM /Online /Get-ReservedStorageState
DISM /Online /Set-ReservedStorageState /State:Disabled


Hibernation

powershell

powercfg -h off


To enable hibernation again:

powershell

powercfg -h on


Windows Security

powershell

Get-AppxPackage -AllUsers Microsoft.SecHealthUI | ForEach-Object {
    Add-AppxPackage -Register "$($_.InstallLocation)\AppXManifest.xml" -DisableDevelopmentMode
}


Security Service Diagnostics

powershell

Get-Service WinDefend,wscsvc,SecurityHealthService -ErrorAction SilentlyContinue |
Select-Object Name,Status,StartType


Microsoft Defender Status

powershell

Get-MpComputerStatus |
Select-Object AMServiceEnabled,AntivirusEnabled,RealTimeProtectionEnabled,BehaviorMonitorEnabled


Windows Image Repair

powershell

DISM /Online /Cleanup-Image /RestoreHealth /LimitAccess


System File Repair

powershell

sfc /scannow


Service Verification

powershell

sc.exe query WinDefend
sc.exe query wscsvc
sc.exe query SecurityHealthService


Defender Event Logs

powershell

Get-WinEvent -ListLog "Microsoft-Windows-Windows Defender/Operational"


Read recent events:

powershell

Get-WinEvent -LogName "Microsoft-Windows-Windows Defender/Operational" -MaxEvents 20 |
Select-Object TimeCreated,Id,LevelDisplayName,Message


Important Notes

- Run administrative commands from an elevated terminal.
- Check command output for errors.
- Do not repeatedly toggle Reserved Storage.
- DISM /LimitAccess requires a suitable local repair source.
- SFC repairs protected Windows system files.
- DISM repairs the Windows component store.
- Re-registering Windows Security does not reinstall the Defender antivirus engine.
- Avoid manually changing protected security service configurations.
- Restart Windows when required by servicing operations.

Verification

After completing maintenance, verify:

1. Windows Update and BITS service status.
2. Windows Security service status.
3. Microsoft Defender protection status.
4. Reserved Storage configuration.
5. DISM and SFC results.
6. Defender Operational event logs.

Disclaimer

These commands are intended for Windows maintenance and troubleshooting. Results depend on the Windows version, system configuration, installed security software, and availability of repair sources.

Always review command output before assuming that a repair was successful.

License

Provided for personal Windows maintenance and diagnostic reference.
