# Troubleshooting

Start with the **Activity** box in the settings window. Its last lines
almost always say what went wrong. For more history, open
`%APPDATA%\EggCollector\logsync.log`.

## The egg stays black

Egg Collector can't reach the robot on port 22.

- Check you're actually connected: can the Driver Station see the robot?
- On USB, Systemcore should be at `172.29.0.1`. On radio or Ethernet it's
  `10.TE.AM.2`. Try `ping` from a terminal.
- Wrong **Team number**? With *Robot addresses* blank, the team number
  decides the address.
- If you filled in *Robot addresses*, the defaults are **no longer** tried.
  Add them back, or clear the field.
- A firewall or VPN on the laptop can block it.

## The egg is red

Hover over it for the message, or open the window.

| Message contains | Likely cause | Fix |
|---|---|---|
| `Authentication failed` | Wrong username or password | Fix them in settings |
| `timed out` / `Connection reset` | Cable pulled or radio dropped mid-scan | Nothing; it retries every 3 s |
| `N file(s) failed; first: … size mismatch` | The connection dropped during a download | Nothing; the `.part` file is thrown away and retried |
| `Permission denied` (on the laptop) | Can't write the download folder | Pick another folder |
| `No space left` | Laptop disk full | Free some space |

A red egg goes back to blue or green by itself once a scan succeeds.

## The newest log never arrives

That's **Wait for logs to finish being written** doing its job. The robot
is still writing that log. The status says `(1 still being written)`. You'll
get it when robot code restarts or the robot is power-cycled, or untick the
setting to get it now. See [How it works](how-it-works.md).

## A log I deleted on the laptop won't come back

By design, only changes **on the robot** trigger a re-download. To get one
file again:

1. Quit Egg Collector.
2. Open `.logsync_manifest.json` in the download folder.
3. Delete that file's entry (from its `"/home/…"` line to its closing `}`),
   keeping the JSON valid.
4. Start Egg Collector.

Deleting the whole manifest re-downloads **everything** still on the robot.
Files that are already there are overwritten with identical copies.

## The settings window won't open

Check the hidden tray icons (the **^** arrow) for the egg. If Task Manager
shows `EggCollector.exe` or `pythonw.exe` but there's no egg, end the task
and start it again.

## Known issues

**`main.pyw` and `build.bat` still use the old package name.** The first
release says `logsync` where it should say `eggcollector`, so running from
source fails with `ModuleNotFoundError: No module named 'logsync'`. Fix:

- `main.pyw`: `from eggcollector.app import main`
- `build.bat`: `from eggcollector.icons import write_ico`

**Same file name in two log folders.** Files are stored by date folder plus
their path *inside* the log folder. If `/home/systemcore/logs/x.wpilog` and
`/u/logs/x.wpilog` share a date, the second download overwrites the first.
Real WPILib, REV and CTRE log names include a timestamp, so this is
unlikely.

**The password is stored as plain text** in `config.json`. Fine for the
default Systemcore login. Don't reuse a password that matters.

**The robot's identity isn't checked.** Egg Collector doesn't verify SSH
host keys, so anything answering at the robot's address gets the login.
That's normal on a robot network, but it's why you shouldn't point it at
other machines.

**Windows only.** Start-with-Windows, the single-copy check and *Open log
folder* use Windows features. The download code itself is portable.
