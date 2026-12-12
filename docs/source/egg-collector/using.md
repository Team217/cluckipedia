# Using Egg Collector

## The tray menu

Right-click the egg:

| Item | What it does |
|---|---|
| **Open** | Opens the settings and activity window. Double-clicking the egg does the same |
| **Sync now** | Checks the robot right away instead of waiting for the next scan |
| **Open log folder** | Opens the download folder in Explorer (the robot logs, not the app's own log) |
| **Quit** | Stops downloading and removes the egg |

Closing the settings window only hides it. The app keeps running in the tray
until you choose **Quit**.

## The settings window

The bold line at the top is the current status, the same text as the tray
tooltip. For example:

- `Gathering eggs 3/7 (41.2/96.0 MB) from 172.29.0.1`
- `All eggs in the basket - 10.2.17.2 (1 still being written)`
- `Cracked egg! Authentication failed.`

The **Activity** box at the bottom shows the last 500 lines of the app's log:
robot found or lost, each file downloaded, each error.

### Fields

| Field | What to put in it |
|---|---|
| **Team number** | Your team number. Used to work out the robot's address when *Robot addresses* is blank |
| **Download folder** | Where logs go. **Browse…** picks a folder |
| **Robot addresses** | Leave blank for the usual addresses (below). Otherwise a comma-separated list of `host` or `host:port` |
| **Username / Password** | The robot's SSH login. Systemcore default: `systemcore` / `systemcore` |
| **Robot log folders** | Folders on the robot to search, comma-separated. Subfolders are searched too, up to 3 levels deep |
| **File types** | Extensions to grab, comma-separated. The dot is optional and case doesn't matter. `*` grabs everything |
| **Concurrent downloads** | How many files download at once, 1–16. Default 4 |

With *Robot addresses* blank, team 217 checks:

- `10.2.17.2`: the robot over the radio or an Ethernet cable
- `172.29.0.1`: Systemcore over USB

For team 1234 the first address would be `10.12.34.2`.

### Checkboxes

**Wait for logs to finish being written before downloading** (on by default)

Robot code keeps the current log file open and growing for as long as it
runs. With this on, Egg Collector only downloads a log once it has stopped
changing. In practice you get the latest match's log when robot code
restarts or the robot is power-cycled. The status line says how many logs
are still being written.

Turn it off if you need the log *now*, for example to look at a problem in
the pits without restarting code. Growing logs are then downloaded right
away and topped up about every 15 seconds. Only the new bytes are fetched
each time.

**Delete logs from robot after a verified download** (off by default)

Frees space on the robot. When you tick it and click **Save**, you're asked
to confirm. A file is only deleted when **all** of these are true:

- it was downloaded,
- it hasn't changed on the robot since,
- the copy on the laptop is the right size, and
- it isn't still being written.

**Start with Windows**

Adds Egg Collector to your Windows sign-in startup list, so it's always
watching for the robot.

## Where the logs go

```text
Documents\FRC Logs\
├── .logsync_manifest.json      ← what's been downloaded (don't edit)
├── 2026-03-14\
│   ├── FRC_20260314_153012_MIQ_Q12.wpilog
│   └── some-subfolder\         ← subfolders on the robot are kept
│       └── REV_20260314_153012.revlog
└── 2026-03-15\
    └── ...
```

- The date folder comes from the file's time on the robot. If the robot's
  clock was never set (it reads as before 2020), the file goes under today's
  date instead.
- Downloaded files keep the robot's timestamp, so Explorer's *Date modified*
  matches when the log was written.
- Half-downloaded files end in `.part`. They're renamed only once the size
  checks out, so an unplugged cable never leaves a short log that looks
  complete.

## What gets downloaded again

Egg Collector keeps a list of what it has downloaded in
`.logsync_manifest.json`, inside the download folder.

- A file is downloaded again only if its **size or time changes** on the
  robot.
- **Deleting your copy on the laptop does not bring it back.** To force a
  re-download, see [Troubleshooting](troubleshooting.md).
- If you pick a new download folder, it gets its own list, so everything on
  the robot is downloaded again into the new folder.

## At an event

1. Turn on **Start with Windows** on the pit laptop once.
2. After each match, plug in the robot as usual. The egg goes blue while it
   downloads the previous logs.
3. The current match log arrives once robot code restarts. If you need it
   sooner, untick **Wait for logs to finish being written**.
4. Green egg = you have everything. Unplug whenever.
