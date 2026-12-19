<p align="center"><img src="assets/icon.png" width="96" alt="OmniSyte icon"></p>
<h1 align="center">OmniSyte <sub><sup>Analytics</sup></sub></h1>
<p align="center"><b>Explore data. Reveal patterns. Discover insight.</b></p>
<p align="center">
  <a href="https://github.com/Aroharyo/omnisyte/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/version-3.6.1-0AA9C0?style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-33434F?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-0AA9C0?style=flat-square">
  <img alt="Omni Platform stage" src="https://img.shields.io/badge/Omni%20Platform-DISCOVER%20%C2%B7%20ANALYSE-33434F?style=flat-square">
</p>

The analytics app of the Omni Platform: from raw assay tables to a written report, with the method named. QAQC, statistics, geochemical diagrams, domains, vectors and explained machine learning.

## Download

The first public release is being prepared. Its installer and user guide will appear on the Releases page.

**→ [Latest release](https://github.com/Aroharyo/omnisyte/releases/latest)** · [All releases](https://github.com/Aroharyo/omnisyte/releases) · [What's new](CHANGELOG.md)

## What it does

- **99 tools:** 94 on 8 tabs (Home, QAQC, Statistics, Diagram, Structure, Discover, Maps & Drillhole, Window) plus 5 main tools that are always there.
- **248 diagrams,** each citing its source, backed by a library of 333 references.
- **12 deposit models** built in.
- **Reports in Word in one click:** an exploration report (about 100 figures and 50 tables on the demo project) and a full QAQC report.
- **Domains and vectors,** with results written back to the table as columns; level zoning by elevation.
- **Machine learning, explained:** PCA, clustering, decision trees and random forests, validated on whole drill holes.

## Requirements

- Windows 10 or 11, 64-bit
- About 450 MB of disk space
- 8 GB RAM recommended (large tables with many charts open use 1–2 GB)
- No admin rights needed (per-user install) and no internet connection

## Install and update

1. Download `OmniSyte-Analytics-Setup-<version>.exe` from the [latest release](https://github.com/Aroharyo/omnisyte/releases/latest).
2. Run it. It installs for your Windows user only, with no admin rights. If SmartScreen warns, choose **More info › Run anyway** (the installer is not code-signed yet).
3. Optional: check the download with `Get-FileHash .\<file>.exe` in PowerShell and compare it with the SHA-256 in the release notes.
4. To update, run the new setup over the old one. Your projects and settings stay.

## User guide

The user guide (PDF) is attached to each release, next to the installer.

## Your data

Offline by default: no account, no licence server, no telemetry and no automatic updates. OmniSyte needs no internet at all — the only links that leave it are reference links (DOIs), and they open in your web browser after asking. Every web request is written to a log you can read in the app, and an IT policy file can lock the network mode. Your projects stay on your computer.

## Part of the Omni Platform

Collect → Connect → Discover: data is captured once in the field, checked in one database, then mapped, modelled and analysed.

| | App | Stage | Role |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnifield.png" width="22" alt=""> | [OmniField](https://github.com/Aroharyo/omnifield) | Collect | field app (Android) |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnished.png" width="22" alt=""> | [OmniShed](https://github.com/Aroharyo/omnished) | Connect | geological database |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnigis.png" width="22" alt=""> | [OmniGIS](https://github.com/Aroharyo/omnigis) | Discover · Map | 2D maps |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omni3dx.png" width="22" alt=""> | [Omni3Dx](https://github.com/Aroharyo/omni3dx) | Discover · Model | 3D models |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnisyte.png" width="22" alt=""> | [OmniSyte](https://github.com/Aroharyo/omnisyte) | Discover · Analyse | analytics and reports | ← you are here

More on the platform: **[github.com/Aroharyo](https://github.com/Aroharyo)**

## Support

Found a problem or have an idea? [Open an issue](https://github.com/Aroharyo/omnisyte/issues/new) or write to **fajriasfaro@gmail.com**.
Please never attach real project data, coordinates or lab results to an issue.

<sub>© 2026 Aroharyo · fajriasfaro@gmail.com. All rights reserved. This repository holds releases and documentation; the source code is private.</sub>
