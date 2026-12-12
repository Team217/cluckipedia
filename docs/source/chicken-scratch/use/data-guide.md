# Data quick guide

Where scouting data comes from, where it needs to go, and how each piece
gets pulled in. Keep this open the first few times; after that the
[Match day checklist](match-day.md) is enough.

## The one-minute version

```mermaid
flowchart LR
    S["6 scouting tablets"] -->|"Bluetooth Sync<br/>(or QR codes)"| M["Master tablet"]
    M -->|"Desktop Link<br/>(TCP or LoRa)"| C["Companion app<br/>on the laptop<br/>scouting.db"]
    P["Pit scouting<br/>Google Form + photos"] -->|"Import Pit Scouting…"| C
    T["The Blue Alliance"] -->|"schedules, official results,<br/>logos"| C
    J["Old seasons<br/>Raw_JSON folders"] -->|"Import legacy JSON…"| C
    C -->|"Send to tablets<br/>(roster, schedule, stations)"| M
    C -->|"http://laptop:8217"| B["Dashboards in a browser<br/>laptop · Surface · phone"]
    M --> D["Dashboards on a tablet"]
```

- **Scouts → master tablet → laptop.** Match data only ever flows one way
  up this chain. Each step only sends what the next one doesn't have yet,
  so syncing often is cheap.
- **The laptop is the long-term home.** Everything ends up in the companion
  app's database, `C:\Users\<you>\ChickenScratch\scouting.db`. Back it up
  after every event.
- **Extras go straight to the laptop:** pit scouting, official results,
  logos and old seasons are loaded on the laptop and only show in the
  **browser dashboards**, not on the tablets.

## Where things live

| What | Where | How it gets there |
|---|---|---|
| Match scouting records | Each tablet's database, then the master's, then the laptop's `scouting.db` | Bluetooth Sync, then Desktop Link |
| Backup copy of each record on a tablet | `Android/data/com.example.chicken_scratch/files/<event>/` | Written by the app every time a scout swipes or submits |
| Match schedules on a tablet | `…/files/MatchSchedules/<event>.json` | Pushed from the laptop, or **Get Matches** on a tablet with internet |
| Roster, events, stations | Laptop (**Admin** tab), then tablets | **Send to tablets**, then each tablet's Bluetooth Sync |
| Pit scouting answers and photos | Laptop, table `pit_records` | **Data → Import Pit Scouting…** |
| Official results, match videos, logos | Laptop, tables `official_matches`, `team_logos` | **Data → Get Official Results**, and every 10 minutes automatically |
| Climb review decisions | Laptop, table `climb_reviews` | Saved from the browser dashboards |
| Old seasons | The team's `ScoutingData` archive, then laptop | **Data → Import legacy JSON…** |
| Dashboard layouts and strategy boards | Each tablet or browser, separately | Saved as you edit; never synced |

The team archive folder is laid out by year and event. Keep new events in
the same shape so the imports can find everything:

```text
ScoutingData/
└── 2026_Data/
    └── States/                                   ← one folder per event
        ├── Raw_JSON/                             ← tablet files (2026micmp1_Match14_8352.json …)
        ├── 2026 TC Scouting Data States.xlsx     ← event spreadsheet, with the pit form's answers
        └── Pit Scouting (States) (File responses)/
            └── Robot Photo (File responses)/     ← the form's robot photos
```

```{admonition} The archive has students' names in it
:class: warning
Scouting records include who scouted them. Keep the `ScoutingData` folders
and their zips out of git (the project's `.gitignore` already skips
`2026_Data-*` folders) and share them only inside the team.
```

## Before the event: set up and push

1. Start the companion: double-click `companion\run_companion.bat`.
2. **Admin → Team & settings**: team number, season and **current event**.
   The Blue Alliance key can stay empty: the app then uses the tablet app's
   built-in key.
3. **Admin → Events & schedules**: **Get team's events from TBA**, pick the
   event, **Download schedule from TBA**. Tick it so it's sent to tablets.
4. **Admin → Scouts**: check the roster. **Admin → Tablets**: give each
   tablet its station (they appear after their first sync).
5. Connect to the master tablet (top bar: TCP or LoRa) and press **Send to
   tablets**.
6. On each scouting tablet: **Bluetooth Sync → Connect & Sync** once, so it
   gets the roster, schedule and station from the master.

## During the event: sync the scouting

| Step | Where | What to press |
|---|---|---|
| Scouts → master | Master tablet: **Bluetooth Sync → Start Hosting** and leave it. Each scouting tablet: **Bluetooth Sync → Connect & Sync**. | While connected, each submitted match syncs by itself. |
| No Bluetooth? | Scout shows the QR code on **Submit**; master uses **Sync With Workers** to scan it. | One QR code per match. |
| Master → laptop | Companion **Sync** tab: **Sync now**, or tick **Sync automatically**. Tablet side: **Desktop Link** (TCP: **Start listening**). | TCP takes seconds; LoRa a few minutes for the first sync. |
| Official results | Companion **Data → Get Official Results**. | Also runs every 10 minutes while the laptop is online. |
| Check for gaps | **Scouting Coverage** dashboard. | Shows robots with no data in played matches. |

Nothing is lost if a tablet drops off: it catches up the next time it
connects.

## Pit scouting: import it on the laptop

Pit scouting is done with the team's Google Form, not the tablets.

1. In Google Sheets, open the event spreadsheet and **File → Download →
   Microsoft Excel (.xlsx)**. The pit form's answers must be on a sheet
   named like **Pit Scouting (States)**.
2. In Google Drive, download the form's **Robot Photo (File responses)**
   folder (Drive zips it; unzip it).
3. Put both in the event's folder, next to its `Raw_JSON` folder, as shown
   above. The `Raw_JSON` file names tell the import which event it is.
4. Companion **Data → Import Pit Scouting…**, and pick the event's folder
   (or the whole `2026_Data` folder to import every event).
5. Check the list it shows. Photos named after a team (`1025 - Impi
   Warriors.jpg`) are matched by name; others are matched to the form sent
   up to 20 minutes after the photo was taken. Photos it can't place are
   left out rather than guessed.

The answers and photo then show on the **Team Profile** dashboard. Importing
again later (with more teams) is safe: each team keeps its latest answers.

## Old seasons: import the archive

Companion **Data → Import legacy JSON…**, pick the `ScoutingData` folder (or
one year or one event). It lists each event found and how many records are
new. Records already in the database are kept unless you tick **Replace**,
and running it twice adds nothing.

## Look at the data

- **On a tablet:** **Dashboards** on the home screen. Shows that tablet's
  data, so sync first. Best for the master tablet in the stands.
- **In a browser:** companion **Sync** tab → **Open dashboards**, or go to
  **http://localhost:8217**. Or double-click `companion\open_dashboards.bat`
  to open them without the companion window. This is the only place with pit scouting,
  logos, official results, Scouting Accuracy and the climb review.
  - To use it on a Surface or phone, tick **Let other devices on this
    network open them** and open the address it shows on that device.
  - It refreshes by itself every 15 seconds.
  - On the laptop it keeps working offline with the last data it saw.
- **As a spreadsheet:** companion **Data → Export CSV…**.

## After the event

1. Final sync: scouting tablets → master → laptop.
2. **Data → Get Official Results** one last time, and review the **Climb
   Mismatches** and **Flagged Matches** on the Scouting Accuracy dashboard.
3. Copy `C:\Users\<you>\ChickenScratch\scouting.db` somewhere safe.
4. Copy each tablet's event folder (`Android/data/com.example.chicken_scratch/files/<event>/`)
   into the archive as `ScoutingData/<year>_Data/<event>/Raw_JSON/`, and add
   the pit scouting spreadsheet and photos next to it.

## When something's missing

| Symptom | Likely cause | Fix |
|---|---|---|
| A scout's matches aren't on the laptop | That tablet hasn't synced to the master | **Bluetooth Sync → Connect & Sync** on it, then **Sync now** on the laptop |
| Tablets don't have the schedule | Schedule not pushed, or not on TBA yet | **Download schedule**, **Send to tablets**, then sync each tablet |
| No **Fix Climbs** menu or Scouting Accuracy is empty | No official results yet | **Data → Get Official Results** (needs internet) |
| No photo or answers on Team Profile | Pit scouting not imported for that event | **Import Pit Scouting…** with the right event folder |
| Browser dashboards say they need building | The web build isn't in `companion/dashboard_web` | Run `tool\build_dashboard.bat` from the `chicken_scratch` folder |
| Browser shows **Offline** | The companion isn't running, or the device lost the network | Start the companion / reconnect; it updates within 15 seconds |
| Strategy board or layout missing on another device | Those are saved per device | Draw it on the device the drive coach uses |

More in [Troubleshooting](../maintain/troubleshooting.md).
