# AGENTS.md — Contributor & AI Agent Guide

This file provides architectural context, conventions, and operational instructions for AI coding agents (such as Pi) working on this `xonshrc` repository.

---

## Architecture & Framework

This configuration is executed by **xonsh** (Python-powered shell) using **prompt_toolkit** (`$SHELL_TYPE = 'prompt_toolkit'`) in Vi editing mode (`$VI_MODE = True`).

### 1. Keybinding Registration Pattern
All interactive keybindings must be registered inside the `@events.on_ptk_create` lifecycle event:

```python
@events.on_ptk_create
def custom_keybinding(bindings, **kw):
    # Register bindings here
```

### 2. Prompt-Toolkit Filters
Always use the appropriate filter from `prompt_toolkit.filters`:
* `vi_navigation_mode`: Active **only** in Vi Normal / Command mode.
* `vi_insert_mode`: Active **only** in Vi Insert mode.
* `vi_mode`: Active in both Normal and Insert mode.
* Custom `@Condition`: Define for context-dependent activations (e.g. `suggestion_available()`).

### 3. Sequential Key Bindings
Multi-key sequences are declared as separate string arguments:
```python
@bindings.add('g', 'l', filter=vi_navigation_mode)
def _handler(ev) -> None:
    ...
```

### 4. Overriding Shell Defaults
When overriding keys that xonsh or prompt_toolkit already bind (such as `c-z` or `Escape`), pass `eager=True`:
```python
@bindings.add('c-z', eager=True)
```

---

## Important Patterns

### A. Terminal Clearance
Do **not** invoke external subprocesses (e.g., `subprocess.run(['clear'])` or `cls`) to clear the terminal screen from keybindings. Instead, use:
```python
ev.app.renderer.clear()
```
* Works consistently on Linux, macOS, and Windows 11.
* Erases the viewport and repositions the cursor to (0, 0).
* Does not discard uncommitted user input on the prompt line.

### B. Outputting from Keybindings
If you need to print text to the terminal from inside a keybinding (such as a status message or warning), wrap it with `run_in_terminal` to avoid breaking prompt_toolkit's cursor tracking:
```python
from prompt_toolkit.application.run_in_terminal import run_in_terminal

run_in_terminal(lambda: print("Message to user"))
```

### C. Preserving Prompt Input Across Subprocesses
When temporarily navigating away from the prompt (e.g. running `fg` on `Ctrl-Z`), save the current buffer and cursor position into `$XONSH_PROMPT_NEXT_CMD` before calling `buf.validate_and_handle()`:
```python
buf = ev.current_buffer
if buf.text.strip():
    text = buf.text
    pos = buf.cursor_position
    $XONSH_PROMPT_NEXT_CMD = text[:pos] + "<cursor>" + text[pos:]
```
Xonsh's prompt loop automatically consumes this variable, extracts `<cursor>`, and restores both the text and cursor position when returning to the prompt.

### D. Job Control Lifecycle
Import job utilities with backwards-compatibility fallbacks:
```python
try:
    from xonsh.procs.jobs import _clear_dead_jobs, get_tasks
except ImportError:
    from xonsh.jobs import _clear_dead_jobs, get_tasks
```
* Always call `_clear_dead_jobs()` before inspecting `get_tasks()` to prune exited processes.
* `tasks` is a `collections.deque` of job IDs (`int`). Use `tasks.rotate(-1)` to cycle through them in round-robin order.

---

## Validation & Verification

Before finalizing any changes to `xonshrc`, execute the xonsh compiler to verify that the file parses and compiles without syntax errors:

```bash
python -c "from xonsh.main import setup; setup(); from xonsh.built_ins import XSH; XSH.execer.compile(open('xonshrc', 'r', encoding='utf-8').read(), mode='exec', glbs=XSH.ctx, locs=XSH.ctx); print('Syntax OK!')"
```

If the command prints `Syntax OK!`, the file is syntactically sound.
