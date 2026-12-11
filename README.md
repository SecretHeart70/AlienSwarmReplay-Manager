# AlienSwarmReplay-Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-d97706?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-dc2626?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

AlienSwarmReplay-Manager is a comprehensive, cross‑platform tool designed to streamline the handling, organization, and playback of Alien Swarm replays. Whether you are a competitive player looking to analyze every engagement or a casual gamer wanting to relive your best moments, this manager offers a polished, user‑friendly experience that integrates seamlessly with the game’s existing replay system. The project is written in modern C++ with a Qt‑based GUI, ensuring a responsive interface while maintaining low overhead on system resources.

---

## Overview

Alien Swarm is renowned for its fast‑paced cooperative gameplay, and replays are an essential part of improving teamwork and strategy. However, the native replay system can be cumbersome: files are scattered across various directories, metadata is limited, and playback options are minimal. AlienSwarmReplay-Manager consolidates all of these aspects into one application. It automatically indexes your replay collection, provides powerful filtering and sorting capabilities, and offers a rich playback suite that supports advanced features such as frame‑accurate navigation, custom camera angles, and replay comparison tools.

Key benefits include:

- **Centralized Library** – All replays appear in a single, searchable library regardless of where they are stored on your machine.
- **Rich Metadata** – The manager extracts and displays detailed information such as map name, player list, score, duration, and in‑game events (e.g., kills, objectives, time stamps).
- **Advanced Playback** – Play, pause, rewind, fast‑forward, and scrub with sub‑frame precision. Toggle between first‑person, third‑person, and cinematic camera modes.
- **Comparison Mode** – Load two replays side‑by‑side to compare strategies, timings, or performance metrics.
- **Export & Share** – Export replay clips, screenshots, or annotated PDFs for sharing with teammates or on social platforms.
- **Automation** – Configure automatic import of new replays, scheduled backups, and cleanup of old files.

By integrating these features, AlienSwarmReplay-Manager empowers users to gain deeper insights into their gameplay, foster team communication, and preserve memorable moments for posterity.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Automatic Library Population** | Scans default and custom directories, adding new replays as they appear. |
| **Metadata Extraction** | Parses replay files to display map, players, score, duration, and event logs. |
| **Flexible Filtering & Sorting** | Filter by date, map, team, score range, or event type; sort by any metadata field. |
| **Frame‑Accurate Scrubbing** | Precise control over playback position with a slider that updates every frame. |
| **Multiple Camera Modes** | Switch between first‑person, third‑person, and custom camera paths. |
| **Replay Comparison** | Load two replays simultaneously to compare actions, timings, and outcomes. |
| **Export Options** | Save screenshots, video clips, or PDF summaries with embedded metadata. |
| **Customizable Hotkeys** | Assign keyboard shortcuts for common actions like play, pause, and skip. |
| **Cross‑Platform Support** | Runs on Windows, macOS, and Linux without requiring additional dependencies. |
| **Lightweight and Fast** | Minimal CPU usage during idle periods; responsive even on modest hardware. |

---

## Configuration

The application ships with a built‑in configuration editor located under **Settings → Preferences**. The configuration file is stored in a human‑readable format (`.ini`) and can also be edited manually if desired.

### General Settings

| Option | Description | Default |
|--------|-------------|---------|
| `LibraryPath` | Root directory where the manager will search for replay files. | `~/AlienSwarm/Replays` |
| `AutoImport` | Enable or disable automatic scanning for new replays. | `true` |
| `BackupEnabled` | Toggle automatic backup of replay files to a separate folder. | `false` |
| `BackupPath` | Destination directory for backups. | `~/AlienSwarm/Backups` |
| `CleanupOld` | Delete replays older than a specified number of days. | `0` (disabled) |
| `CleanupDays` | Number of days before a replay is considered old. | `30` |

### Playback Settings

| Option | Description | Default |
|--------|-------------|---------|
| `DefaultCamera` | Camera mode used when opening a replay. | `ThirdPerson` |
| `FrameRate` | Target frames per second for playback. | `60` |
| `AutoPauseOnFocusLoss` | Pause playback when the window loses focus. | `true` |
| `ShowEventMarkers` | Display visual markers for key in‑game events. | `true` |

### Hotkey Configuration

The manager supports a comprehensive hotkey system. Press **Settings → Hotkeys** to view or modify the following actions:

- `Play / Pause` – Space
- `Step Forward` – Right Arrow
- `Step Backward` – Left Arrow
- `Fast Forward` – Shift + Right Arrow
- `Rewind` – Shift + Left Arrow
- `Open Replay` – Ctrl + O
- `Export Screenshot` – Ctrl + S

Custom key combinations can be defined by selecting the desired action and pressing the new key sequence. The system will warn if a conflict arises.

---

## Usage Steps

### 1. Installation

- Extract the archive to your preferred location.
- Launch the executable (`AlienSwarmReplayManager.exe` on Windows, `AlienSwarmReplayManager.app` on macOS, or `AlienSwarmReplayManager` on Linux).

### 2. Initial Setup

- On first run, the application will create a default configuration file and a library folder if none exist.
- Open **Settings → Preferences** and verify that `LibraryPath` points to the directory where your replays are stored. Adjust if necessary.

### 3. Importing Replays

- If `AutoImport` is enabled, the manager will automatically detect new files and add them to the library.
- To perform a manual import, click the **Import** button in the toolbar or use the hotkey **Ctrl + O**. Navigate to the desired replay file and confirm.

### 4. Browsing the Library

- The main window displays a table of all indexed replays. Columns include **Date**, **Map**, **Players**, **Score**, **Duration**, and **Events**.
- Use the search bar to locate a specific replay by name or player. Filters on the left allow narrowing the view by date range, map, or event type.

### 5. Playing a Replay

- Double‑click a row or select it and press **Enter** to launch the playback window.
- The playback window provides a toolbar with standard controls: play, pause, stop, rewind, forward, and a slider for scrubbing.
- Use the camera mode selector to switch perspectives. The third‑person view is the default, but first‑person offers a more immersive experience.

### 6. Comparison Mode

- Open two replays in separate windows. In each window’s toolbar, click **Compare**. The manager will align both replays on a shared timeline, allowing you to observe differences side‑by‑side.
- Use the comparison slider to jump to specific timestamps simultaneously.

### 7. Exporting Content

- **Screenshots**: While a replay is playing, press **Ctrl + S** to capture the current frame. The image is saved to the `Screenshots` subfolder within the library.
- **Video Clips**: Select a time range in the timeline, right‑click, and choose **Export Clip**. The clip is encoded in MP4 format and stored in the `Clips` folder.
- **PDF Summary**: From the replay window, click **Export → PDF Summary**. The resulting document includes replay metadata, key event timestamps, and a thumbnail of the first frame.

### 8. Advanced Options

- **Event Highlighting**: Enable or disable event markers via **Playback Settings → ShowEventMarkers**. When active, the timeline will display colored dots representing kills, objectives, and other significant actions.
- **Custom Camera Paths**: Use the camera editor to define a sequence of waypoints. Save the path and apply it during playback for cinematic replays.
- **Backup**: If `BackupEnabled` is true, the manager will copy each imported replay to the `BackupPath`. You can also manually trigger a backup from **File → Backup All**.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Replays do not appear in the library | `LibraryPath` is incorrect or the folder is empty | Verify the path in **Preferences** and ensure replays are stored there. |
| Playback freezes or lags | Hardware acceleration disabled | Enable GPU acceleration in the system settings or update graphics drivers. |
| No audio during playback | Audio device not detected | Ensure the default audio output device is correctly configured in your OS. |
| Export fails with “permission denied” | File system permissions | Run the application with elevated privileges or change folder ownership. |
| Comparison mode shows misaligned timelines | Different frame rates | Set the same `FrameRate` in **Playback Settings** for both replays. |
| Unexpected crash on launch | Corrupted configuration file | Delete or rename `AlienSwarmReplayManager.ini` and restart the application. |
| Hotkey conflicts | Two actions assigned to the same key | Reassign one of the conflicting actions in **Hotkeys**. |

If the issue persists, consult the log file located in `~/.AlienSwarmReplayManager/logs/` (Linux/macOS) or `C:\Users\<User>\AppData\Roaming\AlienSwarmReplayManager\logs\` (Windows). The log contains detailed diagnostic information that can be shared with the support team.

---