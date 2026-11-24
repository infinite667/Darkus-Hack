# Darkus Hack v2

**Kernel-driver-based game utility for Rob Run, featuring an in-game overlay, player and loot visualization, aiming controls, radar, and a roulette statistics dashboard.**

**Developer / maintainer:** Murat Mehmeti  
**GitHub:** [github.com/infinite667](https://github.com/infinite667)  
**Platform:** Windows  
**Target game:** Rob Run  
**Version:** v2

## Overview

Darkus Hack v2 is a Windows application with a startup console and a black-and-purple in-game configuration interface. Its console reports game detection, system checks, payload extraction, and kernel-driver mapping status. The menu groups its controls into nine tabs: **Players, Labels, Loot, Aim, Radar, Colors, Roulette, Recoil, and Settings**.

Feature availability and behavior can depend on the game version, Windows configuration, and current application build. The descriptions below reflect the controls present in the application's interface; they are not independent performance guarantees.

## Features

### Players — player and vehicle overlays

Control on-screen player indicators and configure how characters are represented:

- Enable or disable player ESP, show your own character, and include clan members or police coworkers.
- Display player **boxes**, **skeletons**, **head markers**, and **chams** (highlighted character silhouettes).
- Configure **vehicle chams**, vehicle markers, and available vehicle-occupant indicators.
- Adjust ESP range, skeleton range, and line width.
- Player role markers use role-dependent colors (civilian, citizen, police, and robber).

### Labels — player information

Choose which details appear next to player indicators:

- Held weapon, distance, armor status, and crouching status.
- Health display where supported; the interface notes health is available for the user's own character only.
- Player names are listed as unavailable for remote players in this build.
- Displayed distance is measured from the camera position.

### Loot — item and world-object visibility

Select which categories of world loot and objects are displayed:

- Loose items, loot nodes, containers, doors, dropped loot, and vehicle loot.
- Filter item visibility by rarity: no rarity, common, uncommon, rare, epic, legendary, and exotic.
- Rarity filters apply across applicable loot categories.

### Aim — targeting configuration

Configure the application's aim-assist controls:

- Hold-key activation, field-of-view (FOV) indicator, and visible-target filtering.
- Closest-target priority, inclusion options for clan members and police coworkers, and exclusion of downed players.
- Optional target-joint randomization between head, neck, and chest.
- Adjustable FOV radius, smoothing, and maximum aim range.

### Radar — nearby activity overview

An overhead, player-centered radar view with configurable range:

- Toggle the radar and include supported world markers such as loot, doors, containers, and vehicles.
- Player markers follow relevant visibility selections on the Players tab.
- A center arrow represents your position; hollow markers represent downed players.

### Colors — visual customization

Customize shared overlay-marker, label, and reticle colors. Player role colors remain associated with their roles where applicable.

### Roulette — statistics and tracking

A separate **Roulette Tracker** with a round display and statistical dashboards:

- Spin history, streak tracking, and number-frequency heatmap.
- Hit-rate comparison, even-money bets, dozens and columns, and top/bottom number summaries.
- Overdue-number tracking, transition matrix, and RNG analysis displays.
- Smart Bet Advisor, bet spread, and profit projection panels.

**Note:** Roulette results are statistical observations, not guarantees of future outcomes. Gambling results remain uncertain; apparent patterns can occur by chance.

### Recoil — mouse compensation controls

Configure recoil compensation when firing:

- Enable or disable vertical compensation.
- Adjust strength, smoothing, and start delay.
- Choose whether compensation applies during hipfire, aim-down-sights (ADS), or both.

### Settings — application options

- Overlay-related options, including a **Stream Proof** setting intended to exclude the overlay from certain capture methods.
- Stretched-resolution width and height fields; `0` selects automatic detection.
- Preset controls where available.

## Application interface

Darkus Hack v2 uses a dark interface with purple accents and two main components:

1. **Startup console:** Displays initialization progress, status messages, and failures.
2. **In-game menu:** Organizes the available features and configuration controls.

**Reported shortcuts:** `F1` for menu, `Insert` to toggle the menu, and `End` to exit. Actual behavior may vary by build.

## Startup and troubleshooting

Keep the application package and any associated configuration or payload files together. The console may refer to an auxiliary component named `kd2.exe` during its driver-mapping stage.

### `kd2.exe` startup issue — reported workaround

A previously observed error was:

```text
[ERROR] Driver mapping failed.
kd2.exe returned a non-zero exit code.
```

The following sequence was **reported by a user as a successful workaround** for that specific issue; it has not been independently verified as a general fix:

1. Open **Rob Run** and close the game after reaching its main menu.
2. If Darkus Hack has been launched previously, locate the generated `payloads` folder and check whether `kd2.exe` is present.
3. The reported sequence involved starting that `kd2.exe` component before launching Darkus Hack again.
4. Reopen Darkus Hack and check whether startup proceeds normally.

**Security warning:** `kd2.exe` is a kernel-driver mapping component. Do not execute an unverified binary or override antivirus, driver-signature enforcement, Memory Integrity, or anti-cheat protections to make it run. The workaround is included for documentation, not as a safety or compatibility guarantee.

If the error persists, inspect the console output and Windows Code Integrity events to understand whether a driver was rejected.

## Compatibility and safety

- Designed for Windows; compatibility across Windows versions and game updates is not guaranteed.
- Kernel-level components can affect system integrity and stability. Verify binaries and use only software you trust.
- The game may prohibit third-party cheats or overlays; use can result in penalties or account restrictions.
- This is **not an official Rob Run product**.
- Branding does not establish ownership of third-party source code; original authorship and applicable licenses remain relevant.

## Developer

**Murat Mehmeti**  
GitHub: [github.com/infinite667](https://github.com/infinite667)
