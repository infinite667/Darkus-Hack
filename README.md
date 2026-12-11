# Darkus Hack v3 | ROB RUN

<div align="center">

![Language: Documentation](https://img.shields.io/badge/Language-Documentation-6B7280?style=flat-square) ![Target: Windows](https://img.shields.io/badge/Target-Windows-0078D6?style=flat-square) ![Project: Game Modification](https://img.shields.io/badge/Project-Game%20Modification-5B6CFF?style=flat-square)

*A Windows game-modification project for ROB RUN with interface, overlay, and radar features.*

**Developed by [Murat Mehmeti — infinite667](https://github.com/infinite667)**

</div>

---

## Table of Contents

- [Features](#features)
  - [Core architecture and identity-related controls](#core-architecture-and-identity-related-controls)
  - [Aim](#aim)
  - [TriggerBot](#triggerbot)
  - [Recoil](#recoil)
  - [Visibility system](#visibility-system)
  - [Player ESP and Chams](#player-esp-and-chams)
  - [Misc — player status and management](#misc-player-status-and-management)
  - [Radar](#radar)
  - [Loot and economy ESP](#loot-and-economy-esp)
  - [Colors and display](#colors-and-display)
  - [Roulette tracker](#roulette-tracker)
  - [Interface and configuration](#interface-and-configuration)
- [Application interface](#application-interface)
- [Version 3 overview](#version-3-overview)
- [Compatibility and security](#compatibility-and-security)
- [Credits and attribution](#credits-and-attribution)
- [Maintainer](#maintainer)

---

> A Windows game-modification project for ROB RUN with interface, overlay, and radar features.


**Darkus Hack v3** is a Windows-based third-party game utility for ROB RUN, featuring a redesigned black-and-purple interface, player and world overlays, targeting controls, radar, and a roulette statistics dashboard.

| Project information | Details |
| --- | --- |
| Version | v3 |
| Executable | `Darkus Hack v3.exe` |
| Platform | Windows |
| Target game | ROB RUN |
| Maintainer | Murat Mehmeti |
| GitHub | [infinite667](https://github.com/infinite667) |

> **Important:** The supplied v3 release description states that the launcher must be started before ROB RUN. If the game is already running, initialization is blocked and a close-game message is displayed.
>
> The following feature inventory is based on supplied release descriptions, not independent source or binary verification. Compatibility, security and feature behavior have not been independently established.

## Features

### Core architecture and identity-related controls

- Custom kernel-driver architecture described as read-only for game-memory access, with CR3-based address translation, pinned-page communication, dynamic API resolution and a translation cache.
- The release description reports no named kernel objects or direct `MmCopyVirtualMemory` import.
- WMI hardware-identity spoofing and a consistent identity seed across sessions.
- Trace-cleanup functionality covering Sentry, DevToDev, EOS, PlayerPrefs and associated logs.

These are reported design characteristics, not guarantees of anonymity, detection resistance, or system safety. Identity changes and trace cleanup can modify system or application state even if game-memory access is read-only.

### Aim

- Adjustable aiming assistance and smoothing, with a reported scale from 1 (instant) to 10 (gradual follow).
- Bone-group selection for head, neck, chest, pelvis, arms, legs, face, hands, feet and nearest-bone targeting.
- Bone-center targeting, velocity prediction, field-of-view ring and adjustable range limit.
- Downed-player, civilian and party-member filtering, with optional bone randomization.
- Visibility filtering, deadzone handling, closest-target selection and target-lock retention.
- Glass and vehicle visibility handling.
- Hold and Toggle activation modes with configurable key bindings.

### TriggerBot

- Player bounding-box detection and configurable bursts of 1–10 shots.
- Adjustable firing delay, burst interval, cooldown and timing variation.
- Optional head-only mode, range limit, visibility checks and player filters.
- Independent Hold or Toggle activation and key binding.

### Recoil

- Per-weapon recoil compensation with configurable strength, smoothing and start delay.
- Separate hip-fire and aim-down-sights (ADS) options.
- Firing-dependent activation and configurable Hold or Toggle key mode.

### Visibility system

- Physics-based line-of-sight evaluation using static BVH, dynamic spatial grids and terrain heightmaps.
- Capsule and box geometry support, with glass, vehicle and thin-surface handling.

### Player ESP and Chams

- Corner-box and full-box indicators with adjustable thickness.
- Player names, distance, health bars, skeletons, snaplines and viewing-direction indicators.
- Armor and crouching indicators.
- Off-screen directional and distance markers.
- Customizable player-model and vehicle highlighting colors.
- Vehicle markers and occupant-count indicators.

### Misc — player status and management

Nine reported real-time status groups:

| Status | Description |
| --- | --- |
| FIRING | Player firing a weapon |
| SPRINTING | Player sprinting |
| RELOADING | Weapon reload in progress |
| ADS | Aiming down sights |
| KNOCKED / SURRENDERED / CUFFED | Downed or restrained state |
| HAS CARGO | Carrying cargo |
| IMMUNE | Immunity state |
| BRIBED | Bribed status |
| REVIVING | Revival in progress |

- Repositionable player-list overlay supporting up to 24 players, with role, distance and party indicators.
- Squad, Clan, Police, Robber and Citizen filters, including party-member exclusion.

### Radar

- Player markers, camera-relative rotation and loot locations.
- Downed-player indicators, north marker and range rings.
- Draggable radar window.

### Loot and economy ESP

- Rarity filtering from Common through Exotic.
- Container FULL/EMPTY indicators, dropped items, vehicle loot, doors, cargo and weed markers.
- Cash pickups with displayed dollar values.
- Money tables showing clean and dirty cash amounts.
- Live grenade, safe-door and security-alarm indicators.

### Colors and display

- 33 configurable color slots for overlay elements, labels, markers and status indicators.
- Stretched-resolution support, including 4:3 and custom aspect ratios with presets.
- Adjustable text scale for high-resolution displays.
- Stream Proof option described as intended to exclude the overlay from screen capture. Compatibility with OBS, Discord or other capture software is not guaranteed.

### Roulette tracker

- Spin history, result statistics and streak tracking.
- Statistical analysis and betting-suggestion interface.

Roulette statistics cannot guarantee future results or profitable bets. Apparent patterns can arise by chance.

### Interface and configuration

- Darkus-branded black-and-purple theme.
- Animated transitions, collapsible sections and click effects.
- Resizable menu with responsive layout and customizable colors.
- INI-based Save and Load configuration controls.
- Hot-reload session management, described as supporting previous-driver cleanup and subsequent initialization without a system restart.

## Application interface

The application is described as having two primary components:

- **Startup console:** Initialization progress, system status and error messages.
- **Configuration interface:** Organized controls for targeting, visual overlays, radar, loot, colors, roulette and miscellaneous settings.

## Version 3 overview

The supplied v3 feature list describes expanded player and world visualization, additional targeting controls, status indicators, configurable colors, resolution options, a redesigned interface and session/configuration management. No independent comparison of the v2 and v3 binaries has been performed, so the above inventory should not be interpreted as a verified changelog.

## Compatibility and security

- This is an unofficial third-party project and is not affiliated with ROB RUN or its developers.
- Kernel-level software can affect system integrity, privacy and stability. Review the code and verify the provenance of any binary before execution.
- Do not disable operating-system security features or bypass driver-signature enforcement to run unverified software.
- Third-party game modifications may violate game or server rules and result in account restrictions. Testing should be limited to authorized environments.
- No claim of being undetectable, ban-proof, universally compatible or completely read-only is made.

## Credits and attribution

**Maintainer:** Murat Mehmeti  
**GitHub:** [github.com/infinite667](https://github.com/infinite667)

## Maintainer

Murat Mehmeti — [infinite667](https://github.com/infinite667).
