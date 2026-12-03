# Changelog

All notable changes to ViceKit are documented in this file.

## [0.3.0] - 2026-12-03

This version shows models with their textures, reads the streamed texture packages, and replaces the metadata viewer with one made for modding: readable values, search, export to JSON and links to the files they name.

### 3D models
- Models are now shown **with their textures**: a new **Textured** display mode, used by default when a game folder is open. Each part shows its main colour texture.
- Textures are found the way the game finds them: the textures the game registers at startup first, then the model's own streaming list, then the model's own texture dictionary and the game's default textures, then the streamed texture packages.
- The textures the game registers at startup are included: its built-in plain white texture and the `graphics.ztd` and `lutpostfx_hdr.ztd` dictionaries. Vehicle bodies, which use the built-in white texture under their paint, show it; the Materials page says it is made by the game.
- Hover a mesh to see which texture it uses and its size, or why it is missing.
- The **Materials** page shows, for every texture reference, where the texture is stored, which rule found it, and whether it can be displayed.
- Textures are decoded once and shared between all open windows.

### Textures
- Reads the **streamed texture packages** (`data/ttdb`), where most model textures are stored.
- Decodes the large textures stored in the 64 KB tiled layout: about one streamed texture in nine, including most 1024² and 2048² vehicle, prop and interior textures.
- **Volume textures** (3D textures such as fog noise) say so: the info bar shows their size in depth and their stored mips. ViceKit shows the slices of the top level, and the save button says what it writes: **Save slices as DDS (2D array, top level only)**. Previously **Save as DDS** wrote those slices as if they were the whole texture.
- DDS files declaring an impossible number of slices are refused instead of being misread.

### Metadata
A new **Contents** page replaces the structure view for every kind of metadata file (`.zmt`, and native map, type, kit, cover and animation-set metadata such as `.zmap` and `.ztyp`).
- **Values** tab: the file's data as a table of **Name, Value, Type**. Names are readable when ViceKit knows them; values read naturally (Yes/No, numbers, text, `(x, y, z)` vectors, choices, "12 items").
- Values that name another file (a model, a texture dictionary, a map…) show that file's name. **Click it to open that file**; when several files share the name, choose one from a menu.
- **Search** names and values, **Expand all / Collapse all**, and **Show IDs** to see the raw identifiers next to the names.
- Open and close rows with the arrow, a double-click anywhere on the row, Enter, or the Left/Right keys.
- Search results open like any other row: a result shows everything it contains.
- A **details pane** for the selected value: its full path (for example `archetypes[0].lodDist`), other possible names, **Copy value**, **Copy path**, **Show in Hex**, and technical details.
- **Export JSON**: save the values as a readable JSON file. A list ViceKit could not read completely is written with its real count and the reason (`"$incomplete": true`), and a shortened text is marked `"$truncated": true`, so nothing incomplete looks complete.
- Lists that could not be read completely say so in the table, for example "4 items, 0 decoded (unknown element stride)".
- Missing values show as "(none)".
- A name guessed only because a field name has the same hash is marked with "?" and explained in the details pane.
- Whole lists are available, shown 200 items at a time.
- The header shows the data type and checks at a glance: number of values, names known, checksum, verified layouts.
- **Structure** tab: the file's sections for format work (the former view).
- RBF0 metadata (the format that stores its names as text) uses the same page. Its text blocks are shown as text.
- Over 30,000 field, type and choice names are known: about half of the values in the game's metadata files show a readable name.

### Browsing
- Over 586,000 known file names, up from 575,000.

### Videos
- The game's videos (`movies.rpf`: 515 Bink 2 videos, about 4 hours) are listed as **Bink 2 video**.
- Opening one shows its resolution, duration, frame rate and audio tracks, with an **Extract video…** button and the steps to watch it.
- ViceKit does not play videos: Bink needs a decoder that requires a commercial license. Extracted `.bk2` files open in **RAD Video Tools**, the free player from the makers of Bink, which can also convert them to other formats.
- To extract many at once, select them (or the `movies` folder) in the main window and choose **Extract**.

### Extracting
- Extracting to a folder now **asks before replacing existing files**: Replace, Skip existing, or Cancel.
- Two files that would be written to the same name are reported instead of overwriting each other.

### Reliability
- Folders and files with names in any language (Chinese, Cyrillic…) no longer cause errors.
- Crashes are written to `%LOCALAPPDATA%\ViceKit\crash.log` to help with bug reports.
- Settings are saved safely, so a crash while saving can no longer damage them.
- A file that could not be read is retried the next time instead of staying failed.
- Changing the game folder while an archive or a file is still opening no longer mixes the two folders: the late result is dropped. A viewer left open from the previous folder says so instead of following its links into the new one.
- The list of game files used by metadata links is kept for each game folder (the three most recent), and made again when an archive's size or date changes. A list missing archives that could not be read (for example over a network that dropped) is used for the session with a warning, but never saved. **View › Rebuild list of game files** reads everything again.

### Known limitations
- Only the main colour texture is applied to models. Transparency is not, so glass appears dark. Paint colours, tints and the other maps are not applied either.
- Some textures cannot be displayed yet: those in two compression formats used by part of the streamed packages, 682 streamed textures that are not single 2D textures, and 213 half-float map textures stored in the 64 KB tiled layout.
- Volume textures show and save only their top level, as slices.
- Some textures exist only while the game runs (registered later by game systems), so those parts stay untextured. Vehicle paint colours are not applied: painted bodies show the game's plain white texture.
- The streamed texture packages are used for models but cannot be browsed on their own yet.
- Opening files from metadata values needs a list of the game's files. ViceKit prepares it in the background the first time a game folder is opened, which can take a few minutes; a click made before it is ready waits for it.
- Vertex normals are not decoded yet, so models are lit per face.
- Characters are made of separate parts (head, hair, clothes…) that open one by one; they are not assembled.
- Search in the main window covers the archives you have opened.
- Read-only: files cannot be modified or repacked.
- Only the Xbox Series X|S build 1.0.2.1 is supported for now.

## [0.2.0] - 2026-11-26

This version adds a texture viewer and an interactive 3D model viewer.

### Textures
- Open texture dictionaries (`.ztd`) to see every texture they contain, with their size, format and mip levels.
- Zoom and pan, and choose the mip level, the array slice or cube face, the colour channels and the background.
- Supports BC1 to BC7 and uncompressed formats, including texture arrays, cube maps and volume textures.
- Save any texture as a DDS file.
- Open standalone `.dds` files with **File › Open file…**.

### 3D models
- Open models (`.zdr`), fragments (`.zft`) and model dictionaries (`.zdd`) in an interactive 3D view.
- **Camera:** orbit around the point under the cursor, pan, zoom towards the cursor, and fly with the keys in the W A S D position (whatever your keyboard layout). Front, back, side and top views, and an orthographic mode.
- **Meshes:** list a model's meshes and show or hide them. Click a mesh in the 3D view to select it, Ctrl+click to add to the selection, or Shift+drag a box. Hide the selection, show only the selection, or show everything again. Hover a mesh to see its name and shader slot.
- **Detail levels:** switch between the levels of detail, or compare two side by side or overlaid.
- **Dictionaries and fragments:** pick one model, or show all of them at once.
- **Display:** shaded, colour per mesh, UV checker, UV coordinates, face orientation and face normals, wireframe, ground grid, axis gizmo, statistics, and adjustable lighting and background.
- **Materials** page: the shaders each mesh uses and the textures they reference.
- Jump from a mesh to its material, or to its vertex and index data in the Hex view.
- Save screenshots as PNG at 1×, 2× or 4× the view size, optionally with a transparent background.
- Export the visible meshes to glTF (`.glb`) or OBJ for Blender and other 3D tools.

### Browsing
- Over 575,000 known file names, up from 65,000.
- Search updates as you type. Clearing the search box returns to the folder you were in, and archives found by a search open like any other archive.
- Clearer file types and a "Size in archive" column.
- A simpler properties pane: file name, name hashes and a readable path such as `levels.rpf → /levels/americas/…`.
- Installation details now open in their own window (**View › Installation details…**).
- Viewer windows show the file's size and full path at the bottom.

### Metadata
- The structure view of `.zmt` files shows each section in its own tab, with tables and highlighted values.
- Fixed: definitions with several members in the LSCH and LENM sections did not list their members.

### Other
- **About** shows the version and has a **Report a bug** button.
- Failed saves and exports are reported in a message box instead of silently.
- Cancelling an extraction started from a viewer returns to that viewer.

### Known limitations
- Models are shown without their textures for now.
- Some textures are stored in the streamed texture packages (`ttdb`) and cannot be opened yet.
- Vertex normals are not decoded yet, so models are lit per face.
- Characters are made of separate parts (head, hair, clothes…) that open one by one; they are not assembled.
- Search covers the archives you have opened, including the ones nested inside them once opened.
- Read-only: files cannot be modified or repacked.
- Only the Xbox Series X|S build 1.0.2.1 is supported for now.

## [0.1.0] - 2026-11-25

Initial release. ViceKit is a read-only toolkit for exploring Grand Theft Auto VI game files. This first version supports the **Xbox Series X|S** release (build 1.0.2.1).

### Game folder
- Choose your game folder once; ViceKit remembers it (and recent folders) and checks it again at every start.
- Verifies `game_scarlett_master.exe` and reads the data it needs to open the archives directly from your own copy of the game. Nothing from the game is included with ViceKit or saved to disk.
- Clear messages when the selected folder is not a supported installation.

### Browsing
- Explorer-style layout: folders and RPF archives on the left, the selected folder's content on the right.
- Browse the whole game folder, including its subfolders and loose files.
- Open RPF archives and the archives nested inside them.
- Over 65,000 known file names; unnamed entries are shown by their hash.
- Sortable columns (name, type, size, stored size) and details such as compression, encryption and entries that cannot be read yet.
- Back, Forward and Up navigation, an address bar, and multiple selection.
- Search the opened archives by name or hash.
- Properties pane with the technical details of the selected item.

### Viewing
- Open any file in its own window.
- **Hex** view for files of any size.
- **Text** view for files of any size, with automatic or manual encoding (UTF-8, UTF-16, Latin-1).
- **Structure** view for `.zmt` metadata files.
- Compressed and encrypted entries are decoded automatically.

### Extracting
- Extract single files, multiple selections, whole folders or whole archives.
- File names are made safe for Windows, and unfinished extractions are cleaned up.

### Requirements
- Windows 10 version 1809 or later (x64).
- Your own copy of the Xbox Series X|S release of Grand Theft Auto VI (build 1.0.2.1).
- No installation needed: unzip and run `ViceKit.exe`.

### Known limitations
- Read-only: files cannot be modified or repacked.
- Only the Xbox Series X|S build 1.0.2.1 is supported for now.
- Some entries cannot be read yet (external volumes and a few unsupported formats); they are listed and marked as such.
- No texture or 3D model viewers yet.
