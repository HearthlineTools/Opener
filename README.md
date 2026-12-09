<p align="center"><img src="assets.zip/opener-banner-1920x640.png" alt="Opener — Hearthline Tools" width="100%"></p>

# Opener

![Version](https://img.shields.io/badge/version-0.9.0--beta-CBA45A) ![Client](https://img.shields.io/badge/WoW-Forever%201.60.1-434851) ![Class](https://img.shields.io/badge/class-Rogue-CBA45A)

**Master your opener. Control the fight.**

Learn your Rogue opener without memorizing a long spell list. Opener is a lightweight PvP training assistant for World of Warcraft: Forever that adapts curated Hemorrhage sequences to your learned abilities and equipment.

Enter stealth, follow the icons, and perform every ability yourself. Tracker advances after observing supported successful casts; no automatic casting or input automation.

## Features

- **Adaptive openers:** Three curated Hemorrhage profiles (Safe, Standard and Fast), with learned-spell checks, weapon-aware selection and optional ability omission.
- **Tracker, Guide and Practice:** Follow observed casts, review the static planned sequence, or rehearse manually without an enemy.
- **Clean, customizable HUD:** Transparent icons or a Warcraft-style frame; standard, minimal or vertical layout; optional gold highlight, progress, spell names and key labels.
- **Built for Rogue preparation:** Recognizes supported poison applications and documented passive procs; genuine unexpected or unreadable casts pause the tracker.
- **Easy setup:** Minimap shortcut, movable HUD and settings, independent scale and opacity controls, saved preferences, and no external dependencies.

## Getting started

1. Install Opener for WoW Forever.
2. Log into your Rogue and type `/opener` or `/of`.
3. Choose Auto or a specific profile. Tracker is the default when required events register.
4. Preview or practice the sequence, then enter stealth and perform the opener manually.

## Compatibility and beta status

Version 0.9.0 is the first public beta. Tested on WoW Forever 1.60.1 (build 71309, interface 16001) with an English-language Rogue. Initial support focuses on Hemorrhage-based builds; other classes, clients and languages are not yet supported. Tracking observes cast order, not combat effects or readiness. It may pause on unexpected or restricted events. Macro/custom-bar labels may need manual overrides.

## Feedback

Please share your client build, level, profile, steps to reproduce and `/of debug` report (remove private information). Screenshots help with visual issues. Use the project's issue tracker once linked.

Created by **Hearthline Tools**, also the developer of [BindForge](https://www.curseforge.com/wow/addons/bindforge).

Profile reference: [Mobalytics WoW Forever Rogue PvP Guide](https://mobalytics.gg/wow-forever/classes/rogue-pvp-guide). Not affiliated with or endorsed by Blizzard Entertainment. Free to download and use; all gameplay inputs remain manual.

## Download and installation

Download `Opener-v0.9.0.zip` from the repository's Releases tab once the beta is published. Extract the `Opener` folder into your Forever client's `Interface/AddOns` directory; keep the directory name `Opener`. Restart the game and type `/of`.

## Source layout

- `Opener/` — exact tested addon files, including both TOCs.
- `assets/` — project branding (not part of the addon ZIP).
- `docs/` — QA and compatibility notes.
- `tools/package.py` — create a clean installable archive from the source folder.

See [QA](docs/QA.md), [compatibility](docs/COMPATIBILITY.md), [contributing](CONTRIBUTING.md) and [changelog](CHANGELOG.txt).

## License

License selection is pending the project owner's approval. The code is readable and the addon is distributed free of charge. Do not infer permission to redistribute or modify from the absence of a license. Before making the repository public, the owner should approve and add the intended license, and select the same license on CurseForge.
