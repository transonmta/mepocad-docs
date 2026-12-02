# Hướng dẫn sử dụng MepoCAD / User guide

> Bản Markdown của trang hướng dẫn công khai <https://mepocad.com/huong-dan> (áp dụng cho MepoCAD 3.2.4 trở lên). Nội dung bên dưới là bản tiếng Anh của trang; trên website có thể đổi sang tiếng Việt và nhiều ngôn ngữ khác. Hướng dẫn hình ảnh tiếng Việt: <https://mepocad.com/huong-dan-hinh-anh>.
>
> This is a Markdown copy of the public guide at <https://mepocad.com/huong-dan>. It applies to MepoCAD 3.2.4 and later.

**Learn MepoCAD** — fourteen short chapters, each with a real step-by-step example, from your first line to printing a full sheet set.

## Getting started

MepoCAD is a 2D drafting program for architects: a ribbon across the top, a type-anywhere command line at the bottom, and the same command names and keyboard shortcuts long-time CAD users already have in their fingers. If you've never opened a CAD program before, that's fine too — every command in this guide is spelled out one click at a time.

The first time you open `MepoCAD.exe` you'll see five regions. Learning where they are is most of what "learning the interface" means:

- **Ribbon** (top) — tabs like Home, Insert, Annotate, Architecture. Each tab is a shelf of buttons grouped by what they do.
- **Canvas** (middle) — your drawing. Scroll to zoom, hold the middle mouse button to pan.
- **Project Navigator** (left dock) — the floors and sheets of the current project.
- **Object Library** (right dock) — searchable symbols you drag onto the canvas.
- **Command line** (bottom) — type a command name, press Enter, then answer whatever it asks for.

Every single tool on the ribbon can also be typed. That is not a coincidence — it's the whole design: click while you're learning where things live, type once your hands know the commands. Nothing in this guide requires the mouse and nothing requires the keyboard; use whichever you reach for first.

![MepoCAD main window with the Home ribbon tab open, a two-storey sample house on the canvas, Project Navigator on the left and Object Library on the right](images/shot_00_home.png)

1. Ribbon tabs — one click switches the whole toolbar
2. Draw group — Line, Polyline, Circle, Arc, Rectangle, Polygon
3. Modify group — Move, Copy, Rotate, Mirror, Trim, Fillet, Stretch, Scale, Array
4. Project Navigator — floors, constructs and sheets
5. Object Library dock — search and drag symbols onto the canvas
6. Command history — every command you type is echoed here
7. Status bar — grid, snap, language and active floor

**Try it — step by step**

1. Click inside the command line at the bottom (or just start typing — MepoCAD focuses it automatically) and type `LINE`, then press `Enter`.
2. The prompt now reads "Specify start point". Click anywhere on the canvas.
3. The prompt changes to "Specify next point". Click a second point — a line appears between the two clicks.
4. Press `Enter` (or `Space` — both confirm a step in MepoCAD, just like in traditional CAD software) to stop adding points and finish the command.

> **Tip.** **Muscle memory that carries over:** Enter and Space both confirm the current step, Esc cancels the command you're in, and pressing Enter on an empty command line repeats the last command you ran. If you've used any other CAD program, your habits already work here.

## Basic drawing

The Draw group on the Home tab holds the six shapes everything else in MepoCAD is built from: Line, Polyline, Circle, Arc, Rectangle and Polygon. Each has a one- or two-letter shortcut you can type instead of clicking — exactly the shortcuts long-time CAD users already know: `L`, `PL`, `C`, `A`, `REC`, `POL`.

![Close-up of the Draw group on the Home ribbon tab: Line, Polyline, Circle, Arc, Rectangle, Polygon](images/shot_01_draw_zoom.png)

The Draw group, close up

### Typing an exact size instead of clicking by eye

Clicking is fine for a rough sketch, but real drawings need exact numbers. Any point prompt also accepts typed coordinates:

- `1500,900` — an **absolute** point, measured from the drawing's origin (0,0).
- `@4200,0` — a **relative** point: 4200mm to the right and 0mm up/down from the *last point you placed*. This is the one you'll use most.

**Try it — step by step**

1. Type `LINE` and press `Enter`.
2. At "Specify start point", type `0,0` and press `Enter`.
3. At "Specify next point", type `@4200,0` and press `Enter` — a perfectly horizontal 4200mm line appears, starting exactly at the origin.
4. Press `Enter` again to finish (or keep typing more relative points to keep the polyline-like chain of lines going).

All distances in MepoCAD are millimetres unless a command says otherwise — another detail that matches long-standing CAD convention, so drawings exchanged with other software line up without a unit conversion step.

## Editing objects

The Modify group sits right next to Draw for a reason: almost nothing gets drawn once and left alone. Move, Copy, Rotate, Mirror, Trim, Fillet, Stretch, Scale and Array cover the everyday reshaping work, and every one of them follows the same rhythm: **select something, say what to do to it, then answer a couple of short questions.**

![Close-up of the Modify group on the Home ribbon tab: Move, Copy, Rotate, Mirror, Trim, Fillet, Stretch, Scale, Array](images/shot_02_modify_zoom.png)

The Modify group, close up

### Two ways to select — before or during

You can click one or more objects first and then run a command, or run the command first and let it ask you to "Select objects". Either order works for almost every Modify command.

**Try it — step by step**

1. Click an object on the canvas to select it (it highlights).
2. Type `COPY` (or `CO`) and press `Enter`.
3. At "Specify base point", click anywhere — this is just a handle, it doesn't have to be on the object.
4. At "Specify second point", type `@1000,0` and press `Enter` — a copy appears 1000mm to the right. Keep clicking or typing more points to drop more copies; press `Enter` on an empty line to stop.

**Try it — step by step**

1. Type `TRIM` and press `Enter`.
2. Press `Enter` again with nothing selected — this tells MepoCAD "use every visible object as a possible cutting edge", the fast option most people reach for.
3. Click the short leftover piece of a line that pokes past a crossing line — it disappears, trimmed exactly back to the intersection.

> **Tip.** **Undo is per-command, not per-click.** A whole ARRAY of forty copies, or a WALL you drew as ten connected segments, undoes in a single `Ctrl+Z` — you don't have to click Undo forty times to get back to where you started.

## Layers & properties

A layer is a named group you can show, hide, lock or color all at once — walls on one layer, dimensions on another, furniture on a third. The **Layer Properties** button (Home tab, Layers group) opens a table of every layer in the drawing.

![Layer Properties Manager dialog listing WALL, DOOR, WINDOW, OPENING, SPACE, DIM, TEXT and other layers, each with visibility, color and lineweight columns](images/shot_06_layermgr.png)

1. On/off, freeze and lock — one column each, one click each
2. Layer color — click the swatch to change it
3. New Layer

**Try it — step by step**

1. Click **Layer Properties** on the Home tab.
2. Click **New Layer**, type a name (for example `FURNITURE`), press `Enter`.
3. Click the color swatch next to it and pick a color.
4. Click **Set Current** so anything you draw next lands on this layer, then close the dialog.

### Copying properties between objects

**Match Properties** (`MA`) is the fast alternative to opening a dialog for every object: click a source object, then click every object you want to match it — color, linetype, lineweight and transparency all copy across, not just the layer.

## Walls, doors & windows

The Architecture tab is where MepoCAD stops being a generic line-drawing program and starts understanding a building. **WALL** draws a chain of walls the same way LINE draws a chain of lines — click a start point, click the next point, keep going, press Enter to stop. The difference is that every corner cleans itself up as you draw: two walls meeting at a T or an L join into a single clean joint automatically, with no stray line poking into the wall cavity.

![Architecture ribbon tab with Wall, Door, Window, Opening, Space, Column, Beam, Roof, Stair, Curtain, Railing buttons and a Tools group with Cleanup](images/shot_03_architecture.png)

1. WALL
2. DOOR — click a point on an existing wall to insert it there
3. WINDOW — same idea, for a window opening
4. SPACE — a room boundary with an area label
5. Cleanup — same as typing WALLCLEANUP

**Try it — step by step**

1. Type `WALL`, press `Enter`. At "specify start point", type `1500,900` and press `Enter`.
2. At "specify next point", type `@4200,0` and press `Enter` — a 4200mm wall appears, using whatever wall style and thickness are currently active.
3. Press `Enter` again to finish the WALL command.
4. Type `WALLCLEANUP`, press `Enter`, then press `Enter` once more at "Select walls or [All]" to clean up every wall in the drawing at once.
5. Type `DIMLINEAR`, press `Enter`, click one end of the wall, click the other end, then click a third point below the wall to place the dimension line — the length prints itself.

![A single 4200mm wall with a linear dimension reading 4200 underneath it, and the full WALL, WALLCLEANUP, DIMLINEAR command sequence visible in the command history panel](images/shot_12_cmdline.png)

1. Every line you typed, in order — scroll up to review a whole session
2. The finished dimension — 4200, read straight off the wall

**DOOR** and **WINDOW** both work by clicking a point directly on top of an existing wall — MepoCAD finds the nearest wall and inserts the opening into it at that point, at the width defined by the current door or window style.

> **Tip.** **Run WALLCLEANUP any time a corner looks wrong** — after moving a wall, joining two drawings together, or importing a DWG from someone else. It never redraws walls that are already clean, so it's always safe to run.

## Multi-language symbol library

The Object Library dock on the right is always there, and the **Object Library** ribbon tab opens a larger, full-canvas version of the same thing — hundreds of ready blocks (doors, windows, furniture, fixtures) you search by keyword and drag straight onto the drawing. Dragging a block is exactly the same as typing `INSERT` and naming it.

![Object Library ribbon tab showing a full block browser with 603 blocks and a search box](images/shot_04_objectlibrary.png)

1. Blocks — switches this tab into a full block browser, with a live count of every block in the drawing
2. Type a keyword to filter — drag a result onto the canvas to insert it

### Search in whatever language you draw in

Type a keyword in the search box in **any script** — Vietnamese, Chinese, Arabic, Cyrillic, and more — and MepoCAD recognizes which language you're typing just from the characters themselves, and relabels the search panel to match. This works for up to 23 scripts, no menu to switch first.

![Object Library search box with the Vietnamese word cua typed in, panel relabeled to Tieng Viet, 39 results found](images/shot_17_lib_vi.png)

1. Typed in Vietnamese: "cua" (door)
2. Detected automatically from the script you typed
3. Matches found for that keyword

![Object Library search box with a Chinese word typed in, panel relabeled to Simplified Chinese](images/shot_18_lib_zh.png)

Typed in Chinese — the panel switches to Simplified Chinese

![Object Library search box with an Arabic word typed in, panel relabeled to Arabic](images/shot_19_lib_ar.png)

Typed in Arabic — right-to-left script is recognized too

> **Tip.** **Honest limit:** recognizing which language you typed is instant and works broadly, but the actual translated keyword each block is tagged with still varies — some languages have deep coverage today, others are thinner. If a search in your language comes back empty, the same word in English or Vietnamese almost always finds it.

## Annotation & dimensions

The Annotate tab covers everything that describes a drawing without being part of the building itself: single- and multi-line text, dimensions, leaders (a note with a pointer arrow) and tables.

![Annotate ribbon tab with Text, Dimension, Centerlines, Leaders and Tables groups](images/shot_05_annotate.png)

1. Text — single-line and multiline
2. Dimension — Linear, Aligned, Continue
3. Multileader — a note with a pointer arrow

**Try it — step by step**

1. Type `DIMLINEAR` and press `Enter`.
2. Click one point, then click a second point — any two points, not necessarily an existing object's corners.
3. Move the mouse away from the two points and click a third time to set how far the dimension line sits from your points, and the measurement is drawn and labeled automatically.

Pressing `Enter` instead of clicking a first point switches DIMLINEAR into "pick an object" mode — useful for straight lines and polyline edges. Options in square brackets (Mtext / Text / Angle / Horizontal / Vertical / Rotated) let you override the label text or force the dimension's direction; type the bracketed letter shown in the prompt to use one.

## Multi-story projects

A real building is more than one floor, and MepoCAD keeps every floor of a project in one place: **Project Navigator**, the dock on the left. Each floor is its own "construct" with its own elevation in millimetres above the ground floor; **Sheets** underneath are the printable layouts, one per floor by default.

![Project Navigator tree showing Levels/Constructs with Tang 1 at elevation 0mm, Tang 2 at elevation 3300mm, and a Sheets section with one sheet per floor](images/shot_14_multistory.png)

1. Floor 1 — elevation 0 mm
2. Floor 2 — elevation 3300 mm
3. Sheets — one printable layout per floor

**Try it — step by step**

1. In Project Navigator, double-click a floor's construct (for example `Construct_Tang2`) — the canvas switches to that floor.
2. Or use the floor dropdown at the bottom-right of the status bar — same effect, without leaving the canvas.
3. Anything you draw next belongs to whichever floor is active; the title bar always names the current floor so you can tell at a glance.

Walls draw at a real height above their floor's elevation, so a ground-floor wall and a second-floor wall stack correctly when you look at the building in section — the height is stored on the wall itself, not guessed from whatever floor happens to be open when someone views the file later.

## Import & export (DWG/DXF)

MepoCAD's own project files use a `.mepocad.json` format (`SAVEAS` to write one, `OPEN` to read one back) — but drawings rarely stay in one program for their whole life. `IMPORT` and `EXPORT` are the two commands that move geometry in and out.

**Try it — step by step**

1. Type `IMPORT` and press `Enter`.
2. Type the path to a `.dxf` or `.dwg` file and press `Enter`.
3. The file's geometry merges into whichever floor is currently active — existing objects on that floor are untouched.

**Try it — step by step**

1. Type `EXPORT` and press `Enter`.
2. Type `DXF` (a standard text-based CAD format most software can open) or `SVG` (a plain image, good for sharing a quick preview) and press `Enter`.
3. Type the destination path and press `Enter` — pressing Enter with nothing typed at the format step defaults to DXF.

> **Note.**  **What survives the round trip, honestly:** lines, arcs, polylines, text, dimensions, hatches and block inserts all come through fully. Walls, doors and windows keep their architecture-specific meaning through a companion `.aec.json` file saved alongside the DXF — open the DXF alone in another program and you'll still see correct 2D geometry, just without MepoCAD's own wall/door/window intelligence layered on top.

## Printing

**PLOT** sends the current view to a PDF file or a real printer; **PAGESETUP** saves a named paper size, orientation and scale so you don't have to set them up again next time.

![Plot dialog with destination set to PDF file, A4 paper, portrait orientation, fit-to-page scale, and a live preview of the sheet](images/shot_10_plot.png)

1. Destination — PDF file or a real printer
2. Paper size and orientation

![Page Setup dialog with a named setup, A4 paper, portrait orientation and a scale field, plus a paper-size preview](images/shot_11_pagesetup.png)

1. Paper size for this sheet
2. Print scale — leave blank to auto-fit

**Try it — step by step**

1. Type `PLOT` and press `Enter` (or click Plot on the Output tab).
2. Set Destination to **PDF file**, Paper size to **A4**, and Scale to **Fit to page**.
3. Check the preview on the right — it mirrors exactly what the printer will produce, not just an approximation.
4. Click **Print to file** and choose where to save the PDF.

## Voice-typed command assistant

The AI Assistant panel lets you describe what you want in a plain sentence — Vietnamese or English — instead of remembering a command name. It never draws anything by itself: it shows you the exact commands it's about to run, in the same syntax you'd type by hand, and waits for you to click Run.

![AI Assistant panel: the Vietnamese sentence 've tuong dai 4000' typed in, the assistant explaining it understood a 200mm-thick wall 4000mm long, and a generated WALL command block with a Run button](images/shot_20_assist.png)

1. What you typed, in plain Vietnamese
2. How the assistant read it — and what it assumed, spelled out
3. The exact commands it will run — same syntax as typing them yourself
4. Nothing happens to the drawing until you click Run

**Try it — step by step**

1. Open the AI Assistant panel from the icon at the bottom-right of the canvas (or press its shortcut).
2. Type *"vẽ tường dài 4000"* (Vietnamese for "draw a wall 4000 long") or *"draw a wall 4000 long"* in English, then press Enter.
3. Read the assistant's reply — it states any assumption it had to make (wall thickness, starting point, direction) in plain words, then shows a command block.
4. Click **Run** to draw it, or **Discard** if it guessed wrong — nothing is committed either way until you choose.

The assistant understands a fixed set of actions — draw, erase, copy, move, undo, rotate, mirror — combined with object names (wall, door, window, column, beam, stair, room, line, circle, rectangle, polygon, arc, polyline). The verbs are recognized in Vietnamese and English only; the object names are recognized in many more languages, drawing from the same glossary that powers the symbol library search in Chapter 6.

## Interface language

Two buttons in the status bar — **EN** and **VI** — switch the entire ribbon, menus, dialogs and dock panels between English and Vietnamese instantly, no restart required.

![The full MepoCAD interface relabeled in Vietnamese: Trang chu, Chen, Chu thich, Kien truc, Thu vien doi tuong](images/shot_21_vi.png)

1. Every ribbon tab relabeled — no restart needed
2. The same EN / VI switch, now showing VI active

![Close-up of the MepoCAD status bar: grid and snap toggles, the active floor dropdown, and the EN/VI language switch](images/shot_13_statusbar.png)

1. Grid, snap and osnap toggles
2. Active floor — switch without opening Project Navigator
3. EN / VI — switch the interface language instantly

**Try it — step by step**

1. Look at the bottom-right of the window for the **EN** / **VI** pair.
2. Click the one you're not currently using — every tab, button tooltip, dialog and dock panel switches immediately.

> **Tip.** **Not the same feature as Chapter 6.** The ribbon and dialogs you're reading right now switch between exactly two languages, English and Vietnamese. The symbol-library search in Chapter 6 is a separate system that recognizes far more scripts for the purpose of searching — the two shouldn't be confused, even though they both involve "language".

## Utilities & sync

The Utilities tab is a toolbox of smaller power tools that don't fit neatly under Draw or Modify: exploding attributes, swapping one block for another everywhere it's used, masking text behind a hatch, renumbering, merging layouts, and more.

![Utilities ribbon tab with Blocks, Text, Modify, Layout and Draw groups full of smaller power tools](images/shot_22_utilities.png)

1. Block housekeeping — explode attributes, swap one block for another
2. Text power tools — mask, unmask, renumber, change case

### Carrying your own styles between machines

The bundled symbol library is read-only and identical on every install, so there's nothing to sync there. What *is* personal to you are the wall, door and window styles and materials you've defined yourself — and `LIBEX` / `LIBIM` move exactly that, as one JSON file you carry however you like (a shared drive, a USB stick, Dropbox — MepoCAD doesn't need a server of its own for this).

**Try it — step by step**

1. On the first computer, type `LIBEX`, press `Enter`, then type a file path such as `C:\Sync\my-library.json` and press `Enter`.
2. Copy that file to the second computer, by any means you like.
3. On the second computer, type `LIBIM`, press `Enter`, then give it the same file path.
4. Styles with the same name are overwritten by the file you just imported (so the newest edit always wins); styles that only exist on the second computer are left exactly as they were — importing never deletes anything.

## Troubleshooting & FAQ

### "Windows protected your PC" on first run

MepoCAD's Windows build isn't code-signed yet, so SmartScreen shows a warning the very first time you run it. Click **More info**, then **Run anyway**. Before you do, it's worth comparing the file's SHA-256 hash against the one published on the download page, so you know the file wasn't corrupted or tampered with in transit.

### "To run this application, you must install .NET"

MepoCAD needs the **.NET 8 Desktop Runtime**. Windows shows a direct download link the first time it's missing, or you can get it straight from Microsoft's official .NET 8 download page.

### Cleaning up a drawing that's picked up clutter

**PURGE** lists every unused block, layer and style — nothing is removed until you tick what you want gone and click the delete button, so it's safe to open just to look.

![Purge dialog listing 601 unused blocks with checkboxes, and a Delete checked items button](images/shot_15_purge.png)

1. Unused blocks, layers, styles — tick what you want gone
2. Nothing is deleted until you click this

### Finding text across a whole drawing

**Find & Replace** searches every text object and label in the drawing at once, instead of hunting by eye floor by floor.

![Find and Replace dialog with a search field, a replace field, and Select matches / Replace All / Close buttons](images/shot_16_findreplace.png)

1. Text to find — searches every text and label in the drawing
2. Replace All

### "Nothing happens when I click / type"

Check the last line of the command history at the bottom — MepoCAD is almost always mid-way through a command and waiting for a specific answer (a point, a distance, a yes/no). Press `Esc` to cancel whatever is active and get back to a plain "Command:" prompt, then try again.



#### Product Features Interface DWG compatibility Download Guide Hướng dẫn hình ảnh

#### Legal Privacy policy



---

© 2026 MEPOCAD. All rights reserved. See [LICENSE](LICENSE). Contact: hi@mepocad.com
