# Maintaining

## Set up to work on the code

```powershell
git clone https://github.com/Team217/egg-collector.git
cd egg-collector
pip install -r requirements.txt
python main.pyw
```

Running with `python` instead of `pythonw` keeps a console open, so
tracebacks print there. While you're testing, you can watch the app's log
with:

```powershell
Get-Content "$env:APPDATA\EggCollector\logsync.log" -Wait
```

There are no automated tests. To test against a robot, use a scratch
download folder so you don't mix test runs with real logs. **Leave delete
off.**

## Build the exe

```powershell
build.bat
```

This installs the requirements and PyInstaller, draws `egg.ico`, and builds
`dist\EggCollector.exe`: one file, no console window, with the egg icon.
Copy that file to the pit laptop. It doesn't need Python.

```{note}
In the first release `build.bat` imports `logsync.icons`, which no longer
exists. Change it to `eggcollector.icons` (see
[Troubleshooting](troubleshooting.md)).
```

## Common changes

**Add a log type.** Add its extension to the `extensions` default in
`eggcollector/config.py`, and to the hint text in `settings_ui.py`. Existing
installs keep their saved list, so tell people to add it in the settings
window too.

**Add a default robot folder.** Same idea: `remote_dirs` in `config.py`.

**Add a new setting.**

1. Add a field with a default to `Config` in `config.py`. Old
   `config.json` files still load because missing keys get the default.
2. Add a `tk.StringVar` or `tk.BooleanVar` to `self.vars` in
   `settings_ui.py`, a row in `_build()`, a line in `_load()`, and a value
   in the `replace(...)` call in `_save()`.
3. Read it in `sync.py` through `cfg`. The engine picks up the new config
   on its next loop.
4. Add it to [Settings reference](settings.md).

**Change an icon.** Edit `_draw()` in `icons.py`. Designs use a 0–64 grid,
and `p()` scales them.

## Updating these docs

These docs are Markdown in this repository's `docs/` folder. They're
published as the **Egg Collector** section of **Cluckipedia**
(cluck.thunderchickens.org), which lives in its own repository:
github.com/Team217/cluckipedia.

```mermaid
flowchart LR
    A["egg-collector repo<br/>docs/ (edit here)"] -- "copy" --> B["cluckipedia repo<br/>docs/source/egg-collector/"]
    B -- "push to main" --> C["Read the Docs builds<br/>cluck.thunderchickens.org"]
```

**Always edit here**, next to the code, then copy to Cluckipedia. Edits made
only in Cluckipedia get overwritten by the next copy.

Rules that come from Cluckipedia (Sphinx + MyST Markdown):

- A page only shows in the sidebar if it's in the `toctree` in
  `docs/index.md`.
- Special blocks use MyST syntax, e.g. a ```` ```{note} ```` fence.
  ```` ```mermaid ```` fences become diagrams.
- Link to pages (`[Settings](settings.md)`), not to headings inside them.

### Preview locally

```powershell
pip install -r docs/requirements.txt
python -m sphinx -b html docs docs/_build
start docs\_build\index.html
```

### Publish to Cluckipedia

With both repositories cloned side by side:

```powershell
robocopy egg-collector\docs cluckipedia\docs\source\egg-collector /MIR /XD _build
cd cluckipedia
git add docs/source/egg-collector
git commit -m "Update Egg Collector docs"
git push
```

`/MIR` makes the Cluckipedia copy match exactly, deleting pages you removed
here. The section is listed in Cluckipedia's `docs/source/index.rst` as
`egg-collector/index`. Read the Docs rebuilds the site a few minutes after
the push.
