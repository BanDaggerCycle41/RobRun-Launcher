# RobRun‑Launcher

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-dc2626?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-d97706?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0891b2?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

**RobRun‑Launcher** is a lightweight, cross‑platform launcher designed to streamline the process of running RobRun games and applications. It offers a clean, user‑friendly interface that supports automatic configuration, dynamic patching, and a robust plugin system. Whether you are a casual player, a developer, or a system administrator, RobRun‑Launcher provides a single point of entry to manage all your RobRun projects with ease.

---

## Overview

RobRun‑Launcher was created to solve common pain points encountered when launching RobRun games. Traditional launch methods require manual configuration of environment variables, patching of binary files, and complex command‑line arguments. RobRun‑Launcher consolidates these tasks into a single, intuitive GUI that handles:

- **Automatic detection** of installed RobRun binaries and associated resources.
- **Dynamic patching** of game files without manual edits.
- **Configuration management** through JSON and INI files that can be edited directly from the launcher.
- **Plugin support** for extending functionality (e.g., custom themes, analytics, or automated updates).
- **Cross‑platform compatibility** across Windows, macOS, and Linux.

The launcher is built with modern, open‑source technologies: Electron for the UI, Node.js for the backend, and a lightweight C++ module for high‑performance file manipulation. This combination ensures a responsive user experience while maintaining a small footprint.

---

## Key Features

- **Intuitive Dashboard** – Quickly view all installed RobRun games, their status, and launch options.
- **One‑Click Launch** – Start any game with a single click; the launcher handles all necessary environment setup.
- **Automatic Updates** – Detects updates to the launcher or game binaries and applies them automatically.
- **Patch Manager** – Seamlessly apply patches, mods, or configuration changes without editing files manually.
- **Config Editor** – Edit game configuration files (JSON, INI, XML) directly from the launcher with syntax highlighting and validation.
- **Plugin Architecture** – Extend the launcher with third‑party plugins for custom functionality.
- **Cross‑Platform** – Works natively on Windows, macOS, and Linux with consistent behavior.
- **Command‑Line Interface** – Advanced users can launch games or run scripts via the integrated CLI.
- **Telemetry & Analytics** – Optional, opt‑in telemetry for improving the product (no personal data shared).
- **Custom Themes** – Switch between light, dark, or custom themes to match your workflow.
- **Error Logging** – Detailed logs for troubleshooting, with automatic upload to the support server if you enable it.

---

## Configuration

RobRun‑Launcher uses a combination of JSON and INI files for configuration. All configuration files are stored in the launcher's data directory, which varies by operating system:

- **Windows**: `%APPDATA%\RobRun-Launcher`
- **macOS**: `~/Library/Application Support/RobRun-Launcher`
- **Linux**: `~/.config/RobRun-Launcher`

### Core Configuration File (`config.json`)

```json
{
 "launcherVersion": "1.4.3",
 "autoUpdate": true,
 "theme": "dark",
 "gamesDirectory": "/path/to/robrun/games",
 "plugins": [
    "plugin-example",
    "theme-dark"
 ],
 "telemetry": {
    "enabled": false,
    "endpoint": "https://telemetry.robrun.org"
 }
}
```

- **launcherVersion** – The current version of the launcher.
- **autoUpdate** – If `true`, the launcher will check for updates on startup.
- **theme** – The current UI theme (`light`, `dark`, or custom theme name).
- **gamesDirectory** – Root folder where RobRun binaries are located.
- **plugins** – Array of installed plugin names.
- **telemetry** – Telemetry settings (opt‑in only).

### Game Configuration (`games/<gameId>/settings.ini`)

Each game has its own INI file that stores specific launch parameters:

```ini
[General]
Name=Epic Adventure
Executable=epic_adventure.exe
Version=2.1.0
LaunchArgs=--fullscreen --no-vsync

[Graphics]
Resolution=1920x1080
VSync=true
AntiAliasing=4x
```

The launcher automatically loads these files, displays them in the UI, and uses them when launching the game.

---

## Usage Steps

### 1. Install the Launcher

Download the installer for your OS from the releases page (badge will be added automatically) and run it. Follow the on‑screen prompts to complete installation.

### 2. Add Your Games

- Launch the application.
- Click **Add Game** on the main dashboard.
- Browse to the folder containing the RobRun executable.
- The launcher will read the `settings.ini` file and display the game in the list.

### 3. Configure Launch Options

- Select a game from the list.
- Click **Edit Settings** to open the INI editor.
- Modify any key/value pair. The launcher validates syntax before saving.

### 4. Apply Patches

- Navigate to the **Patches** tab.
- Click **Add Patch** and select a patch file (JSON format).
- The launcher will apply changes to the game's configuration automatically.

### 5. Launch

- Highlight the desired game.
- Click **Launch** or press **Enter**.
- The launcher will set environment variables, apply patches, and start the executable.

### 6. Manage Plugins

- Go to **Extensions** → **Plugin Manager**.
- Click **Install Plugin** and choose a plugin from the marketplace.
- Enable or disable plugins via the toggle switch.

### 7. Command‑Line Usage

RobRun‑Launcher includes a CLI for automation:

```bash
# Launch a game by its ID
robrun-launcher --launch epic_adventure

# List all available games
robrun-launcher --list

# Apply a patch from the terminal
robrun-launcher --patch epic_adventure patch.json
```

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Launcher fails to start | Corrupted installation or missing dependencies | Re‑install the launcher. Ensure Node.js runtime is available (included in installer). |
| Games do not launch | Incorrect executable path or missing `settings.ini` | Verify `Executable` field in `settings.ini` matches the actual file name. |
| Patches not applied | Patch format invalid or file not found | Confirm patch file is JSON and contains correct keys. |
| Game crashes on launch | Incompatible graphics settings | Reduce resolution or disable VSync in `settings.ini`. |
| Launcher UI freezes | Too many plugins loaded | Disable or remove unnecessary plugins via Plugin Manager. |
| Telemetry data not sent | Network blocked or endpoint unreachable | Check firewall settings. Disable telemetry if not needed. |

**Log Files**
Logs are written to `logs/launcher.log`. If you encounter persistent issues, copy the log file and send it to the support team (contact info below).

---

## FAQ

### Q1: Can I run the launcher without installing it?
A1: Yes. The launcher can be run directly from the extracted ZIP archive. Simply execute `RobRun-Launcher.exe` (Windows) or `RobRun-Launcher` (macOS/Linux). The first run will create the necessary configuration directory.

### Q2: How do I update the launcher manually?
A2: Download the latest release from the releases page and overwrite the existing files. The launcher will prompt you to restart after the update.

### Q3: Is the launcher safe to use with third‑party mods?
A3: The launcher does not modify game binaries directly. It only updates configuration files and applies patches. Any third‑party mods must be compatible with the game's file format. Use caution and back up original files.

### Q4: Can I use the launcher in a headless environment?
A4: The core functionality is available via the CLI. However, the GUI requires a graphical environment. For headless use, rely on the CLI commands.

### Q5: Where can I find more documentation?
A5: The repository includes a `docs` folder with detailed API references, plugin development guides, and configuration examples.

### Q6: How can I contribute?
A6: Fork the repository, create a feature branch, and submit a pull request. Ensure your code passes the existing test suite and adheres to the coding standards outlined in `CONTRIBUTING.md`.

---

## Contact & Support

If you encounter any issues not covered above, please open an issue on GitHub or contact the support team at support@robrun.org. When filing an issue, attach the relevant log file and a brief description of the steps that led to the problem.

---

## License

RobRun‑Launcher is released under the MIT License. See the `LICENSE` file for details.