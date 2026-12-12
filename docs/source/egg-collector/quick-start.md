# Quick start

## Option A: the standalone exe (no Python needed)

1. Get `EggCollector.exe` from whoever builds it, or build it yourself (see
   [Maintaining](maintaining.md)).
2. Double-click it. Nothing opens; a **black egg** appears in the system tray
   (bottom right, maybe under the **^** arrow).
3. Connect to the robot. Within a few seconds the egg turns **blue**, then
   **green**.
4. Right-click the egg → **Open log folder** to see the logs.

## Option B: run from source

You need Python 3.10 or newer (the code uses `str | None` type hints).

```powershell
git clone https://github.com/Team217/egg-collector.git
cd egg-collector
pip install -r requirements.txt
pythonw main.pyw
```

`pythonw` runs it with no console window. Use `python main.pyw` instead if
you want to see crashes printed in the terminal.

```{warning}
In the first release, `main.pyw` still says `from logsync.app import main`,
which fails because the package is now called `eggcollector`. See
[Troubleshooting](troubleshooting.md) for the one-line fix.
```

## First-time setup

Double-click the egg to open the settings window. The defaults are already
set for Team 217 and Systemcore. Check these three:

| Setting | Default | Change it if… |
|---|---|---|
| Team number | `217` | You're not Team 217 |
| Download folder | `Documents\FRC Logs` | You want the logs somewhere else |
| Start with Windows | off | You want it running all the time (recommended on the pit laptop) |

Click **Save**. Saving also starts a sync straight away.

Every setting is explained in [Using Egg Collector](using.md).

## Only one copy runs at a time

If you start Egg Collector while it's already running, the second copy quits
silently. If you can't see the egg, check the hidden tray icons (the **^**
arrow) before starting it again.
