---
name: xonsh-config
description: Guidance, best practices, and recipes for extending, modifying, and testing xonsh shell configurations and prompt_toolkit keybindings. Use when adding features, aliases, or keybindings to xonshrc.
---

# Xonsh Configuration Skill

This skill provides operational patterns for developing and extending xonsh configuration files (`xonshrc`), specifically focused on `prompt_toolkit` interactions, Vi mode keybindings, and cross-platform compatibility across Linux, macOS, and Windows 11.

---

## 1. Keybinding Development Rules

All interactive keybindings must be hooked into the prompt creation event:

```python
@events.on_ptk_create
def custom_keybinding(bindings, **kw):
    ...
```

### Filters
Import filters from `prompt_toolkit.filters`:
* Use `filter=vi_navigation_mode` for Vi Normal mode.
* Use `filter=vi_insert_mode` for Vi Insert mode.
* Use `filter=vi_mode` for any Vi mode.
* Use `eager=True` when binding a key that is either a prefix of an existing binding or overrides a built-in shell key (e.g. `c-z`).

### Common Key Action Recipes

#### A. Clear Terminal Screen
```python
@bindings.add('g', 'l', filter=vi_navigation_mode)
def _clear_screen(ev) -> None:
    ev.app.renderer.clear()
```

#### B. Launch a Command or Subprocess
To run a command as if entered by the user:
```python
buf = ev.current_buffer
buf.text = 'command_name'
buf.validate_and_handle()
```

#### C. Edit In-Flight Buffer in Editor
```python
buf = ev.current_buffer
buf.tempfile_suffix = ".xsh"
# Set validate_and_handle=False to return to prompt after edit, or True to run immediately
buf.open_in_editor(validate_and_handle=False)
```

#### D. Safely Print Status Without Corrupting the Prompt
```python
from prompt_toolkit.application.run_in_terminal import run_in_terminal

run_in_terminal(lambda: print("Notice or status message"))
```

#### E. Preserve User Input Across Mode Switches
```python
buf = ev.current_buffer
if buf.text.strip():
    text = buf.text
    pos = buf.cursor_position
    $XONSH_PROMPT_NEXT_CMD = text[:pos] + "<cursor>" + text[pos:]
```

---

## 2. Background Job Management

Manage jobs safely using `xonsh.procs.jobs`:

```python
try:
    from xonsh.procs.jobs import _clear_dead_jobs, get_tasks
except ImportError:
    from xonsh.jobs import _clear_dead_jobs, get_tasks

# Always clean dead processes first
_clear_dead_jobs()
tasks = get_tasks() # collections.deque of job IDs
```

* To cycle through active jobs: `tasks.rotate(-1)`.
* To bring a job forward: `buf.text = f'fg {tasks[0]}'; buf.validate_and_handle()`.

---

## 3. Syntax Verification

Before completing tasks, always validate that `xonshrc` parses cleanly:

```bash
python -c "from xonsh.main import setup; setup(); from xonsh.built_ins import XSH; XSH.execer.compile(open('xonshrc', 'r', encoding='utf-8').read(), mode='exec', glbs=XSH.ctx, locs=XSH.ctx); print('Syntax OK!')"
```
