# Lab Write-up: Identifying the Windows Version of a Target Workstation

**Platform:** Hack The Box Academy
**Module:** Windows Fundamentals (interactive section)
**Environment:** Pwnbox (Parrot OS) -> Windows target workstation
**Date:** `<date>`

## Objective

Determine which Windows version is installed on the target workstation.

## Tools Used

- Pwnbox (Parrot OS) with PowerShell 7.6
- `xfreerdp` (RDP client)
- Windows PowerShell 5.1 on the target

## Methodology

### 1. First attempt (and why it failed)

I ran `Get-WmiObject` and `Get-CimInstance` directly in the Pwnbox terminal. Both returned "not recognized".

**Cause:** the Pwnbox is a Linux machine. WMI and CIM are Windows technologies, and `Get-WmiObject` was also removed in PowerShell 7. The prompt (`/home/<user>`) showed I was not on the Windows host.

**Lesson:** always confirm which machine a shell is running on before troubleshooting a command. The prompt path is a quick tell: `/home/...` is Linux, `C:\...` is Windows.

### 2. Connecting to the target

Connected from Pwnbox over RDP:

```bash
xfreerdp /v:<TARGET_IP> /u:<username> /p:'<password>' /dynamic-resolution /cert:ignore
```

### 3. Querying the OS version

In Windows PowerShell on the target:

```powershell
Get-WmiObject -Class win32_OperatingSystem | select Version,BuildNumber
```

Alternative on newer setups:

```powershell
Get-CimInstance Win32_OperatingSystem | select Version,BuildNumber
```

### 4. Mapping version to release name

| Version | Release |
|---|---|
| 10.0.xxxxx (build < 22000) | Windows 10 |
| 10.0.xxxxx (build >= 22000) | Windows 11 |
| 6.3 | Windows 8.1 |
| 6.2 | Windows 8 |
| 6.1 | Windows 7 |

## Result

Version and build observed: `<fill in>`

## Key Takeaways

- `Get-WmiObject` (Windows PowerShell 5.1) vs `Get-CimInstance` (works in 5.1 and 7+, Windows only).
- PowerShell on Linux does not include Windows management cmdlets.
- Enumerating the OS version is an early step in host enumeration because it guides which vulnerabilities and techniques apply.

## References

- Microsoft docs: `Get-CimInstance`
- Hack The Box Academy module: Windows Fundamentals (interactive section)

---
*Credentials, target IPs, and answers are intentionally omitted.*
