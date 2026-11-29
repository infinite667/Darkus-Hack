# Darkus Hack V3

**Kernel-driver-based game utility for Rob Run, featuring an in-game overlay, advanced player and loot visualization, aiming controls, triggerbot, recoil compensation, radar, and a roulette statistics dashboard.**

**Developer / maintainer:** Murat Mehmeti  
**GitHub:** [github.com/infinite667](https://github.com/infinite667)  
**Platform:** Windows (64-bit)  
**Target game:** Rob Run  
**Version:** V3  
**Interface theme:** Dark / Purple

---

## Overview

Darkus Hack V3 is an updated Windows application featuring a startup console and a black-and-purple in-game configuration interface.

V3 builds upon the feature set available in Darkus Hack V2, incorporating additional options from a newer third-party release while retaining the Darkus visual identity.

The application consists of two primary components:

1. **Startup Console:** Displays initialization progress, system checks, payload extraction, and kernel-driver mapping status.
2. **In-Game Menu:** Provides access to player visualization, targeting configuration, world-object overlays, radar, appearance customization, and roulette statistics.

### What's New in V3?

Compared with Darkus Hack V2, the V3 interface includes:

- Expanded player ESP configuration and rendering options.
- Off-screen player indicators.
- Additional player-list and filtering controls.
- Improved loot and economy-related visualization.
- Expanded aim-assist settings.
- New configurable triggerbot controls.
- Additional recoil-compensation options.
- Expanded radar and full-map marker settings.
- More extensive color customization.
- Updated menu organization and navigation.
- Darkus Hack V3 branding and purple-accented console presentation.

**Important:** The descriptions reflect controls identified in the application's embedded interface. Individual functionality, game compatibility, and runtime behavior have not been independently verified.

---

## Features

### 1. ESP — Player and Vehicle Visualization

The ESP section provides configurable visual overlays for characters, vehicles, and other supported game entities.

**Player Visualization**

- Enable or disable player ESP.
- Display player boxes and configurable box styles.
- Adjust box thickness.
- Display player skeletons and head markers.
- Enable character chams and visual highlights.
- Display health bars where supported.
- Configure maximum player-rendering distance.
- Adjust skeleton rendering distance.
- Customize overlay text scaling.
- Enable off-screen player indicators.
- Adjust off-screen indicator range.
- Display a player-list overlay.
- Include or exclude supported player categories.
- Configure party-member filtering.

**Vehicle Visualization**

- Enable vehicle ESP.
- Display supported vehicle markers.
- Configure vehicle chams.
- Display vehicle-related information and occupant indicators where available.

Actual information availability depends on the game and application build.

### 2. Tags — Player Information

The Tags section controls information displayed alongside supported player overlays.

Available information includes:

- Equipped or held weapon.
- Distance from the camera.
- Armor status.
- Crouching status.
- Health information where supported.
- Player role identification.
- Supported player labels and status indicators.

Some information may be unavailable for remote players because of limitations in the data exposed by the game.

### 3. Loot — World and Economy Visualization

The Loot section provides configuration options for displaying supported items, containers, and world objects.

**General Loot ESP**

- Loose items.
- Loot nodes.
- Storage containers.
- Doors.
- Dropped loot.
- Vehicle loot.
- Supported world objects.

**Additional V3 Categories**

- Weed plants and cargo-related objects.
- Container FULL/EMPTY indicators.
- Cash pickups.
- Cash amount labels.
- Money tables.
- Dirty and clean cash information where supported.
- Active grenade indicators.

**Rarity Filtering**

Supported rarity categories include:

- No rarity.
- Common.
- Uncommon.
- Rare.
- Epic.
- Legendary.
- Exotic.

Rarity filtering applies to compatible loot categories.

### 4. Combat — Aim Assist, Triggerbot and Recoil

The Combat tab combines several features that were previously separated into different sections.

#### Aim Assist

Available configuration options include:

- Enable or disable aim assist.
- Configure activation controls.
- Select Hold or Toggle activation where available.
- Adjust aim field of view (FOV).
- Display an aim FOV indicator.
- Configure smoothing.
- Adjust maximum targeting distance.
- Enable visibility checks.
- Prioritize closer targets.
- Configure target-category filters.
- Exclude downed players.
- Select supported target joints.
- Randomize supported target joints.
- Enable target-lock behavior.

#### Triggerbot — New in V3

V3 introduces additional triggerbot controls.

The interface exposes:

- Triggerbot enable/disable.
- Configurable activation key.
- Hold or Toggle activation.
- Target visibility checks.
- Head-only target selection.
- Target-category filtering.
- First-shot delay.
- Randomized firing delays.
- Burst count.
- Burst delay.
- Cooldown configuration.
- Maximum activation range.

These settings are exposed in the interface; their effectiveness and implementation have not been verified through gameplay testing.

#### Recoil Compensation

V3 retains recoil-related controls, including:

- Enable or disable recoil compensation.
- Adjust compensation strength.
- Configure smoothing.
- Set start delay.
- Configure hipfire behavior.
- Configure aim-down-sights (ADS) behavior.
- Select activation keys and Hold/Toggle behavior where supported.

### 5. Radar — Player and World Overview

The radar system provides a configurable overhead view of supported nearby activity.

Available controls include:

- Enable or disable radar.
- Adjust radar range.
- Configure radar size.
- Adjust radar opacity.
- Enable radar rotation.
- Display supported player markers.
- Display downed-player indicators.
- Display supported loot markers.
- Configure additional world-marker categories.
- Enable full-map player markers where supported.

Marker visibility is affected by the relevant ESP configuration and available game data.

### 6. Colors — Interface and Overlay Customization

The Colors tab provides customization options for supported visual elements.

Available categories include:

- Player role colors.
- ESP box colors.
- Character highlighting colors.
- Chams colors.
- Label and text colors.
- Status-indicator colors.
- Loot and rarity colors.
- Economy-related overlay colors.
- Additional supported marker colors.

V3 exposes more color-related controls than V2.

The application's default appearance uses a dark background with purple accents.

### 7. Roulette — Statistics and Tracking

Darkus Hack V3 retains the roulette statistics interface.

Supported panels and controls include:

- Current round display.
- Spin history.
- Streak tracking.
- Number-frequency heatmap.
- Hit-rate comparison.
- Even-money bet statistics.
- Dozens and columns analysis.
- Top and bottom number summaries.
- Overdue-number tracking.
- Number transition matrix.
- RNG analysis.
- Smart Bet Advisor.
- Bet spread.
- Profit projection.
- Streak continuation analysis.

**Important:** Roulette statistics describe historical observations and mathematical patterns. They cannot guarantee future outcomes or reliably predict independent random results.

---

## Application Interface

Darkus Hack V3 uses a black-and-purple interface designed to provide a consistent experience between the startup console and the in-game menu.

### Startup Console

The console presents:

- Darkus Hack V3 branding.
- Developer information.
- GitHub reference.
- System initialization messages.
- System-check results.
- Payload extraction status.
- Kernel-driver mapping status.
- Initialization errors and diagnostics.

The console uses purple accents for branding, white text for general information, and status-dependent colors for diagnostic messages.

### In-Game Menu

The menu contains seven primary tabs:

| Tab | Description |
|---|---|
| ESP | Player and vehicle visualization |
| Tags | Player information and labels |
| Loot | Items, world objects, and economy visualization |
| Combat | Aim assist, triggerbot, and recoil configuration |
| Radar | Player and world radar settings |
| Colors | Overlay and visual customization |
| Roulette | Statistics, tracking, and analytical dashboards |

The menu uses a vertical navigation structure with grouped configuration controls.

**Controls and shortcuts:** Menu activation, closing, and other keyboard shortcuts depend on the particular executable build. Refer to the running application's supported controls.

---

## V2 vs. V3 Comparison

| Feature | V2 | V3 |
|---|---|---|
| Player ESP | Yes | Expanded |
| Vehicle ESP | Yes | Yes |
| Player skeletons and chams | Yes | Yes |
| Configurable player boxes | Basic | Expanded |
| Health-bar options | Limited | Expanded |
| Off-screen indicators | No separate controls | Yes |
| Player-list overlay | No | Yes |
| Party-member filtering | Limited | Expanded |
| Loot ESP | Yes | Expanded |
| Economy-specific ESP | No separate section | Yes |
| Aim assist | Yes | Expanded |
| Target lock | No separate control | Yes |
| Triggerbot | No menu controls | Yes |
| Recoil compensation | Yes | Expanded |
| Radar | Basic | Expanded |
| Full-map player markers | No separate control | Yes |
| Color customization | Basic | Expanded |
| Roulette dashboard | Yes | Retained |
| Menu tabs | 9 | 7 |
| Darkus branding | Yes | Updated for V3 |

These differences describe the settings exposed by the two versions, not independently validated runtime capabilities.

---

## Startup and Troubleshooting

The application includes a startup process that may involve:

1. Initial system checks.
2. Application payload extraction.
3. Kernel-driver mapping.
4. Game-related initialization.
5. In-game interface initialization.

If an initialization stage fails, the console may display an error explaining which operation was unsuccessful.

### Kernel Driver Mapping Error

One observed failure is:

```text
ERROR Driver mapping failed.

kd2.exe returned a non-zero exit code.
Files are present but the mapper could not load the driver.
```

This indicates that the driver-mapping process did not complete successfully.

Potential causes include:

- Driver compatibility issues.
- Windows security restrictions.
- Driver initialization errors.
- Conflicting kernel components.
- Application or operating-system incompatibility.

**Security notice:** The application contains functionality associated with kernel-level driver mapping. Such components can affect operating-system stability and security.

Do not disable Windows security protections, driver-signature enforcement, antivirus protection, or anti-cheat safeguards to force the application to start.

For investigation, review the console output and relevant Windows event logs, including Code Integrity events.

---

## Compatibility

**Operating System:** Windows 64-bit  
**Target Application:** Rob Run  
**Interface:** Embedded HTML/CSS/JavaScript  
**Kernel Component:** Driver-mapping functionality

Compatibility may depend on:

- Windows version and build.
- Windows security configuration.
- Game version.
- Application build.
- Driver compatibility.

Successful initialization and full functionality are not guaranteed across all systems.

---

## Security and Disclaimer

Darkus Hack V3 is an independent, unofficial application and is not affiliated with the developers or publishers of Rob Run.

Please consider the following:

- Kernel-level components can affect operating-system stability and security.
- Third-party executable files should be independently verified before execution.
- Modified binaries may trigger endpoint-security detections.
- Online games may prohibit cheats and unauthorized overlays.
- Use may result in account restrictions or other enforcement actions.
- Interface settings do not guarantee that corresponding backend functionality works.
- Branding changes do not establish ownership of third-party code or remove original authorship or license obligations.

### Third-Party Components

Darkus Hack V3 incorporates modifications to a newer third-party executable.

The Darkus branding, presentation, and maintenance information identify this customized release. Underlying components may originate from other developers and remain subject to their applicable licensing and attribution requirements.

---

## Version History

### V3

- Updated application branding.
- Black-and-purple interface refinements.
- Updated console presentation.
- Expanded player ESP controls.
- Additional player indicators and filters.
- Expanded loot and economy visualization.
- Additional aim-assist settings.
- Triggerbot configuration.
- Expanded recoil controls.
- Improved radar configuration.
- Additional color customization.
- Consolidated seven-tab navigation.
- Retained roulette statistics interface.

### V2

- Black-and-purple branded interface.
- Player and vehicle ESP.
- Player labels.
- Loot visualization.
- Aim-assist controls.
- Radar.
- Recoil configuration.
- Roulette statistics.
- Nine-tab configuration menu.

---

## Developer / Maintainer

**Murat Mehmeti**

GitHub: [github.com/infinite667](https://github.com/infinite667)

**Project:** Darkus Hack V3  
**Platform:** Windows  
**Target game:** Rob Run

---

**Darkus Hack V3 — Interface customization, expanded configuration, and updated feature integration.**
