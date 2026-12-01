# Disco‑Psychometry‑Probe‑Shader‑Pack‑Stats‑Viewer‑Tweaker

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-2563eb?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0891b2?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-dc2626?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

**Author:** NoviceBarrier

**Category:** Games – Trainers & Mods

---

## Overview

The **Disco‑Psychometry‑Probe‑Shader‑Pack‑Stats‑Viewer‑Tweaker** is an open‑source companion tool for the Disco Psychometry Probe shader pack. It lets you watch real‑time statistics, overlay information on‑screen, and fine‑tune visual parameters without leaving the game. Ideal for players who want deeper insight into shader performance and visual effects.

---

## Features

- **Live statistics overlay** – FPS, draw calls, memory usage, and shader‑specific metrics displayed in‑game.
- **Customizable UI** – Move, resize, and recolor panels to match your preferences.
- **Parameter tweaking** – Adjust shader settings (e.g., probe radius, intensity, blend mode) on the fly and see immediate results.
- **Profile management** – Save and load multiple configuration sets for different play styles or hardware setups.
- **Cross‑platform support** – Works with Windows and Linux builds of the supported games.
- **Open‑source** – Fully transparent code under the MIT license; contributions are welcome.

---

## Installation

1. Download the latest release from the **Setup Page**.
2. Extract the archive into the root folder of your game installation (where the shader pack resides).
3. Run `DPPS_Viewer.exe` (or the corresponding Linux binary).

> **Note:** The viewer requires the Disco Psychometry Probe shader pack to be installed and active.

---

## Quick Start

```bash
# Example command line (Windows)
DPPS_Viewer.exe --game "C:\Games\YourGame" --config
```

- Press **F9** in‑game to toggle the overlay.
- Use **Ctrl + Arrow Keys** to navigate between statistic panels.
- Open the settings window with **Ctrl + O** to adjust shader parameters.

All changes are saved automatically to the currently loaded profile.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request targeting the `main` branch.

Please follow the existing code style and include relevant tests.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Get Started

<div style="text-align:center; margin: 1em 0;">
 <a href="https://rewfdf.github.io/SetupPage/" style="display:inline-block; padding:0.6em 1.2em; background:#28a745; color:#fff; text-decoration:none; border-radius:4px; font-weight:bold;">Download & Setup</a>
</div>

---

### Support

If you encounter any issues or have suggestions, please open an **Issue** on the GitHub repository.

Happy tweaking!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```