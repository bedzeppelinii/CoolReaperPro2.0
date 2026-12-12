# CoolReaperPro2.0

*Licensed to Peter Quistgard*

A Cool Edit Pro 2.1 look for REAPER 7: two themes, one for **Multitrack View** and one for **Edit View**, plus the
small scripts that switch between them and bring back a few Cool Edit habits (zero-crossing selection edges, Esc to
unselect, a record check, and a quick menu of effects named the Cool Edit way).

Needs **REAPER 7**. Tested with REAPER 7.85 on Windows and Linux. The setup takes every path from REAPER itself, so it
is meant to work on macOS too, but it has not been tried there yet.

## What it is not

- **Not a Stream Deck setup.** Nothing here talks to a Stream Deck or any other controller.
- **No hardware routing.** It does not touch your audio device, inputs, outputs or sample rate.
- **No routing template.** It does not create sends, buses or FX chains. The one template it ships is a plain
  32-track starter, used only if you pick it (see below); your default new-project template is not changed.
- **No shortcuts are imposed.** Your keymap (reaper-kb.ini) and your toolbars (reaper-menu.ini) are left as they are.
- **The settings it changes:** it switches the theme, and makes sure the theme's **Windows-colors override** is on
  ("Theme overrides normal Windows colors" in the Theme Tweaker; without it REAPER draws its plain grey window colours
  instead of the theme's). If your reaper.ini still has an old `[color theme]` entry with that flag off, the setup first
  keeps a dated copy (`reaper.ini.before-coolreaperpro-<date>`), then changes only that one number.

## Install (about two minutes)

1. Unzip `CoolReaperPro2.0.zip` anywhere, for example your Downloads folder. Keep the `CoolReaperPro2.0` folder whole
   (the setup needs the `payload` folder that sits beside it).
2. In REAPER: **Actions > Show action list > New action > Load ReaScript**, pick
   `CoolReaperPro2.0/CoolReaperPro2.0_Setup.lua`, then click **Run** (or double-click it in the list).
3. The setup shows what it will copy and asks before it starts. Click **Yes**.
4. It copies everything into your REAPER resource folder, switches to the Multitrack theme, checks the Windows-colors
   override and says **You're set up**.

It will not run while REAPER is recording. If you already have a file with the same name and different contents
(an icon called `play.png`, say), your copy is kept beside the new one as `play.png.before-coolreaperpro`.

**Where did it put things?** In REAPER's resource folder: **Options > Show REAPER resource path in explorer/finder**.

| Folder | What lands there |
|---|---|
| `ColorThemes` | `CoolEdit21-R7-Multitrack.ReaperThemeZip`, `CoolEdit21-R7-EditView.ReaperThemeZip` |
| `Scripts/CoolEdit21` | the view switch, layouts, selection and zero-crossing helpers, the Outside the Garden menu, the record check, the arm watcher (`cep_*.lua`) |
| `Scripts` | `CoolEdit21_QuickMenu.lua`, `CoolEdit21_TrackColors.lua`, `quickmenu_inc/tools.lua` |
| `Data/toolbar_icons` | 26 Win2000-style toolbar icons |
| `MenuSets` | `CoolEdit21-Transport.ReaperMenu`, `CoolEdit21-Edit.ReaperMenu` (toolbars, ready to import) |
| `ProjectTemplates` | `CoolReaperPro2.0 Starter.RPP` (the 32-track starter template; used only if you pick it) |

The setup writes the list of what it copied to `Scripts/CoolEdit21/CoolReaperPro2.0-installed.txt`.

**Manual install, if you prefer.** Copy the contents of `payload/` into your resource folder, keeping the folder
structure. Then pick `CoolEdit21-R7-Multitrack` in **Options > Themes**.

## After the setup: put the actions where your hands are

REAPER only lists a script as an action once you load it. That is your choice, so the setup leaves it to you.

1. **Actions > Show action list > New action > Load ReaScript.** In `Scripts/CoolEdit21` you can select several files
   at once. Load every `cep_*.lua` except `cep_lib.lua` and `cep_gate.lua`, which are libraries the others use.
   Also load `Scripts/CoolEdit21_QuickMenu.lua`.
2. Give them keys in the same window (**Shortcuts for selected action > Add**). Cool Edit's keys are a good start:

| Action (script) | Cool Edit key |
|---|---|
| Toggle Multitrack View / Edit View (`cep_view_toggle.lua`) | **F12** |
| Unselect, cursor to start (`cep_escape.lua`) | Esc |
| Record with a check (`cep_record_guard.lua`) | Ctrl+Space |
| Zero cross in / out (`cep_zc_in.lua`, `cep_zc_out.lua`) | Shift+I / Shift+O |
| Quick Menu (`CoolEdit21_QuickMenu.lua`) | any key or a toolbar button |

3. **Toolbars:** right-click a toolbar > **Customize toolbars**, choose the toolbar you want to fill (a floating
   toolbar you are not using, for example), then **Import** and pick `MenuSets/CoolEdit21-Transport.ReaperMenu` or
   `CoolEdit21-Edit.ReaperMenu`. Importing replaces that one toolbar's buttons, so pick an empty one.

## Edit View (F12)

Cool Edit had two views of the same session. Here they are two themes and one switch:

- **Multitrack View** is the theme the setup turns on: the whole session, green blocks on the Cool Edit layout.
- Both themes print **Licensed to Peter Quistgard** in the transport bar, right under the play-state text
  ("[Stopped]"), the way Cool Edit always showed its licensee. It is part of the theme (no script) and is drawn at any
  window width where REAPER shows the play state; the transport is a little taller to make room for it.
- **Edit View**: run **Toggle Multitrack View / Edit View** (`cep_view_toggle.lua`, F12 once you bind it). It loads the
  Edit View theme and fills the screen with the **selected track** at full height, like Cool Edit's one-waveform view.
  Select a track first, or the height step is skipped. Press it again to go back. Each view remembers whether the mixer
  and transport were showing when you left it, and puts them back.
- `cep_layout_multitrack.lua` and `cep_layout_editview.lua` go straight to one view instead of toggling.

It is a view switch, not a mode: every REAPER action works the same in both views.

## Starter template (optional)

**File > Project templates > CoolReaperPro2.0 Starter** opens a new project with 32 empty, unarmed tracks, the way
Cool Edit's multitrack opened with tracks waiting to be armed. Scroll through them, arm the ones you need. It carries no
other settings, so your own project defaults still apply. If you want every new project to start this way, set it as
the new-project template in **Options > Preferences > Project**; the setup does not do that for you.

**Outside the Garden** (`cep_garden_gate.lua`): one menu of REAPER's own tools that Cool Edit never had (spectral
edits, stretch markers, automation lanes, take comping, the routing grid, the render queue, and more), each labelled
plainly. Load it as an action (step 1 above) and give it a key or a toolbar button.

## The other scripts

- **Quick Menu** (`CoolEdit21_QuickMenu.lua`): Cool Edit's effect menus (Amplitude, Delay Effects, Filters, Noise
  Reduction, Special, Time/Pitch), each holding REAPER's own matching effect (ReaComp, ReaDelay, ReaEQ, ReaFIR…).
  Picking one inserts it on the selected block. It only uses the effects that come with REAPER.
- **Arm watcher** (`cep_arm_watcher.lua`): run once to start, again to stop. While it runs, the blocks on an armed
  track turn Cool Edit's red-brown, and get their own color back when you disarm.
- **Track colors** (`CoolEdit21_TrackColors.lua`): paints every track in Cool Edit's muted block colors.

## Optional: Space = Play/Stop

Space already does this in a stock REAPER. If yours has been changed, you can set it back in the Actions list
(search **Transport: Play/stop**, Add, press Space). If you prefer editing the file, close REAPER, back up
`reaper-kb.ini`, add this line at the end and reopen REAPER:

```
KEY 1 32 40044 0
```

## Uninstall

1. **Options > Themes**: pick another theme (for example Default 7).
2. Delete the files listed in `Scripts/CoolEdit21/CoolReaperPro2.0-installed.txt`, then that list itself and the
   `Scripts/CoolEdit21` folder. That covers the two `ColorThemes/CoolEdit21-R7-*.ReaperThemeZip` files, the scripts,
   the 26 icons, the two `MenuSets` files and `ProjectTemplates/CoolReaperPro2.0 Starter.RPP`.
3. If you loaded scripts into the Actions list, remove them there (select > Remove), or leave them: they just stop
   working.
4. Any `*.before-coolreaperpro` file is your own earlier copy. Rename it back if you want it. That includes a dated
   `reaper.ini.before-coolreaperpro-<date>` if the setup had to turn on the Windows-colors flag in an old reaper.ini
   entry (put it back only with REAPER closed).

## Credits and license

Author: bedzeppelinii

Licensed to: Peter Quistgard

**License, short version** (the full terms are in `LICENSE.txt`):

- **The scripts, icons, toolbars, starter template and setup:** free for personal use. Use them, tweak them, share
  them with friends. Don't sell them or bundle them into something you sell. Anything you make *with* them is
  yours: your music, mixes and records, commercial or not. No royalties, and no credit required. Provided as-is,
  with no warranty.
- **The two themes** are derived from REAPER's Default 7 theme (Copyright Cockos Inc) and stay under its license,
  the LGPL v2 or later (see the header of each theme's `rtconfig.txt` and `LICENSE-LGPL-2.1.txt`). The terms above
  do not limit your LGPL rights to those two files.

Not affiliated with or endorsed by Cockos (REAPER), or by Syntrillium Software or Adobe (Cool Edit Pro).
