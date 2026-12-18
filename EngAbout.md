# PYAI – Local Artificial Intelligence System

**Pyai** is a lightweight, 100% offline terminal assistant written in pure Python (zero external dependencies). It features an embedded **SQLite database (`a.ai`)**, a safe mathematical expression parser (`ast`), isolated project workspaces, and a built-in Wikipedia knowledge package manager.

---

## Project Structure

* `ai.py` – Main entry point, interactive menu, and command-line interface (CLI) flag parser.
* `silnik.py` – Core engine handling SQLite queries, scientific math calculations, natural question parsing, and word-by-word translation.
* `wiki_manager.py` – Knowledge package installer that downloads and unpacks official Wikimedia dumps (`.xml.bz2`) directly into `a.ai`.
* `a.ai` – Local SQLite database storing encyclopedia articles, logic riddles, and the bilingual dictionary.
* `about.md` / `EngAbout.md` – Project documentation files (Bilingual and English).

---

## Command-Line Flags (CLI)

| Command | Description |
| :--- | :--- |
| `python ai.py` | Launches the main interactive menu of the Pyai system. |
| `python ai.py -freebox` | Starts Freebox chat mode to query the `a.ai` knowledge base and teach new facts. |
| `python ai.py -freebox -eng` | Starts Freebox chat mode with word-by-word English translation enabled (`word / eng`). |
| `python ai.py -sandbox "<name>"` | Creates and opens an isolated workspace environment with the specified name. |
| `python ai.py wiki -install -pl` | Downloads and installs the Polish Wikipedia dump into `a.ai`. |
| `python ai.py wiki -install -en` | Downloads and installs the English Wikipedia dump into `a.ai`. |
| `python ai.py wiki -install -<lang>` | Downloads and installs any Wikipedia language edition (e.g., `-de`, `-es`, `-fr`, `-it`). |
| `python ai.py wiki -install -all` | Batch-downloads and installs the core language pack (`pl, en, de, es, fr, it, uk, ru`). |

---

## In-Mode Commands

### Freebox Mode (`-freebox`)
* `-eng` – Toggles live word-by-word English translation (`word / eng`) on or off.
* `slowo` – Prompts you to manually add a new bilingual dictionary entry (`PL -> EN`) into `a.ai`.
* `exit` – Exits Freebox mode and returns to the main menu or terminal.

### Sandbox Mode (`-sandbox`)
* `historia` – Displays all commands and notes recorded during the current session.
* `zapisz` – Exports the current session logs to `sandbox_<name>.txt` inside the project directory.
* `exit` – Closes the Sandbox environment.

### Math Module
* **Supported operators & functions:** `+`, `-`, `*`, `/`, `**` (powers), `sqrt(x)` (square root), `sin(x)`, `cos(x)`, `silnia(x)` (factorial), constants `pi` and `e`, plus automatic conversion to simplified fractions.
* `wroc` / `exit` – Exits the calculator and returns to the main menu.

---

## Quick Start

1. Navigate to the project directory:
   ```bat
   E:
   cd \Users\user\Prosource\AI
   ```
2. Run the assistant:
   ```bat
   python ai.py
   ```
