# FrameShift Command 2.0

**Your local-first cockpit companion for Elite Dangerous: Odyssey.**

FrameShift Command turns your read-only game journals into a live command dashboard, with exploration, mining, combat, engineering, navigation, fleet and Powerplay tools. It runs locally on Windows and Linux, with optional community intelligence and Elite Intel voice integration.

[![Release](https://img.shields.io/github/v/release/Domo1702/frameshift-command?label=Release)](https://github.com/Domo1702/frameshift-command/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Domo1702/frameshift-command-releases/total?label=Downloads)](https://github.com/Domo1702/frameshift-command/releases)

> **Migration notice:** This is the compatibility archive for existing 2.0.0 Windows installations. The signed 2.0.1 updater bridge remains here so those installations can update. Current downloads and all future stable releases are published in [Domo1702/frameshift-command](https://github.com/Domo1702/frameshift-command).

## Download v2.0.1

All packages below are for x64 / x86_64 PCs.

| Platform | Package | Download |
| --- | --- | --- |
| Windows 10/11 | NSIS setup | [Windows x64 EXE](https://github.com/Domo1702/frameshift-command-releases/releases/download/v2.0.1/FrameShift.Command_2.0.1_x64-setup.exe) |
| Debian, Ubuntu and compatible distributions | DEB | [Linux DEB](https://github.com/Domo1702/frameshift-command/releases/download/v2.0.1/FrameShift%20Command_2.0.1_amd64.deb) |
| Fedora and compatible RPM distributions | RPM | [Linux RPM](https://github.com/Domo1702/frameshift-command/releases/download/v2.0.1/FrameShift.Command-2.0.1-1.x86_64.rpm) |
| Other compatible Linux distributions | AppImage | [Linux AppImage](https://github.com/Domo1702/frameshift-command/releases/download/v2.0.1/FrameShift%20Command_2.0.1_amd64.AppImage) |

[Release notes and all assets](https://github.com/Domo1702/frameshift-command/releases/tag/v2.0.1) · [Previous releases](https://github.com/Domo1702/frameshift-command/releases)

## What's new in 2.0

- **Multilingual cockpit:** switch interface language at runtime, with localized game terminology, search, notifications and overlay captions.
- **Supertonic 3 voices:** local multilingual speech with separate interface and speech language choices. Install the verified voice runtime and model through Voice library; subsequent use can be offline.
- **Tactical HUD:** dedicated native cockpit overlays and supported optional VR integration, with navigation, combat, mining and exobiology information. Availability and display behavior depend on the platform and runtime.
- **Expanded Elite Intel integration:** open FrameShift pages, ask about routes, builds, engineering, engineers, Powerplay targets and HGE, and access Tactical HUD controls using a compatible Elite Intel version.
- **Journal and workspace improvements:** improvements to journal processing, localized search and existing operational workspaces.

## Your command centre

| Workspace | What it provides |
| --- | --- |
| Dashboard | Commander, ship, current system and station data, contextual information and discovery alerts |
| Navigation | Spansh route imports, saved routes, progress tracking and next-system copying |
| Exploration & Exobiology | Scan findings, sample tracking, surface tools, EDSM coverage and conditional earnings estimates |
| Mining & Commodities | Live prospector and refinement data, resource and market search, cargo-aware trade tools |
| Combat | Recorded target, ship and shield status, bounties, sessions and history |
| Materials & Engineering | Inventory, shortages, trade planning, engineer unlock and progression guidance |
| Ships & Builds | Fleet and loadouts, engineering drafts, stored modules, saved builds and comparison |
| System Search & HGE | System, station and outfitting search, faction-condition candidates and evidence labels |
| Fleet Carrier | Recorded carrier status, services, tritium, capacity, jump history and countdown overlay |
| Powerplay | Pledge, rank, merits, activity, targets and optional community intelligence |
| Missions | Mission tracking, status and destination planning |

## Languages

| Language | Interface and speech |
| --- | --- |
| English | English |
| Deutsch | German |
| Français | French |
| Español | Spanish |
| Русский | Russian |
| Português (Brasil) | Brazilian Portuguese |

Choose your language in **Settings → Language & Voice**. Translations are available in all builds; native-speaker review remains pending for the five translated languages. Please report wording issues.

## Elite Intel integration

FrameShift can optionally connect to a compatible Elite Intel 2.0 build over a local connection.

1. Start Elite Intel.
2. In FrameShift, open **Settings → Integrations → Elite Intel**.
3. Enable the connection and confirm the status is **Connected**.
4. Use the supported voice tools for FrameShift pages, routes, engineering, builds, HGE, Powerplay and Tactical HUD.

When the connection is ready, Elite Intel voices FrameShift announcements by default, avoiding overlapping speech. Otherwise, FrameShift can use its own Supertonic voice. The integration starts disabled and can be disconnected at any time.

## Installation and updates

**Windows:** Close FrameShift, back up your existing production profile, and run the NSIS installer. Microsoft Edge WebView2 is required; the installer can download it if necessary. Existing updater-enabled Windows installations can check **Settings → Data & Updates → Application Updates**. Windows updater artifacts are signed with the original application key; Windows Authenticode signing is not configured.

**Linux:** Install the matching DEB or RPM using your distribution's package manager, or make the AppImage executable and launch it. WebKitGTK 4.1, GTK 3 and applicable graphics libraries are required. Linux updates are manual. Compatibility depends on your distribution, dependencies, display server and compositor.

**First launch:** Select your Commander and connect your Elite Dangerous journal through **Settings → Journal Connection**. Windows normally uses `%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous`. Linux can discover Steam/Proton journals; if necessary, select the journal folder manually in the Proton prefix. Node.js, Python and a separate server are not required.

## Privacy and platform notes

- The game journal is read-only. Local tracking uses a local database; external providers and AI lookups are opt-in.
- Predictions are not guaranteed outcomes. Community discovery coverage, source age, inferred species and conditional earnings are distinguished from recorded game evidence.
- Production and Preview use separate application identities and data. Do not copy a Preview database into production. Back up your production profile before upgrading or downgrading.
- The production packages passed automated checks, extraction and bundled HUD/resource verification. Physical gameplay, VR runtime compatibility, Linux audio/display behavior and end-to-end production upgrade acceptance should not be inferred from package build success.

## Support and release integrity

Report reproducible issues with the app version, platform and relevant non-sensitive diagnostic information. Avoid posting private journals, API keys or personal data.

[GitHub releases](https://github.com/Domo1702/frameshift-command/releases) · [Issues](https://github.com/Domo1702/frameshift-command/issues)

Release assets include installers, the Windows detached updater signature, update metadata and SHA-256 checksum lists. This archived repository remains public only to serve the signed 2.0.1 compatibility updater to existing 2.0.0 Windows installations. New stable releases are published in Domo1702/frameshift-command.

FrameShift Command is an independent community companion. Elite Dangerous and associated game assets belong to Frontier Developments. Bundled illustrative artwork does not establish a ship's live paint job or fitted weapons.
