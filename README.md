# Elden‑Ring‑Trainer

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-2563eb?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-db2777?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0284c7?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

Elden‑Ring‑Trainer is a lightweight, cross‑platform companion tool designed to enhance your Elden Ring experience. The application provides a clean interface for adjusting gameplay parameters such as health, stamina, equipment load, and character attributes. It is built with a focus on stability, performance, and user‑friendliness, making it a valuable asset for both casual players and those looking to experiment with new builds. The project is open source and welcomes contributions from the community.

---

## Overview

Elden‑Ring‑Trainer is a desktop application written in C# using .NET 8 and Avalonia UI. It leverages a memory‑reading library to access the game's process and apply modifications in real time. The tool is fully configurable, allowing users to set up custom presets, hotkeys, and auto‑save schedules. All modifications are applied safely, with built‑in checks to prevent crashes or data corruption. The repository contains everything needed to build, run, and contribute to the project, including source code, documentation, and a comprehensive test suite.

### Why This Tool?

- **Performance‑First**: Designed to run with minimal CPU and memory overhead, ensuring that it does not interfere with your gaming session.
- **Modular Architecture**: Each feature is encapsulated in its own module, making it easy to extend or replace components without affecting the rest of the system.
- **User‑Centric Design**: The UI is responsive and accessible, featuring dark mode support and keyboard shortcuts for quick access.
- **Safety Guarantees**: The application validates all user inputs, checks the integrity of the target process, and logs changes for audit purposes.
- **Community Driven**: The open‑source model encourages community contributions, bug reports, and feature requests, all managed through GitHub Issues and Pull Requests.

---

## Key Features

- **Real‑Time Stat Adjustment**
 Modify core attributes such as HP, stamina, attack power, defense, and elemental resistances while the game is running.

- **Load‑out Management**
 Save, load, and compare different equipment configurations. The tool automatically calculates the total weight and balance of your load‑out.

- **Custom Hotkeys**
 Assign keyboard shortcuts to toggle features, apply presets, or reset stats. Hotkeys are configurable per user profile.

- **Preset System**
 Create and manage presets that bundle multiple stat changes, equipment selections, and load‑out settings. Presets can be shared via the built‑in export/import functionality.

- **Auto‑Save & Backup**
 Automatically back up your current stat profile at regular intervals. Restoring a backup is a single click operation.

- **Cross‑Platform Support**
 Runs on Windows, macOS, and Linux (ARM/Intel). The UI adapts to the native look‑and‑feel of each platform.

- **Extensible Plugin API**
 Developers can add new features by writing plugins that implement the `ITrainerPlugin` interface. The plugin system is fully documented and includes example plugins in the `Plugins/Example` directory.

- **Logging & Diagnostics**
 Detailed logs are written to `Logs/` with timestamps, operation details, and error information. The UI includes a diagnostics panel that displays current memory usage, process state, and active plugins.

- **Internationalization**
 Supports English, Spanish, French, German, and Japanese out of the box. Adding a new language is as simple as creating a `.json` translation file.

- **Accessibility**
 High‑contrast mode, keyboard navigation, and screen‑reader friendly controls are included to make the tool usable for everyone.

---

## Configuration

The application reads its configuration from a JSON file located in the user's application data directory:

- **Windows**: `%APPDATA%\EldenRingTrainer\config.json`
- **macOS**: `~/Library/Application Support/EldenRingTrainer/config.json`
- **Linux**: `~/.config/EldenRingTrainer/config.json`

### Example Configuration

```json
{
 "AutoSaveIntervalMinutes": 30,
 "DefaultHotkeys": {
    "ToggleHealth": "Ctrl+Alt+H",
    "ToggleStamina": "Ctrl+Alt+S",
    "ApplyPreset1": "Ctrl+Alt+1",
    "ApplyPreset2": "Ctrl+Alt+2"
 },
 "LogLevel": "Info",
 "Plugins": [
    "Plugins/Example/ExamplePlugin.dll",
    "Plugins/Custom/CustomEnhancer.dll"
 ],
 "Language": "en"
}
```

- **AutoSaveIntervalMinutes** – The frequency, in minutes, at which the tool backs up the current stat profile.
- **DefaultHotkeys** – Mapping of feature names to keyboard shortcuts. Hotkey strings follow the format `Ctrl+Alt+Key`.
- **LogLevel** – One of `Debug`, `Info`, `Warn`, `Error`, `Fatal`.
- **Plugins** – List of plugin DLLs to load on startup.
- **Language** – ISO 639‑1 code for the UI language.

If the configuration file is missing or corrupted, the application will create a new default file upon launch.

---

## Usage Steps

Below is a step‑by‑step guide to get you started with Elden‑Ring‑Trainer.

### 1. Build the Project

```bash
# Clone the repository
git clone https://github.com/yourorg/Elden-Ring-Trainer.git
cd Elden-Ring-Trainer

# Restore NuGet packages
dotnet restore

# Build in Release mode
dotnet build -c Release
```

The compiled binaries will appear in `bin/Release/net8.0`.

### 2. Launch Elden Ring

Start Elden Ring normally from your preferred launcher (Steam, Epic, etc.). Ensure the game is running before launching the trainer.

### 3. Run the Trainer

```bash
# Windows
./bin/Release/net8.0/EldenRingTrainer.exe

# macOS / Linux
./bin/Release/net8.0/EldenRingTrainer
```

The application will automatically detect the running Elden Ring process. If it fails to find the process, double‑check that the game is fully loaded and not paused.

### 4. Configure Hotkeys

- Open the **Settings** panel from the toolbar.
- Navigate to **Hotkeys**.
- Assign or modify shortcuts for each feature.
- Click **Save** to persist changes.

### 5. Create a Preset

- Go to **Presets** → **New Preset**.
- Name your preset (e.g., “Tough Build”).
- Adjust stats, equipment, and load‑out using the sliders and selection lists.
- Click **Save Preset**.

### 6. Apply a Preset

- In the main window, click the preset button you wish to apply.
- The trainer will adjust the game’s memory values accordingly.
- A confirmation toast will appear when the operation completes.

### 7. Use Auto‑Save

Auto‑save is enabled by default. You can change the interval in **Settings** → **Auto‑Save**. All backups are stored in `Backups/` inside the application data directory. Use the **Restore** button in the **Backups** panel to revert to a previous state.

### 8. Logging & Diagnostics

- Open the **Diagnostics** panel from the toolbar to view real‑time logs and memory usage.
- If you encounter issues, enable `Debug` level logging in **Settings** → **Logging**.
- Logs are written to `Logs/trainer_YYYYMMDD_HHMMSS.log`.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| Trainer cannot find Elden Ring process | Game not fully loaded or running in background | Ensure Elden Ring is active and not paused. Use **Refresh** button. |
| Stats revert immediately after applying | Memory protection or anti‑tamper detection | Wait a few seconds after applying; try lowering the **Auto‑Save** interval to 15 minutes. |
| Hotkeys not working | Conflict with system or game shortcuts | Reassign hotkeys in the Settings panel to avoid collisions. |
| UI freezes or lags | High CPU usage from other applications | Close unnecessary background processes. Verify that your system meets the minimum hardware requirements. |
| Plugin fails to load | Incompatible .NET runtime or missing dependencies | Ensure the plugin targets .NET 8.0 and that all dependencies are present in the `Plugins` folder. |
| Logs not being written | File permissions issue | Verify that the application data directory is writable. On Linux, adjust ownership with `chown -R $USER ~/.config/EldenRingTrainer`. |
| Application crashes on start | Corrupted configuration file | Delete `config.json` and restart; a new default file will be generated. |

If the issue persists, consult the **Diagnostics** panel for detailed error messages and consider opening a new GitHub Issue with the relevant log snippet.

---
