# xonshrc — Vi-Powered Cross-Platform xonsh Configuration

A refined, high-productivity configuration for the [xonsh shell](https://xon.sh/) leveraging `prompt_toolkit` and Vi modal editing. Built to work consistently across **Linux**, **macOS**, and **Windows 11**.

---

## Key Features & Keybindings

### 1. Vi Normal Mode Shortcuts

| Keybinding | Mode | Action | Description |
|---|---|---|---|
| `g` then `l` | Vi Normal | **Clear Screen** | Clears the terminal screen and redraws prompt at row 0, col 0 without losing typed text. Cross-platform. |
| `g` then `v` | Vi Normal | **Open Vim** | Launches `vim` immediately on empty line; runs `vim <args>` if arguments/filenames are typed. |
| `g` then `a` | Vi Normal | **Edit in Editor** | Opens the current command-line buffer in Vim via a temporary `.xsh` file. On `:wq`, populates the prompt. |
| `v` | Vi Normal | **Visual Selection** | Native prompt_toolkit visual character/block selection mode. |
| `Ctrl-X Ctrl-E` | Any Mode | **Native Edit & Run** | Standard readline/xonsh editor hook. |

### 2. Intelligent Background Job Control (`Ctrl-Z`)

When at the interactive shell prompt, pressing **`Ctrl-Z`** acts as a smart job switcher:

* **No Background Jobs:** Displays `"No jobs in the background"` cleanly above the prompt without executing a command or clearing the buffer.
* **One Background Job:** Brings that job to the foreground (equivalent to `fg`).
* **Multiple Background Jobs:** Iterates through active jobs in round-robin order on subsequent `Ctrl-Z` presses:
  $$\text{Job 1} \longrightarrow \text{Job 2} \longrightarrow \text{Job 3} \longrightarrow \text{Job 1} \dots$$
* **Buffer & Cursor Preservation:** If you are in the middle of typing a command and press `Ctrl-Z` to foreground a job, your partial input and exact cursor position are preserved using `$XONSH_PROMPT_NEXT_CMD` and restored when you return to the prompt.

### 3. Auto-Suggestions & Editing Enhancements

* **`Ctrl-F` (Vi Insert Mode):** Partially accepts the current autosuggestion by word or path segment (`/`, `.`, or whitespace).
* **`Ctrl-W` (`unix-word-rubout`):** Custom word deletion regex matching path boundaries (`/`, `.`) and whitespace instead of only whitespace.

### 4. Xontribs Loaded

* `abbrevs`: Expandable command abbreviations.
* `kitty`: Terminal integration features for Kitty.
* `prompt_vi_mode`: Visual indicator for current Vi mode (INSERT / NORMAL).
* `sh`: Source POSIX shell environment scripts (`dash`, `bash`, `sh`).

---

## Cross-Platform Compatibility

Tested and designed for seamless operation on:
* **Linux** (Ubuntu, Debian, Fedora, Arch)
* **macOS** (Darwin, paths configured for Homebrew/MacPorts)
* **Windows 11** (Windows Terminal, conhost, Scoop, native xonsh aliases like `clear` -> `cls`)

---

## Installation

Link or copy `xonshrc` to your platform's xonsh configuration path:

### Linux / macOS
```bash
ln -sf "$(pwd)/xonshrc" ~/.xonshrc
# or
mkdir -p ~/.config/xonsh && ln -sf "$(pwd)/xonshrc" ~/.config/xonsh/rc.xsh
```

### Windows (PowerShell)
```powershell
New-Item -ItemType SymbolicLink -Path "$HOME\.xonshrc" -Target "$((Get-Location).Path)\xonshrc" -Force
```

---

## Syntax Validation

To verify that the file compiles cleanly in xonsh:

```bash
python -c "from xonsh.main import setup; setup(); from xonsh.built_ins import XSH; XSH.execer.compile(open('xonshrc', 'r', encoding='utf-8').read(), mode='exec', glbs=XSH.ctx, locs=XSH.ctx); print('Syntax OK!')"
```
