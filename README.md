# GlowOps Inventory Collector (Windows)

A free, one-shot PowerShell script that inventories a Windows PC's hardware and OS health and saves the results to a local file. No install, no service, no MDM required.

## Run it

Open PowerShell and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Collect-GlowOpsInventory.ps1 -OutDir $env:USERPROFILE\Desktop
```

Optional flags:

```powershell
.\Collect-GlowOpsInventory.ps1 -OutDir .\out -AlsoCsv
.\Collect-GlowOpsInventory.ps1 -OutDir .\out -BusinessId "acme" -SiteId "hq"
```

Some checks (for example BitLocker status and disk failure prediction) work best from an elevated (Administrator) PowerShell window. The script runs without elevation and records whether it was elevated.

## Output

- `glowops-inventory.json`: the full inventory payload
- `glowops-inventory.csv`: a one-row summary (only with `-AlsoCsv`)

The script writes both files to the folder you choose. Nothing is uploaded.

## What it collects

- **Device:** manufacturer, model, serial number, BIOS version, chassis type, hostname, Windows domain, primary MAC address, and a device key (a SHA-256 hash of manufacturer and serial, or of the machine GUID as a fallback)
- **System:** OS name, version, build, install date, last interactive user, and whether a reboot is pending
- **Resources:** CPU name, cores, and current load; total, free, and used RAM
- **Storage:** disk model, media type, bus type, size, and failure-prediction status; volume filesystem, size, and free space
- **Battery:** health percentage, where a battery is present
- **Security signals:** BitLocker status on the system drive and TPM presence
- **Notes:** plain-language flags such as battery health under 70%, a disk failure prediction, under 10% free space, a pending reboot, or BitLocker off

## What it does not collect

It does not read documents, email, browsing history, or file contents. It does not install anything or change system settings.

## Privacy note

The output includes identifiers such as the serial number, MAC address, hostname, and last logged-in user. Treat the output files as you would any device inventory and don't share them publicly.

## Requirements

- Windows with PowerShell 5.1 or later (the script header declares `#Requires -Version 5.1`)

## Version

Collector version is set in the script (`-CollectorVersion`, default `0.1.0`).
