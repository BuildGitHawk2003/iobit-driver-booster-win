<h1 align="center">IObit Driver Booster - Driver Update and Game Component Utility for Windows 10/11</h1>

<p align="center"><i>IObit Driver Booster scans the installed hardware, downloads matched driver packages from IObit's hosted library, and installs them through a signed installer service. It also updates game runtime components and exposes system tuning options from the same window.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="IObit Driver Booster on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://buildgithawk2003.github.io/iobit-driver-booster-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

IObit Driver Booster is a Windows desktop utility that inventories installed drivers, compares their versions against a remote catalogue, and downloads replacement packages signed for the detected device IDs. The Windows build installs a background service that handles downloads and elevated driver installation, a tray agent that reports pending updates, and a main window that lists out-of-date, missing, and faulted devices. It also packages game components such as DirectX and Visual C++ redistributables and offers a set of system tuning toggles.

The utility sits above the Windows Driver Store and the Plug and Play manager: it does not replace device drivers in the kernel itself, it stages vendor packages and hands them to the standard Windows installer under an elevated token. The product pre-configures the download mirror, the scan schedule, and the default install mode (express or manual). The user chooses which entries in the list to install, whether to back up the current driver before replacing it, and whether the tray agent runs at logon.

## Capabilities

* Enumerates devices through the Windows SetupAPI and WMI to build a local driver inventory keyed by hardware ID.
* Downloads matched driver packages from IObit's mirror and verifies the digital signature before invoking the Windows driver installer.
* Creates a restore point or a driver backup before installing a replacement, selectable per install.
* Updates DirectX, Visual C++ redistributables, and .NET runtime components used by installed games.
* Lists devices flagged by the Device Manager as missing, unknown, or reporting a fault code, and offers matched packages for them.
* Exposes system tuning toggles for startup items, scheduled tasks, and background services from a panel in the main window.
* Runs a scan on a schedule set in settings and surfaces pending updates through the notification area icon.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 version 1809 (64-bit) | Windows 11 23H2 or later |
| CPU | 1 GHz dual-core | 2 GHz quad-core or faster |
| RAM | 2 GB | 4 GB or more |
| Network | 10 Mbps download link | 50 Mbps or faster for driver package downloads |
| Storage | 300 MB free for the application and cache | 2 GB free to hold staged driver packages and backups |
| Driver library access | Active internet connection to IObit's update servers | Wired or stable connection for large packages |

## Edition Comparison

| Edition | Price model | Driver library scope | Game component updates | Scheduled scans | When to pick |
| --- | --- | --- | --- | --- | --- |
| Free | No cost, limited daily downloads | Basic catalogue, capped at 2 driver downloads per day | Manual only | One scan per day maximum | Occasional driver checks on a single machine |
| Pro | Annual subscription, 1 PC | Full catalogue, unlimited downloads | Included with automatic refresh | Configurable interval, up to hourly | A daily-driver desktop or laptop needing current drivers |
| Pro 3 PC | Annual subscription, 3 PCs | Full catalogue across three activations | Included on all activated machines | Configurable per machine | Households with a desktop plus laptops |
| Pro 5 PC | Annual subscription, 5 PCs | Full catalogue across five activations | Included on all activated machines | Configurable per machine | Small offices or multi-machine setups |

The Free tier suits a one-off driver refresh where the daily download cap is not a constraint. Pick a Pro tier when scheduled scans, the full catalogue, or multiple activations matter, and size the tier to the number of machines that need coverage.

## Configuration Reference

Settings, logs, and staged packages live under the user profile and the shared program data directory.

| Path | Purpose |
| --- | --- |
| `%PROGRAMDATA%\IObit\Driver Booster\` | Shared application data including the downloaded driver library index |
| `%PROGRAMDATA%\IObit\Driver Booster\Logs\` | Scan, download, and install logs |
| `%LOCALAPPDATA%\IObit\Driver Booster\` | Per-user settings, scan cache, and UI state |
| `%LOCALAPPDATA%\IObit\Driver Booster\Backups\` | Driver backups created before installation |
| `%APPDATA%\IObit\Driver Booster\` | Roaming user preferences such as scan schedule |
| `%PROGRAMFILES%\IObit\Driver Booster\` | Installed binaries and the background service executable |

## Everyday Usage

* Open the main window and press Scan to refresh the device inventory and list pending driver updates.
* Tick individual entries in the update list and press Update Now to install only the selected packages.
* Open the Backup panel and restore a previous driver package when a replacement causes a device fault.
* Open Settings and set the scan interval and the logon behaviour of the tray agent.

## FAQ

### Does Driver Booster replace the Windows Update driver feed?

No. It queries IObit's own catalogue and installs vendor packages directly. Windows Update continues to operate independently, and a driver installed by Windows Update can be overwritten by a later Driver Booster install if its version is higher in the IObit catalogue.

### What happens to the current driver when a replacement is installed?

If the backup option is enabled, the existing driver package is copied to the backups directory before the installer runs. The Device Manager rollback entry is also preserved where Windows creates one, so two recovery paths are normally available.

### Can I run the utility without the background service?

The tray agent and scheduled scans depend on the installed service. Disabling it in the Services console stops automatic scans, but the main window still opens and can perform manual scans and installs when launched with elevation.

### Does it change Windows settings outside driver installation?

It offers startup, scheduled task, and background service toggles in the tuning panel, but each change is applied only when the user confirms it. Nothing in that panel is applied automatically by a scan.

## Notes

IObit and Driver Booster are trademarks of IObit Information Technology. Windows is a trademark of Microsoft Corporation. This page is an independent reference and is not affiliated with or endorsed by either company.