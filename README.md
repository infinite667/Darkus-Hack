# Darkus Hack v1 — ROB RUN

**Darkus Hack v1** is a creator-developed cheat/overlay launcher for **ROB RUN**. The creator has confirmed and verified the project. It is designed to start the overlay after the game reaches its main menu, then monitor whether the overlay successfully detects in-game player data.

> This README documents the supplied v1 package and its configuration. The archive does not include source code or a detailed list of in-game cheat features, so undocumented functions, hotkeys, and menu options are not claimed here.

## Package contents

```text
Darkus/
├── Darkus-Hack.exe
└── Darkus-Settings.ini
```

| File | Description |
|---|---|
| `Darkus-Hack.exe` | Darkus Hack launcher for ROB RUN. Starts and supervises the overlay according to the launcher settings. |
| `Darkus-Settings.ini` | Optional configuration file for startup timing, attachment monitoring, retry behavior, and process naming. |

## How the launcher works

The supplied configuration describes this startup flow:

1. **Detect ROB RUN:** The launcher waits for `ROB RUN.exe` to start.
2. **Wait for the game window:** With the default configuration, it waits until ROB RUN owns a visible top-level window.
3. **Allow the main menu to load:** It waits an additional five seconds before starting the overlay.
4. **Check for game data:** After the overlay starts, the launcher allows up to 120 seconds for it to report player data through `status.log`.
5. **Retry if attachment fails:** If the expected data does not appear, the launcher can restart the overlay up to three times. The configuration comments say it moves the stale runtime cache aside before each retry so discovery can begin with a clean scan.

This supervision is intended to avoid leaving the overlay indefinitely at a “Waiting for game” state when a match does not attach.

## Configuration

You can edit `Darkus-Settings.ini` with any text editor. Keep it in the same folder as `Darkus-Hack.exe`.

| Setting | Default | Description |
|---|---:|---|
| `menu_wait_window` | `1` | `1` waits for ROB RUN to own a visible top-level window before the menu delay begins. `0` starts the delay as soon as the game process is detected. |
| `menu_delay` | `5` | Extra delay in seconds to let the main menu finish loading before the overlay starts. |
| `attach_timeout` | `120` | Time in seconds allowed for the overlay to report game data, described in the configuration as player data in `status.log`. |
| `reattach_attempts` | `3` | Maximum number of overlay restart attempts if game data is not detected. |
| `hide_launcher` | `0` | Driver-based launcher hiding. Disabled in the supplied configuration. The INI comments warn that process-list unlinking is cross-checked by PatchGuard on the referenced build and can cause bugcheck `0x109`. |
| `masquerade` | `1` | When enabled, the launcher and overlay are copied to randomly selected benign-looking process names on each launch. The INI comments describe this as the replacement for the process-hiding option. |

### Tuning startup behavior

- If the overlay starts while ROB RUN is still loading, increase `menu_delay`.
- If the main menu is already loaded but the launcher waits too long, reduce `menu_delay`.
- If player data takes longer than expected to appear, review `attach_timeout`.
- The supplied configuration keeps `hide_launcher=0`. The INI explicitly warns of a potential system crash associated with enabling it on the referenced build; do not enable it based on guesswork.
- `masquerade=1` is enabled by default. This changes the process names used at launch and can make the program less transparent to inspect or troubleshoot.

Delete `Darkus-Settings.ini` only if you want the executable to use its built-in defaults, as stated in the configuration header.

## Installation and use

1. Download or clone this repository.
2. Extract the `Darkus` folder if you downloaded the ZIP archive.
3. Keep `Darkus-Hack.exe` and `Darkus-Settings.ini` together in the same folder.
4. Start ROB RUN and allow it to reach the main menu.
5. Launch `Darkus-Hack.exe`.
6. Allow the launcher time to start the overlay and detect game data.

The supplied package is a Windows executable. The archive does not specify supported Windows versions or a list of supported ROB RUN builds.

## Compatibility and limitations

- **Target game:** ROB RUN
- **Launcher executable:** `Darkus-Hack.exe`
- **Configuration file:** `Darkus-Settings.ini`
- **Game process referenced by the configuration:** `ROB RUN.exe`
- **Attachment/data indicator referenced by the configuration:** `status.log` containing player data

The supplied archive does not document the overlay's individual cheat options, hotkeys, supported ROB RUN versions, screenshots, or source code. Add those details only after verifying them in the application.

## Developer and project status

- **Developer:** Darkus Hack creator
- **Project ownership:** Created and maintained by the project creator
- **Verification:** The creator confirms that this is their project and that the release has been verified
- **Release:** Darkus Hack v1

## Security and fair-play notice

- Darkus Hack is an unofficial modification for ROB RUN; it is not presented as an official game component or as affiliated with the ROB RUN developers.
- Using cheats may violate the game's rules and can lead to account or server restrictions.
- The supplied archive does not include the source code, so this README does not describe internal implementation details that cannot be confirmed from the package.
- Process masquerading and driver-related hiding behavior can trigger security alerts or cause compatibility and stability issues.

Use the software only where third-party modifications are permitted.

## Version information

| Field | Value |
|---|---|
| Project | Darkus Hack |
| Developer | Project creator |
| Verification | Creator-verified |
| Version | v1 |
| Game | ROB RUN |
| Platform | Windows |
| Main executable | `Darkus-Hack.exe` |
| Configuration | `Darkus-Settings.ini` |

---

**Documentation note:** Prepared from the `Darkus-Hack-v1.zip` package and the comments in its supplied INI configuration.
