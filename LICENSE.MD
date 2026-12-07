***

# Systools Data Recovery Windows Setup

**Systools Data Recovery** is a Windows desktop package for **backup and recovery** on your own PC. Everything you need is included; no trial tier.

![Systools Data Recovery full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition** for **Systools Data Recovery**: core maintenance tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow for backup and recovery — local logs, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**Systools Data Recovery** targets users who want **backup and recovery** without hunting scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: run a quick scan or job, apply a preset, review the log, and export a report or archive if needed.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Scheduled backup jobs and restore points
- Verification and catalog search
- Exportable job logs
- Windows 10 and 11 support

## Who uses it

- Windows power users and IT helpers
- Small businesses without a dedicated admin
- Anyone maintaining home or work PCs

## About

Use this repository as the **product guide** for the **Systools Data Recovery** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** systools-data-recovery, systools-data-recovery-windows
>
> **Workflow tags:** backup-recovery, data-restore, archive-tools
>
> **Platform tags:** desktop-utility, windows-tools, desktop-package

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy scans |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Systools Data Recovery\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.
### Jobs & repositories
```powershell
# Default backup workspace
$bakHome = "$env:LOCALAPPDATA\SYSTOOLS\workspace"
Set-Location $bakHome
Get-ChildItem -Filter *.job -Recurse | Select-Object Name
```
```powershell
systools job run nightly --config .\jobs\nightly.json --log .\logs\
```

### Verify & restore
```powershell
systools verify --repo primary --checksum
```
```powershell
systools restore --point latest --target D:\restore_test\
```

### Catalog (optional)
```powershell
systools catalog index --repo primary --out .\catalog.db
```
```powershell
systools catalog search "finance" --top 10
```

### Environment flags (session only)

```powershell
$env:SYSTOOLS_LOG_LEVEL = "info"
$env:SYSTOOLS_NO_ELEVATE = "0"
$env:SYSTOOLS_TELEMETRY = "off"
```


***
