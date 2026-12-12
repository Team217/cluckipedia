# Egg Collector

**Egg Collector** is a small Windows tray app that pulls log files off the
robot automatically. Plug the laptop into the robot (USB, Ethernet or radio)
and it finds the robot, downloads every new log, and sorts them into folders
by date. You don't have to remember to grab the logs after a match.

*The robot comes home to the coop, we collect the eggs.*

```{rubric} Table of contents
```

```{toctree}
:maxdepth: 1

quick-start
using
how-it-works
code-tour
settings
maintaining
troubleshooting
```

## The tray egg at a glance

| Egg | Tooltip | Meaning |
|---|---|---|
| Black | Coop empty | No robot connected |
| Blue ↓ | Gathering eggs | Downloading logs |
| Green ✓ | All eggs in the basket | Connected; every log is downloaded |
| Red, cracked | Cracked egg! | Something went wrong. Hover or open the window to see why |

## What it collects

| Log type | File | Written by |
|---|---|---|
| WPILib DataLog | `.wpilog` | WPILib, AdvantageKit |
| REV log | `.revlog` | REV StatusLogger |
| CTRE log | `.hoot` | CTRE Phoenix 6 |

Logs land in `Documents\FRC Logs\YYYY-MM-DD\` on the laptop.

## Where to start

- **Just want the logs?** [Quick start](quick-start.md), then
  [Using Egg Collector](using.md).
- **Wondering why a log hasn't shown up yet?** Read
  [How it works](how-it-works.md). The short answer: the newest log is still
  being written while robot code runs.
- **Changing the code?** [Code tour](code-tour.md), then
  [Maintaining](maintaining.md).
- **Something's wrong?** [Troubleshooting](troubleshooting.md).

## What's in the project

| Part | What it is |
|---|---|
| `eggcollector/` | The app: tray icon, settings window and download engine. Python |
| `main.pyw` | Starts the app without a console window |
| `build.bat` | Builds a standalone `EggCollector.exe` |
| `docs/` | These docs, in Markdown |

It's about 1,000 lines of Python, small enough to read in an afternoon.
