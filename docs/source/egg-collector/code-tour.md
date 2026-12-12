# Code tour

A file-by-file guide to the code. Read [How it works](how-it-works.md) first;
this page says *where* each part of that lives.

```mermaid
flowchart TD
    M["main.pyw"] --> APP["app.py<br/>App"]
    APP --> CFG["config.py<br/>Config"]
    APP --> UI["settings_ui.py<br/>SettingsWindow"]
    APP --> ENG["sync.py<br/>SyncEngine"]
    APP --> ICO["icons.py<br/>icon_for()"]
    ENG --> CFG
    UI --> CFG
    ICO --> ENG
```

| File | Lines | Job |
|---|---|---|
| `main.pyw` | 4 | Entry point. Calls `main()` in `app.py` |
| `eggcollector/app.py` | ~150 | Wires the tray, the window and the engine together |
| `eggcollector/sync.py` | ~450 | Finding the robot and downloading. The core of the app |
| `eggcollector/settings_ui.py` | ~210 | The Tkinter settings and activity window |
| `eggcollector/config.py` | ~110 | Settings: defaults, load, save, Windows startup |
| `eggcollector/icons.py` | ~70 | Draws the egg icons with Pillow |

Libraries: **paramiko** (SSH/SFTP), **pystray** (tray icon), **Pillow**
(drawing icons). Tkinter comes with Python.

## `app.py`

- **`App.__init__`** migrates old settings, loads the config, creates a
  hidden Tk root window, the `SettingsWindow`, the `SyncEngine` and the tray
  icon with its menu.
- **`post(fn)` / `_drain()`** is the job queue from
  [How it works](how-it-works.md). Any thread can `post` a function, and
  `_drain` runs them on the Tk thread every 100 ms.
- **`_setup_logging()`** sends the `logsync` logger to two places: a rotating
  file (1 MB, 2 backups) and the window's Activity box through `_UIHandler`.
- **`_on_status(status)`** is called by the engine whenever the status
  changes. It swaps the tray icon, sets the tooltip (Windows caps it at 127
  characters) and updates the window.
- **`save_config(cfg)`** updates the startup entry if that box changed,
  saves, swaps in the new config and triggers a sync.
- **`already_running()`** creates a named Windows mutex,
  `Local\EggCollector`. If it already exists, another copy is running and
  `main()` returns.

The engine never holds a `Config` of its own. It calls `get_config()` at the
top of every loop, so saved settings apply on the next scan without a
restart.

## `sync.py`

Constants at the top are the timings in [How it works](how-it-works.md):
`PROBE_TIMEOUT`, `FIRST_LOOK_SECONDS`, `ACTIVE_REFRESH_SECONDS`, `MAX_DEPTH`
and others.

| Piece | What it does |
|---|---|
| `State` | The four egg states. Each value is its tooltip text |
| `Status` | Frozen snapshot of progress. `summary()` builds the tooltip text |
| `RemoteFile` | One file on the robot: full path, path relative to its log folder, size, time |
| `split_host()` | `"10.2.17.2:2222"` → `("10.2.17.2", 2222)`. Port defaults to 22 |
| `probe()` / `find_robot()` | Tries all addresses at once; returns the first that answers |
| `Connection` | One SSH transport plus SFTP channel. Uses large windows for speed, a 5 s keepalive and a 30 s read timeout. A blank password tries "no auth" first |
| `Manifest` | The download record. `is_current`, `resume_offset`, `safe_to_delete`, `record` |
| `date_folder()` | `YYYY-MM-DD` from the robot time, or today if the robot clock wasn't set |
| `SyncEngine` | The loop |

### `SyncEngine`, in reading order

1. **`_run()`**: the outer loop. Finds the robot, calls `_sync_pass`, turns
   any exception into a red egg, then sleeps.
2. **`_sync_pass()`**: one scan. Lists files, works out which are stable,
   picks what to download (`todo`), runs deletes, then calls
   `_download_all`.
3. **`_list_remote()`**: walks the log folders with `listdir_attr` and
   filters by extension.
4. **`_download_all()`**: a thread pool. Each thread lazily opens its own
   `Connection` (`threading.local`), and all of them are closed at the end.
5. **`_download_one()`**: picks the destination, decides between a fresh
   `.part` download and a tail top-up, copies in 1 MB chunks, checks the
   size and rolls back on any failure.
6. **`_set()`**: updates `Status` under a lock and calls `on_status` only if
   something changed. Byte progress uses `force=False`, which limits it to
   two updates a second.

`_sleep()` waits on a `threading.Event`. That's how `sync_now()` and
`stop()` wake the loop early.

## `settings_ui.py`

`SettingsWindow` builds its `Toplevel` the first time it's shown, and hides
it on close rather than destroying it. Status and log lines that arrive
while it's hidden are stored, and shown when it opens.

`_save()` checks the input (team 1–99999, concurrency 1–16, a download
folder is set), asks before turning on delete, then builds a new `Config`
with `dataclasses.replace`. That way, settings with no field in the window
(`poll_seconds`, `scan_seconds`) are kept.

## `config.py`

- **`Config`** is a dataclass of every setting with its default. See
  [Settings reference](settings.md).
- **`robot_hosts()`** turns the team number into `10.TE.AM.2` plus
  `172.29.0.1`, unless `hosts` is set.
- **`load()`** ignores keys it doesn't know, so an old or newer
  `config.json` still loads. Missing keys get defaults. **`save()`** writes
  to a temp file and renames it.
- **`migrate_old_install()`** handles the rename from *FRC Log Sync*. It
  copies `%APPDATA%\FRCLogSync\config.json` if there's no new one yet, and
  swaps the old startup entry for the new one.
- **`set_start_with_windows()`** writes or removes
  `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\EggCollector`.
  **`launch_command()`** is the exe path when built with PyInstaller, or
  `pythonw.exe "…\main.pyw"` when run from source.

## `icons.py`

The eggs are drawn in code, so there are no image files to ship. `_egg()`
makes an ellipse whose top is narrower than its bottom. `_draw()` paints a
light outline (so the black egg shows up on a dark taskbar), the colour, a
shine, and the arrow, tick or crack. It draws at 4× size and shrinks the
result for smooth edges. `icon_for()` caches one image per state.
`write_ico()` saves the green egg as a multi-size `.ico` for the exe and
window.
