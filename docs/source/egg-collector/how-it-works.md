# How it works

Egg Collector is one loop running in the background: look for the robot,
list its logs, download what's new, wait a moment, repeat.

## The main loop

```mermaid
flowchart TD
    A["Try every robot address at once<br/>(0.5 s each)"] -->|none answer| B["Black egg<br/>wait 2 s"]
    B --> A
    A -->|first that answers| C["Connect over SSH/SFTP<br/>list log folders"]
    C --> D{"Anything new<br/>that's finished<br/>being written?"}
    D -->|no| E["Green egg<br/>wait 3 s"]
    D -->|yes| F["Blue egg<br/>download, 4 at a time"]
    F -->|no wait| A
    E --> A
    C -->|error| G["Red egg<br/>wait 3 s, try again"]
    G --> A
```

- **Finding the robot.** It opens a plain TCP connection to port 22 (SSH) on
  every address at the same time. If more than one answers, the first in the
  list wins.
- **Listing logs.** It searches each robot log folder and up to 3 levels of
  subfolders for files with a matching extension. Empty files are skipped. A
  folder that doesn't exist (say, no USB stick in the robot) is skipped
  quietly.
- **After downloading** it scans again straight away, so the egg turns green
  without waiting.
- **Sync now** and **Save** cut the current wait short.

## "Finished being written"

A log that's still growing can't be told apart from a finished one just by
looking at it once. So Egg Collector compares each scan with the previous
one: a file is **stable** if its size and time haven't changed since then.

When it first connects, it has no previous scan. So if it sees files it
hasn't downloaded, it takes a second look 1.5 seconds later rather than
making you wait a whole scan.

```mermaid
flowchart LR
    S["File not downloaded yet<br/>(or changed since)"] --> Q{"Same size and time<br/>as last scan?"}
    Q -->|yes: stable| DL["Download it"]
    Q -->|no: still growing| W{"Wait for logs<br/>setting"}
    W -->|on| Skip["Skip for now<br/>(counted as 'still being written')"]
    W -->|off| T["Download now, then<br/>top up every 15 s"]
```

## Downloading safely

Each file is downloaded like this:

1. It's written to `name.part`, never straight to `name`.
2. Exactly the size seen in the listing is read, even if the file has grown
   since. That gives a consistent snapshot of a growing log.
3. The size on disk is checked. If it's wrong, the `.part` file is deleted
   and the error shows as a red egg.
4. `name.part` is renamed to `name`, and the file's time is set to the
   robot's.
5. The file is added to the manifest (below).

Each download thread opens its **own** SSH connection, because one
connection would be a bottleneck. With 4 concurrent downloads there are 5
connections: one for listing and four for downloading.

If some files fail, the rest still finish. Then the egg goes red with
`N file(s) failed; first: …`, and the next scan tries the failed ones again.

### Topping up growing logs

With **Wait for logs to finish being written** off, a growing log is
downloaded more than once. Logs are append-only: new data is only ever added
to the end. So when the copy on the laptop matches what the manifest says
was downloaded last time, only the new bytes are fetched. They're added to
the end of the existing file. If that fails, the file is cut back to its
previous good size.

## The manifest

`.logsync_manifest.json` in the download folder records every download,
keyed by its path on the robot:

```json
{
 "/home/systemcore/logs/FRC_20260314_153012.wpilog": {
  "size": 48213990,
  "mtime": 1773502212,
  "local": "C:\\Users\\you\\Documents\\FRC Logs\\2026-03-14\\FRC_20260314_153012.wpilog"
 }
}
```

A file on the robot counts as downloaded when its size and time match its
entry. A log keeps its `local` path even if it's downloaded again on a
later day, so a growing log doesn't get split across two date folders.

The manifest is saved after every file, using write-to-temp-then-rename, so
a crash can't leave it half-written.

## Deleting from the robot

With **Delete logs from robot after a verified download** on, deletes
happen in two places:

- right after a file downloads, if the file was stable, and
- on every scan, for any stable file whose manifest entry matches **and**
  whose laptop copy is the right size.

A failed delete is logged as a warning. It doesn't turn the egg red.

## Threads

```mermaid
flowchart LR
    subgraph Main thread
        TK["Tk window loop<br/>runs queued jobs every 100 ms"]
    end
    subgraph Background
        TRAY["Tray icon<br/>(pystray)"]
        SYNC["Sync loop"]
        DL["Download threads<br/>(1–16)"]
    end
    TRAY -- "menu clicks" --> Q[("Job queue")]
    SYNC -- "status + log lines" --> Q
    Q --> TK
    SYNC --> DL
    SYNC -- "icon + tooltip" --> TRAY
```

Tkinter windows may only be touched from the main thread. So everything else
puts small jobs on a queue, and the main thread runs them ten times a
second. Byte-count updates during a download are limited to two a second,
so the tooltip doesn't flicker.
