# SekiroShadows‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-ea580c?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0369a1?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0d9488?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

> A lightweight, community‑maintained collection of in‑game modifications that enhance the experience of *Sekiro: Shadows Die Twice* without altering the core gameplay mechanics.

---

## Design Goals

The **SekiroShadows‑Cheats** project was born from a desire to provide players with a flexible, non‑intrusive way to tweak certain aspects of *Sekiro* while keeping the core experience intact. The following principles guide every contribution and release:

1. **Transparency** – All changes are openly documented. Users can see exactly what each tweak does and why it was implemented.
2. **Modularity** – Each cheat lives in its own module, enabling users to enable or disable them independently.
3. **Safety** – The tool uses the official *Sekiro* modding interface and respects the game's integrity, avoiding any form of corruption or permanent alteration.
4. **Performance‑Friendly** – Tweaks are optimized to run with minimal overhead, ensuring that frame rates remain stable even on mid‑range hardware.
5. **Community‑Driven** – Feedback is encouraged. New features and bug fixes are accepted via pull requests and community discussions.
6. **Documentation‑First** – Every module comes with a detailed README, usage guide, and, where applicable, a changelog.

---

## Project Layout Tree

```
SekiroShadows-Cheats/
├─ docs/
│ ├─ design.md
│ ├─ faq.md
│ └─ changelog.md
├─ src/
│ ├─ core/
│ │ ├─ engine.py # Core engine handling communication with the game
│ │ ├─ logger.py # Structured logging
│ │ └─ config.py # Global configuration loader
│ ├─ cheats/
│ │ ├─ health/
│ │ │ ├─ infinite_health.py
│ │ │ └─ regen_speed.py
│ │ ├─ combat/
│ │ │ ├─ damage_multiplier.py
│ │ │ └─ stealth_detection.py
│ │ └─ misc/
│ │ ├─ auto_repair.py
│ │ └─ camera_control.py
│ └─ ui/
│ ├─ cli.py # Command‑line interface for enabling/disabling cheats
│ └─ config_editor.py # Optional graphical config editor
├─ tests/
│ ├─ unit/
│ │ ├─ test_engine.py
│ │ └─ test_cheats.py
│ └─ integration/
│ └─ test_integration.py
├─ .gitignore
├─ requirements.txt
├─ LICENSE
└─ README.md
```

---

## How It Works

At its core, **SekiroShadows‑Cheats** is a lightweight daemon that runs alongside the game process. It hooks into the game's memory space using the officially supported *Sekiro* Modding API, allowing it to read and write specific values such as health, stamina, damage, and camera settings. The daemon operates in a read‑modify‑write loop, ensuring that values are continuously updated while the game is running.

### Core Engine

- **Memory Mapper** – Uses `ctypes` to safely map the game's memory into the Python process.
- **Event Bus** – Allows individual cheat modules to subscribe to game events (e.g., “PlayerDamaged”, “EnemySpawned”).
- **Safe Exit** – On termination, the daemon restores all altered values to their defaults, preventing unintended persistence.

### Cheat Modules

Each module follows a strict interface:

```python
class CheatBase:
    name: str
    description: str
    enabled: bool

    def activate(self) -> None:
        """Apply the cheat effect."""

    def deactivate(self) -> None:
        """Revert the cheat effect."""
```

Modules expose `activate()` and `deactivate()` methods, enabling the CLI to toggle them on demand. Because each cheat operates in isolation, enabling one does not interfere with another.

### User Interaction

- **Command‑Line Interface** – Users launch `python -m ui.cli` to list available cheats, enable them, and view logs.
- **Configuration File** – `config.yaml` stores global settings such as log level, default cheat states, and memory offsets (useful for future game patches).
- **Optional GUI** – For those who prefer a graphical editor, `ui/config_editor.py` provides a simple Tkinter‑based window that reads and writes `config.yaml`.

---

## Extending the Project

### Adding a New Cheat

1. **Create a Module**
 Add a new Python file under `src/cheats/`. For example, `src/cheats/health/regen_speed.py`.

2. **Implement the Interface**
   ```python
 from core.engine import CheatBase, memory

 class RegenSpeedCheat(CheatBase):
       name = "Regeneration Speed Boost"
       description = "Increases the player's health regeneration rate."

       def activate(self):
           memory.write_float('player.regen_speed', 2.5)

       def deactivate(self):
           memory.write_float('player.regen_speed', 1.0)
   ```

3. **Register the Cheat**
 Add the class to `src/cheats/__init__.py` so that the CLI discovers it.

4. **Document**
 Write a brief description in the module’s docstring and, if needed, add a section in `docs/design.md` explaining the memory offset used.

5. **Test**
 Write unit tests in `tests/unit/test_regen_speed.py` to verify that `activate()` and `deactivate()` perform the expected memory writes.

6. **Commit**
 Submit a pull request. The CI pipeline will run the test suite and linting before merging.

### Contributing Guidelines

- Use **PEP‑8** compliant code.
- Keep changes focused; avoid mixing unrelated features in a single PR.
- Include tests for new functionality.
- Update `CHANGELOG.md` with a concise description of the feature.

---

## Frequently Asked Questions

| Question | Answer |
|----------|--------|
| **How do I start the cheat daemon?** | Run `python -m ui.cli` from the project root. The CLI will detect the running *Sekiro* process and attach automatically. |
| **Will my save files be corrupted?** | No. All changes are performed in memory only. When the daemon exits, the original values are restored. |
| **Can I use this with the Steam version?** | Yes. The tool relies on the game's memory layout, which is consistent across platform builds. |
| **Is it safe to use on a shared system?** | The daemon runs with the same privileges as the user, and no write operations occur on disk. |
| **How can I disable a cheat after enabling it?** | Use the CLI: `disable <cheat_name>`. Alternatively, edit `config.yaml` and restart the daemon. |
| **Will future game patches break the cheats?** | Some cheats reference memory addresses that may shift. If a patch breaks a cheat, submit an issue or pull request with the updated offset. |
| **Can I use this with mods that change the game's binaries?** | The daemon works best with the vanilla game. Binary‑modifying tools may interfere with memory offsets. |

---

## License

**SekiroShadows‑Cheats** is distributed under the MIT License. See the `LICENSE` file for full terms.

---

## Acknowledgements

- **Sekiro Modding Community** – For providing the API and documentation that made this project possible.
- **Open Source Contributors** – For the tools and libraries that underpin the engine (e.g., `ctypes`, `PyYAML`).
- **Gamers** – For the feedback that continually shapes the project.

---

*Enjoy a smoother, more personalized playthrough of *Sekiro: Shadows Die Twice* with confidence that your experience remains authentic and stable.*