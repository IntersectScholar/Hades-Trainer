# Hades Trainer

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-16a34a?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
  <br>
  <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-b45309?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-65a30d?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

**Hades Trainer** — Windows desktop utility and release bundle.

## Overview
Hades Trainer is a lightweight Windows desktop utility designed to enhance the user experience for a popular action‑RPG title. It provides a convenient companion that allows players to adjust various in‑game parameters, monitor performance metrics, and automate repetitive tasks—all through a clean, user‑friendly interface. The tool is distributed as a ready‑to‑run bundle, requiring no additional dependencies.

## Key Capabilities
- **Real‑time Parameter Adjustment** – Modify gameplay variables such as health, resources, and difficulty settings on the fly.
- **Performance Monitoring** – Live display of FPS, CPU/GPU usage, and memory consumption.
- **Automation Scripts** – Define simple scripts to automate routine actions (e.g., auto‑saving, repetitive button presses).
- **Snapshot System** – Save and restore custom configuration profiles with a single click.
- **Overlay Support** – Optional in‑game overlay that shows selected metrics without leaving the game window.
- **Portable Execution** – Run directly from a USB stick or any folder without installation.

## Workflows & Usage
1. **Download & Extract**
   Download the latest release zip, extract to a desired location, and launch `HadesTrainer.exe`.

2. **Initial Setup**
   - Choose your preferred theme and language in the *Settings* tab.
   - Enable the overlay if you want on‑screen metrics.

3. **Create a Profile**
   - Open the *Profiles* tab, click **New**, adjust the parameters you wish to control, and **Save**.
   - Activate the profile while the game is running to apply changes instantly.

4. **Add Automation**
   - Navigate to the *Scripts* tab, create a new script, and use the simple DSL to define actions (e.g., `repeat 5 { press "F" delay 200 }`).
   - Bind the script to a hotkey for quick execution.

5. **Use the Overlay**
   - Toggle the overlay from the main window or press the default hotkey **Ctrl + Shift + O**.
   - Drag the overlay to your preferred screen corner.

6. **Save & Share**
   - Export profiles and scripts via the **Export** button to share with friends or back up your setup.

## Architecture & Modules
```
HadesTrainer/
├─ Core/                # Core engine handling memory access and real‑time updates
├─ UI/                  # WinForms/WPF based graphical interface
├─ Config/              # JSON parser, schema validation, and profile manager
├─ Scripts/             # Lightweight interpreter for automation scripts
├─ Overlay/             # DirectX overlay renderer
└─ Utils/               # Helper libraries (logging, diagnostics, etc.)
```
- **Core Engine** – Handles safe interaction with the game's process using documented Windows APIs.
- **UI Layer** – Provides a responsive, theme‑aware interface with drag‑and‑drop support.
- **Configuration Manager** – Loads, validates, and persists user settings and profiles.
- **Script Interpreter** – Executes automation scripts in a sandboxed environment to avoid interference with the game.
- **Overlay Renderer** – Draws on‑screen information using DirectX 11 with minimal performance impact.

## FAQ
**Q: Is Hades Trainer safe to use?**
A: Yes. The utility interacts with the game through official Windows APIs and does not modify any game files on disk.

**Q: Do I need administrator rights?**
A: Administrator privileges are only required if the game runs with elevated rights. Otherwise, standard user permissions are sufficient.

**Q: Can I run multiple profiles simultaneously?**
A: Only one profile can be active per game instance. You can switch profiles at any time without restarting the game.

**Q: How do I report a bug?**
A: Open an issue on the repository's *Issues* page and include a description, steps to reproduce, and any relevant log files from the `Logs/` folder.

**Q: Is there a command‑line interface?**
A: Yes. The `HadesTrainer.exe` supports arguments such as `--profile <file>` and `--script <file>` for advanced automation scenarios.

**Q: Where are my saved profiles stored?**
A: By default, profiles are saved in the `Profiles/` directory inside the application folder. You can change this location in *Settings → Paths*.

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```