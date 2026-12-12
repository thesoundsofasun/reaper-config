# Interface and Workspace Customization

## Layouts and Visual Positioning (Main Window & Mixer)

Use the **Options** menu or right-click the specific panels to apply these visual tweaks:

- Mixer: Master Track Show on the right side of the mixer: **On**
- Mixer: Show multiple rows of tracks when size permits: **Off**
- Options: Show FX inserts in TCP (when size permits): **On**
- Options: Show sends in TCP (when size permits): **On**
- Options: Show all takes (when room): **Off** *(Disable this option)*

### Docking Positions in REAPER
| Window Type | Window/Toolbar | Docking Position |
| --- | --- | --- |
| **Standard Windows** | Media Explorer | `Right of main window` |
| --- | Mixer | `Bottom of main window` |
| **Toolbars** | Toolbar 1 | `Top of main window` |
| **Transport Bar** | --- | `Top of main window` (Center transport controls) |
| **MIDI Editor** | Piano Roll | `Bottom of main window` |

## Themes & Theme Adjuster
*   **Default Theme:**
*    **Options → Themes → Theme Adjuster / Color Controls**. 
     - Color Controls
       - Shadows: **-15**
       - Tint: **35°**
*   **Reapertips Theme:**
*   **Installation steps:**
     - Download [Reapertips Theme](https://reapertips.com/products/reapertips-theme) and [AEHAZE Theme Tweaks](https://github.com/thesoundsofasun/reaper-config/blob/main/REAPER/ColorThemes/AEHAZE%20Theme%20Tweaks.zip)
     - Extract `Reapertips Theme.ReaperThemeZip` theme archive
     - Drop files from `AEHAZE Theme Tweaks.zip` into extracted folder 
     - Execute `run.sh` script inside of extracted Reapertips Theme folder
     - Select newly created `AEHAZE folder` and `AEHAZE.ReaperTheme` file and compress them into `AEHAZE.zip` archive
     - Rename `AEHAZE.zip` archive to `AEHAZE.ReaperThemeZip` and place in `REAPER/ColorThemes` directory
     - Download matching `[libSwell-user.colortheme](https://github.com/thesoundsofasun/reaper-config/blob/main/REAPER/libSwell-user.colortheme)` and drop it in REAPER folder

*    **Options → Themes → Theme Adjuster / Color Controls**. 
     - Color Controls
       - Shadows: **-15**

*    **Actions → Script: Default_7.0_theme_adjuster.lua**.
     - TCP-PANEL COLORS
       - TCP: Show FX list on the side: **On**
       - TCP: FX column limit: **1**
       - TCP: Send column limit: **1**
     - TCP-FX,PARAMETERS & SENDS
       - TCP: Separate sends list: **On**
       - TCP: Move FX/IO buttons to the side
       - TCP: FX width: **75**
       - TCP: Send width: **75**
     - TCP-BEHAVIOUR AND SIZES
       - TCP: Show folder label indicator: **On**
        
*   **[Neptune VI Theme](https://forums.cockos.com/showthread.php?t=265896):**
*    **Options → Themes → Theme Adjuster / Color Controls**. 
     - Color Controls
       - Shadows: **-15**
---

## Customize menus/toolbars

Open **Options → Customize menus/toolbars**. Select the target toolbar from the dropdown. 


## Main

- **Remove** following entries:

| Change | Toolbar Entries | Action | Icon |
| --- | --- | --- | --- |
| Remove | New Project | File: New Project | `toolbar_new.png` |
| Remove | Open Project | File: New Project | `toolbar_new.png` |
| Remove | Save Project | File: Save Project | `toolbar_save.png` |
| Remove | Undo | Edit: Undo | `toolbar_undo.png` |
| Remove | Redo | Edit: Redo| `toolbar_redo.png` |
| Remove | Marquee selection | Mouse Modifiers: Toggle arrange view override mouse modifiers A | `toolbar_marquee_cursor_selection.png` and `toolbar_marquee_cursor_selection_off.png` |
| Remove | Razor editing | Mouse Modifiers: Toggle arrange view override mouse modifiers B | `toolbar_razor_off.png` |

- **Add** and **Leave** following entries:

| Order Position | Change | Toolbar Entries | Action | Icon |
| --- | --- | --- | --- | --- |
| **1** | **Add** | Toolbar: Open/close toolbar 1 | Toolbar: Open/close toolbar 1 | `RTH_Tab_Top.png` |
| **2** | **Add** | -------- | -------- |  |
| **3** | *Leave* | Project settings... | File: Project settings... | `toolbar_projprop.png` |
| **4** | *Leave* | Enable metronome | Options: Toggle metronome | `toolbar_metronone.png` and `toolbar_metronone_off.png` |
| **5** | *Leave* | Enable auto-crossfade | Options: Auto-crossfade media items when editing | `toolbar_xfade.png` and `toolbar_xfade_off.png`|
| **6** | *Leave* | Enable item grouping and track media/razor edit grouping | Options: Toggle item grouping and tack media/razor edit grouping | `toolbar_group.png` |
| **7** | *Leave* | Toggle ripple editing | Options: Toggle ripple editing on/off | `toolbar_ripple.png` and `toolbar_ripple_off.png` |
| **8** | *Leave* | Show arrange view grid | Options: Toggle grid lines | `toolbar_grid.png` and `toolbar_grid_off.png` |
| **9** | *Leave* | Enable snapping | Options: Toggle snapping | `toolbar_snap.png` and `toolbar_snap_off.png` |
| **10** | *Leave* | Enable locking | Options: Toggle locking | `toolbar_lock.png` and `toolbar_lock_off.png` |
| **11** | *Leave* | Move envelope points with media items | Options: Move envelope points with media items | `toolbar_envitem.png` and `toolbar_envitem_off.png` |
| **12** | **Add** | -------- | -------- |  |
| **13** | **Add** | Envelope: Toggle show all active envelopes for all tracks | Envelope: Toggle show all active envelopes for all tracks (MIDI CC relative/mousewheel) | `toolbar_envelope_show.png` |
| **14** | **Add** | Script: mpl_LearnEditor.lua | Script: mpl_LearnEditor.lua | `toolbar_knob_parameter_visible_show.png` |
| **15** | **Add** | Script: mpl_ModulationEditor.lua | Script: mpl_ModulationEditor.lua | `RTH_Shape_Sine.png` |
| **16** | **Add** | Script: Sexan_ParaNormal_FX_Router.lua | Script: Sexan_ParaNormal_FX_Router.lua | `toolbar_window_tab_routing_matrix.png` |
| **17** | **Add** | -------- | -------- |  |
| **18** | **Add** | RKES: Toggle Virtual MIDI Keyboard | RKES: Toggle Virtual MIDI Keyboard | `toolbar_misc_keyboard.png` |

## Floating toolbar 1 (Toolbar 1)
| Order Position | Change | Toolbar Entries | Action | Icon |
| --- | --- | --- | --- | --- |
| **1** | **Add** | Script: BirdBird_Item Modifiers.lua | Script: BirdBird_Item Modifiers.lua | `toolbar_item_selected_cut_scissors.png` |
| **2** | **Add** | Item: Quantize item positions to grid... | Item: Quantize item positions to grid... | `toolbar_quant.png` and `toolbar_quant_off.png` |
| **3** | **Add** | Duplicate | Script: acendan_reaperblog_Duplicate items or tracks depending on focus and time selection.lua |  **Text double-wide icon: `Duplicate`** |
| **4** | **Add** | Reverse | Item properties: Toggle take reverse |  **Text double-wide icon: `Reverse`** |
| **5** | **Add** | Glue | Item: Glue items, ignoring time selection |  **Text double-wide icon: `Glue`** |
| **6** | **Add** | -------- | -------- |  |
| **7** | **Add** | /2 | Stretch selected media items by x0.5.lua | **Text icon: `/2`** |
| **8** | **Add** | 2x | Script: Stretch selected media items by x2.lua | **Text icon: `x2`**|
| **9** | **Add** | -------- | -------- |  |
| **10** | **Add** | Calculate transient guides | Options: Toggle snapping | |
| **11** | **Add** | Clear transient guides | Options: Toggle locking | |

## MIDI piano roll toolbar
| Order Position | Change | Toolbar Entries | Action | Icon |
| --- | --- | --- | --- | --- |
| **1** | **Add** | Options: Preview notes when inserting or editing | Options: Preview notes when inserting or editing | `toolbar_misc_phones.png` |
| **2** | *Leave* | Save (.mid source only) | File: Save file (MIDI file mode only) or project (in-project MIDI mode) | `toolbar_save.png` |
| **3** | *Leave* | Revert (.mid source only) | File: Revert file (MIDI file mode only) | `toolbar_revert.png` |
| **4** | *Leave* | Piano roll | Mode: Piano Roll | `toolbar_midi_mode_piano_roll.png` |
| **5** | *Leave* | Named notes | Mode: Named Notes (Drum Map) | `toolbar_midi_mode_named_notes.png` |
| **6** | *Leave* | Even list | Mode: Event List | `toolbar_midi_mode_event_list.png` |
| **7** | *Leave* | Musical notation | Mode: Notation | `toolbar_treble_clef_note.png` |
| **8** | *Leave* | Rectangular notes (normal mode) | View: Show events as rectangles (normal mode) | `toolbar_midi_events_mode_normal_rectangle.png` |
| **9** | *Leave* | Triangular notes (drum mode) | View: Show events as triangles (drum mode) | `toolbar_midi_events_mode_drum_triangle.png` |
| **10** | *Leave* | Diamond notes (drum mode) | View: Show events as diamonds (drum mode) | `toolbar_midi_events_mode_drum_diamond.png` |
| **11** | *Leave* | Filter | Filter: Enable/disable event filter and show/hide filter window... | `toolbar_filter.png` and `toolbar_filter_off.png` |
| **12** | *Leave* | Track List | Contents: Show/hide track list | `toolbar_midi_tracksel_off.png` |
| **13** | *Leave* | CC Selection follows note selection | Options: CC selection follows note selection | `toolbar_envitem.png` and `toolbar_envitem_off.png` |
| **14** | *Leave* | Show grid | View: Toggle grid | `toolbar_grid.png` |
| **15** | *Leave* | Snap to grid | View: Toggle snap to grid | `toolbar_snap.png` and `toolbar_snap_off.png` |
| **16** | *Leave* | Step sequencing: use all MIDI inputs for step recording | - | `toolbar_midi_step.png` |
| **17** | **Add** | View: Zoom to content | View: Zoom to content | `toolbar_midi_zoom.png` |
| **18** | **Add** | -------- | -------- |  |
| **19** | *Leave* | Quantize | Quantize... | `toolbar_quant.png` and `toolbar_quant_off.png` |
| **20** | **Add** | Duplicate | Edit: Duplicate events within time selection | **Text double-wide icon: `Duplicate`** |
| **21** | **Add** | Humanize | Humanize notes... | **Text double-wide icon: `Humanize`** |
| **22** | **Add** | Generate | Script: RobU - MIDI Ex Machina.lua | **Text double-wide icon: `Generate`** |
| **23** | **Add** | Legato | Set note ends to start of next note (legato) | **Text double-wide icon: `Legato`** |
| **24** | **Add** | /2 | Script: mpl_Stretch selected MIDI notes positions by x0.5.lua | **Text icon: `/2`** |
| **25** | **Add** | x2 | Script: mpl_Stretch selected MIDI notes positions by x2.lua | **Text icon: `/2`** |
| **26** | **Add** | -------- | -------- |  |
| **27** | *Leave* | Dock editor | Options: Toggle window docking | `toolbar_dock.png` and `toolbar_dock_off.png` |
