# Settings reference

## Files on the laptop

| File | What it is |
|---|---|
| `%APPDATA%\EggCollector\config.json` | Your settings |
| `%APPDATA%\EggCollector\logsync.log` | The app's own log. Rotates at 1 MB and keeps 2 old copies |
| `%APPDATA%\EggCollector\egg.ico` | Window icon, redrawn at every start |
| `<download folder>\.logsync_manifest.json` | What's been downloaded. See [How it works](how-it-works.md) |

Paste `%APPDATA%\EggCollector` into Explorer's address bar to get there.

## `config.json`

Everything in the settings window is stored here, plus two timings that
aren't in the window. To change those, quit Egg Collector, edit the file
and start it again. Unknown keys are ignored, and missing keys get their
default.

| Key | Default | Meaning |
|---|---|---|
| `team` | `217` | Team number, used for the default robot address |
| `hosts` | `[]` | Robot addresses (`"host"` or `"host:port"`). Empty = `10.TE.AM.2` and `172.29.0.1` |
| `username` | `"systemcore"` | SSH user |
| `password` | `"systemcore"` | SSH password, **stored as plain text**. Empty tries no-password login |
| `remote_dirs` | `["/home/systemcore/logs", "/u/logs"]` | Robot folders to search (plus 3 levels of subfolders) |
| `extensions` | `[".wpilog", ".revlog", ".hoot"]` | File types. `"*"` = every file |
| `download_dir` | `Documents\FRC Logs` | Where logs are saved |
| `concurrency` | `4` | Downloads at once (1–16) |
| `skip_active` | `true` | Wait for logs to finish being written |
| `delete_after_download` | `false` | Delete from the robot after a verified download |
| `start_with_windows` | `false` | Run at Windows sign-in |
| `poll_seconds` | `2.0` | *Not in the window.* How often to look for the robot while disconnected |
| `scan_seconds` | `3.0` | *Not in the window.* How often to re-scan while connected |

```{note}
Changing `start_with_windows` by hand in the file doesn't update Windows'
startup list. Use the checkbox in the settings window instead.
```

## Timings built into the code

These are constants at the top of `eggcollector/sync.py`.

| Constant | Value | Meaning |
|---|---|---|
| `PROBE_TIMEOUT` | 0.5 s | How long to wait for each address to answer |
| `CONNECT_TIMEOUT` | 5 s | SSH connect and login timeout |
| `FIRST_LOOK_SECONDS` | 1.5 s | Gap before the second look at newly seen files |
| `ACTIVE_REFRESH_SECONDS` | 15 s | How often a growing log is topped up (when not waiting) |
| `MAX_DEPTH` | 3 | Subfolder levels searched under each log folder |
| `CHUNK` | 1 MB | Read size while downloading |
| `SANE_EPOCH` | 1 Jan 2020 | Robot times earlier than this mean "clock not set" |
