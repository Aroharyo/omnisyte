# What's new in OmniSyte

User-facing release notes, newest first. Each version's installer and user guide are on the
[Releases page](https://github.com/Aroharyo/omnisyte/releases).

## [Unreleased]

## [3.6.2] - 2026-12-20 (first public release)

The first public download. Same features as 3.6.1 below, prepared for release:
- Packaged with a proper licence agreement; your projects, files and settings are unchanged.
- The user guide's import chapter now shows the built-in demo data.

**Download:** `OmniSyte-Analytics-Setup-3.6.2.exe` (per-user install, no admin rights), checked with `SHA256SUMS.txt`;
the user guide `OmniSyte_User_Guide_V3.5.pdf`; for IT, `OmniSyte-3.6.2-IT_Pack.zip`.

## [3.6.1] - 2026-12-04

Internal version (not published). What it brings since the previous internal versions:

### New
- **Level zoning** (Discover): see at which elevation each element is strongest, the target against shallow and deep pathfinders.
- **Live merge:** a merged table rebuilds itself when one of its source tables is refreshed.
- **Coordinates as numbers:** easting, northing, elevation, depth, From and To can be plotted like any other value, for example grade against elevation.
- **Secure mode:** choose Offline, Approved servers only or Standard; every web request is logged; IT can lock the mode with a policy file.
- **Memory window:** shows how much memory the app and each table use, with a button to free memory.
- A new start-up window and a start page that fills the window, as in the other Omni apps.

### Improved
- With a filter on, every chart, table and the exploration report use only the filtered data, and categories with no data left are not shown.
- The exploration report lists coordinates that look like typing mistakes instead of letting them squash the maps.
- Built on a newer, supported engine (Electron 45) with stricter protection against harmful files.
