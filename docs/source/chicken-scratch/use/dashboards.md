# Dashboards

The dashboards turn the scouting records into rankings, charts and match
previews. They update by themselves as matches are submitted or synced.

They run in two places, from the same code:

- **On a tablet:** open **Dashboards** from the home screen. A tablet shows
  whatever data it has, so sync first.
- **In a web browser** on the laptop, a Surface or any device on the same
  network, using the data in the companion app. See
  *Dashboards in a web browser* below. Only the
  browser version has the extras that come from the companion: pit scouting,
  team logos, official results and the scouting accuracy tools.

For where the data comes from and how it gets to each place, see the
[Data quick guide](data-guide.md).

## The starter dashboards

| Dashboard | What it's for |
|---|---|
| **Alliance Selection** | Team rankings, a draggable **pick list** (tap a team to mark it picked; picked teams are crossed out in the rankings), the top teams for one stat, and teams compared side by side. |
| **Team Profile** | One team: robot photo and pit scouting answers, logo, key numbers with their rank and trends. |
| **Team Compare** | Up to six teams head to head, match by match, on the stats you choose. |
| **Match Strategy** | Pick a match: red versus blue with each robot's averages and the alliance's expected fuel, plus the focus team's trend and comments. |
| **Team Deep Dive** | Everything about one team: key numbers, trends, climb breakdown, auton paths and comments. |
| **Auton Paths** | Every auton path one team drove, on the field, with replay. |
| **Scouting Coverage** | Which robots in which matches still have no data, so the head scout can spot gaps (a scout who missed a match, a tablet that didn't sync). |
| **Scouting Accuracy** | How the scouting compares with the official results (below). |
| **Drive Coach** | The **Strategy Board** whiteboard and the match preview for the focus match (below). |

![Alliance selection dashboard](../images/dashboards/Alliance_selection.png)

When a new version of the app adds a starter dashboard, it is added to your
dashboards by itself. Dashboards you made or changed are left alone.

## The toolbar

![The dashboards page](../images/tablet/dashboards.png)

| Control | What it does |
|---|---|
| Dashboard chips | Switch dashboard. |
| Event menu | Which event's data to show. Opens on the *current competition* from Settings. |
| **Team** | The *focus team*. Many tiles show this team, and it's highlighted everywhere. Tapping a team in a table also focuses it. |
| **Qual** | The *focus match* for match previews and the strategy board. Defaults to the next unplayed match. |
| **Fix Climbs · N Fixed** | Only when official results have been downloaded. How official results correct the scouting (below). |
| **Live · N records** / **Synced …** | How many records the dashboards are using. In the browser it also says when the data last came from the companion, or **Offline · data from …**. |
| **Edit** | Rearrange tiles (below). |
| **⋮** | New, rename, duplicate or delete a dashboard; add the starter dashboards back. |

## Editing a dashboard

Tap **Edit**:

- **Add a tile**: drag one from the panel on the left onto the board, or
  tap it.
- **Move**: press and hold a tile, then drag.
- **Resize**: drag the ↘ corner handle.
- **Settings** (⚙ on a tile): choose which stat it shows and how it's
  summarised (average, last 3, best, …).
- **Remove**: ✕ on the tile.

Tap **Done** when finished. Dashboards are saved **on that device only**
(on a tablet, or in that browser). They are not synced, so each device can
have its own.

## Tiles

| Tile | Shows |
|---|---|
| Team Rankings | Sortable table of every team for several stats. Picked teams are crossed out. |
| Pick List | Your alliance-selection order. Drag to reorder; tap to mark picked. |
| Top Teams | Bar chart of the best teams for one stat. |
| Match Preview | Red vs blue for the focus match. |
| Team Profile | Robot photo, logo, pit scouting answers and the focus team's key numbers. |
| Team Stat | One number for the focus team, with its rank. |
| Team Trend | The focus team match by match, one or more stats (for example auton and teleop fuel). |
| Compare Teams | Several teams side by side, with a stat picker. |
| Climb Breakdown | How often the focus team reached each climb level. |
| Auton Paths | The focus team's start positions and paths, with replay. |
| Comments | What scouts wrote about the focus team. |
| Scouting Coverage | Which robots still need data. |
| Scouting Accuracy | Scouting compared with the official results. |
| Strategy Board | The field, the focus match's robots to drag, and a pen to draw on. |

## Stats and how they're summarised

Each tile shows one or more **stats** (called *metrics* in the code), worked
out from every match a team played:

| Stat | Kind | Comes from |
|---|---|---|
| Total fuel | count | auton fuel + teleop fuel |
| Auton fuel, Teleop fuel | count | the fuel counters |
| Auton climb | yes/no | auton "Climbed?" |
| Climb level | level 0–3 | endgame climb level |
| Climbed (any level) | yes/no | climb level above 0 |
| Collected from outpost | yes/no | endgame switch |
| Driving rating | rating 1–3 | endgame stars |
| Played defense | yes/no | endgame switch |
| Defense rating (when played) | rating | only matches where it played defense |
| Was defended | yes/no | endgame switch |
| Broke down | yes/no (lower is better) | robot condition other than "working fine" |

…summarised as one of: **Average**, **Last 3 average**, **Median**,
**Best**, **Worst**, **Consistency** (standard deviation; lower means more
consistent), **Total**, or **% of matches** (for yes/no stats).

```{admonition} Expected fuel is a count, not points
:class: warning
The match preview adds up each robot's average *fuel count*. It isn't
a predicted score, because the stats don't know the point values.
```

## Official results and corrections

When the companion has downloaded the event's official results from The Blue
Alliance (**Data → Get Official Results**, or automatically every 10 minutes
while it's online), the browser dashboards can use them to fix what scouts
missed. The **Fix Climbs** menu in the toolbar picks how:

| Choice | What happens |
|---|---|
| **Scouted Only** | Exactly what the scouts entered. |
| **Fix Climbs** (default) | The official auton climb and endgame climb level replace the scouts' answers. |
| **Fix Climbs + Fuel** | Also scales each robot's fuel so its alliance adds up to the hub's official count. Only for alliances where all three robots were scouted. |

The scouts' own records are never changed in the database; the corrections
are worked out each time the dashboards load. The Team Profile shows
**N Values Fixed by Official Results** for the focus team.

```{admonition} Climbs given for a foul
:class: note
Referees can award a climb level when an opponent fouls a robot at the
tower, and the official data doesn't say which climbs were awarded. When
the field scored a higher climb than the scout saw *and* the other alliance
committed fouls, the climb is marked **Possibly Awarded by a Foul**. It
keeps the scout's answer until someone watches the video and decides (see
Climb Mismatches below).
```

## Scouting Accuracy

The **Scouting Accuracy** tile compares the raw scouting with the official
results. Pick a view with the chips at the top:

- **Over the Event**: share of the hub's fuel the scouts counted (auton and
  teleop), and how many climbs they got right, match by match.
- **Flagged Matches**: matches where the scouting is far from the official
  result. A match is flagged when an alliance's fuel is off by more than the
  limits picked at the top (by default 40% *and* 15 fuel) or a climb is wrong
  or still waiting for review. Each row shows each robot's fuel, why it was
  flagged and a **Watch** button for the match video. The Team Profile shows
  how many of a team's matches are flagged.
- **By Scout**: each scout's climbs right and the fuel counted on the
  alliances they scouted. Fuel is shared by the whole alliance (the field
  counts the hub, not each robot), so all three scouts on an alliance get
  the same fuel percentage.
- **Climb Mismatches**: every climb where the scout and the field disagree.
  ▶ opens the match video. The menu next to it saves **Scout Was Right**,
  **Official Was Right** or clears the decision. Decisions are saved in the
  companion, so every device sees them, and they decide which answer the
  dashboards use.
- **By Alliance**: every scouted alliance, scouted fuel next to the field's.

## Strategy Board

The **Strategy Board** (on the **Drive Coach** dashboard) is a whiteboard for
the drive coach:

- The **whole field**, blue on the left. **Flip** (the rotate button) puts
  red on the left for the red driver station.
- A **token for each robot** in the focus match (pick the match with
  **Qual** in the toolbar). Red and blue robots start by their own walls;
  drag them anywhere. Our team has a gold ring, and hovering a token shows
  the team's name.
- A **pen**: touch anywhere that isn't a robot and draw. Six colors and
  three sizes (the ≡ button). The **Eraser** removes any line you rub over.
- **Undo** steps back through lines *and* robot moves. **Clear Drawing**
  wipes the lines; **Robots Back to the Walls** resets the tokens.
- **Full Screen** shows just the board, handy on a phone or small tablet.

Each match keeps **its own board**, so a plan drawn in the pits is still
there in the queue. The last 15 match boards are kept, saved with the
dashboard on that device (they don't move between devices). With no match
picked it's a plain whiteboard.

## Dashboards in a web browser

While the companion app is open it serves the dashboards at
**http://localhost:8217**. The Sync tab's **Open dashboards** button opens
them. To open them without the companion window, double-click
`companion\open_dashboards.bat`. Details are in the [Companion app](companion-app.md) page; in short:

- **Live:** the page checks for new data every 15 seconds.
- **Offline:** once opened on the laptop, the page keeps a copy of itself
  and the data, so it still opens with the companion closed (marked
  **Offline**). In Edge or Chrome, **Install app** in the address bar gives
  it its own window.
- **Other devices:** tick **Let other devices on this network open them**
  on the companion's Sync tab, then open the address it shows. Other
  devices get the live view only (no offline copy).
- **Layouts** made in a browser are kept in that browser.

## Dark mode

Charts switch to colours chosen for dark backgrounds:

![Alliance selection in dark mode](../images/dashboards/Alliance_selection_dark.png)

To add a stat or a tile type, see
[Add a metric or dashboard tile](../maintain/add-metric-or-tile.md).
