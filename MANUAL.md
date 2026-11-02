# Installing NS2BT

> This is the manual that ships inside the extension (*NS2BT tab > Help > Open the manual*).
> Download the release zip from the [releases page](https://github.com/MrOvis3000/NS2BT-Neo-Studio-Blender-Toolkit/releases/latest).

This page is for a developer setting NS2BT up on their own machine: a Honey Select 2 install with
StudioNEO V2, and Blender 5.2. NS2BT has two halves. The **Studio plugin** exports a scene, a
character or a prop out of the running Studio. The **Blender extension** imports it. They are
installed separately and talk only through the export folders (and, for the Prop Browser, through
the files in `<HS2>/NS2BT_Library/`).

## What you need

| Component | Required | Notes |
| --- | --- | --- |
| Honey Select 2 with **BepInEx 5.4** | yes | A BetterRepack install has everything in this column |
| **IllusionModdingAPI** (`HS2API.dll`) | yes | Names, mod lookups |
| **Sideloader** (`HS2_BepisPlugins`) | yes | Mod items and their GUIDs |
| **Grey's HS2 MeshExporter** (`BepInEx/plugins/HS2MeshExporter/`) | yes | NS2BT drives it to write the FBX; without it no export works |
| XUnity AutoTranslator | no | English names for Studio's Japanese ones (Prop Browser) |
| AdvancedItemSearch, `[STN] StudioThumb.zipmod` | no | The item pictures the Prop Browser shows |
| **Blender 5.2** (Windows x64) | yes | 5.2.0 or later; NS2BT is pinned to the 5.2 LTS |
| **Rigify** (ships with Blender) | yes | Off until enabled; every import binds the character to it. *Set up* enables it |
| Retarget (extensions.blender.org) | no | The step past NS2BT's own Mixamo retarget. *Set up* installs it |

## 1. The Studio plugin

Copy **`HS2Exporter.dll`** to

```text
<HS2>\BepInEx\plugins\NS2BT\HS2Exporter\HS2Exporter.dll
```

Close Studio first: Windows locks a loaded DLL, and a copy over it fails. To check that the
plugin is the one you copied, start Studio and look in `<HS2>\BepInEx\LogOutput.log` for:

```text
NS2BT HS2 Exporter 1.1.0 (build 2026-09-28 09:00:00) ready. Press F10 for the NS2BT export menu.
```

The build stamp is when the DLL was compiled. It is how you tell an old copy from a new one.

## 2. The Blender extension

In Blender: **Edit > Preferences > Get Extensions > (the arrow, top right) > Install from Disk**,
and pick **`ns2bt-1.1.0.zip`** (the version in the name changes with each release). An **NS2BT**
tab appears in the 3D viewport's sidebar (`N`). This manual is inside it too: **Help > Open the
manual**.

Then set **one preference**: *Edit > Preferences > Add-ons > NS2BT > **HS2 install***, the game
folder (the one that holds `abdata/`, `mods/`, `UserData/`). Everything else is found from it:
the export folders, the pose library, the saved poses, the item catalogue. If you skip it, NS2BT
finds the install from the first character you import, but the Prop and Pose Browsers need it
before that. The rest of the preferences are in folds - *Studio* and *Import* open, *Libraries*, *Map*,
*Physics*, *Textures* and *Lighting* shut until you open them (Blender remembers which).

**Then press *Set up***, at the top of the same preferences page. It lists what NS2BT uses and
does not ship - Rigify and Retarget - with each one's state; one press enables what
is installed and installs what is missing. Installing comes from extensions.blender.org and needs
Blender's *Allow Online Access* (Preferences > System > Network), which *Set up* never switches
on for you: the page shows Blender's own button for it when it is off. Offline, Rigify - the one
an import needs - is enabled anyway, since it ships with Blender. If you import before pressing
*Set up*, the import switches Rigify on by itself and says so in the first line of its report.

**To check the whole setup,** press *Check my setup* (under *Set up*, or in the NS2BT tab,
*Studio > Set-up check*, where the list is drawn): it lists Blender, the extension's packages,
Rigify, the HS2 folder, the Studio plugin and its version, Grey's MeshExporter and your exports,
each green or red with the line that fixes it (*When something is off*, at the end, says what it
looks at). The preferences show only a one-line result and a pointer to that list.

**After updating the extension, restart Blender.** A running Blender keeps the modules it loaded
at startup, so the old code keeps running until it restarts. Reload Scripts is not enough for
everything.

## 3. The buttons

In **Studio**, press **F10** for the NS2BT menu (F1 > Plugin Settings to rebind it):

- **Export Scene** - the whole scene: every character, prop, camera, light and the map. This is
  the one to use.
- **Export Characters** / **Export Selected Props** - every character in the scene, each in a
  folder of its own, or the props selected in the workspace tree, on their own.
- **Save Current Poses** - each character's current pose, for the Pose Browser.
- **Write Item Catalogue** - Studio's item list, for the Prop Browser. It also writes itself a few
  seconds after Studio loads.

Exports land in `<HS2>\Export\<timestamp>_<name>\`.

In **Blender**, the **NS2BT** tab of the sidebar (`N`) holds six panels, most-used first:
**Studio** (the imports and the watch switch, and a closed *Set-up check*), **Deck**,
**Character** (what acts on the selected character, in sub-panels), **Physics**, **Libraries** and
**Help** (the manual, and *Send a report*). Under **Studio**:

- **Import scene** - pick the scene's export folder (`<timestamp>_scene_<name>`). Characters
  come in posed where Studio had them, Rigify-rigged, with the props, cameras, lights, the map,
  and the render settings it needs (EEVEE reflections, a shadow pool big enough for a map, dense
  foliage). Importing the same folder again updates the scene in place: nothing is
  duplicated, and your own edits and added lights are kept.
- **The map in the outliner** - under **NS2BT Map**, a collection with the map's name, and in it
  **Structure**, **Furniture**, **Lighting** (the fixtures, and the lights and probes that came
  with the map), **Decor**, **Glass**, **Sky** and **Unsorted** (whatever the sort could not
  place: nothing is dropped). Repeated pieces fold into families (*SM_ChairA (84)*). The thousands
  of empties Unity's transform nodes came in as are gone, and every piece is where it was; one
  root empty, disabled in viewports so no relationship lines are drawn, moves the whole map (to
  move it, show the monitor toggle from the outliner's Filter menu and click it on the root).
  Re-importing after the export changed refills the same collections, so anything of your own you
  put in them stays where you put it. The furniture and structure **collide only while you bake**: a bake switches Blender Collision on for the pieces within 1.5 m of where each character
  goes over the bake's frames, and off again after, so the map costs nothing a frame the rest of
  the time (the live viewport shows hair passing through a table it will rest on once baked). The
  Physics tab's *Blender physics* box has *Select colliders for this bake* (shows the set
  first), and *Auto* / *Always* / *Never* for the selected meshes (a piece of your own marked
  *Always* takes part too). **Helpers** (unticked) keeps what the sort did not recognise. The
  sort reads each piece's name first and its folders second, from a keyword list you can extend:
  put a `map_sort.json` of the same format as NS2BT's own (`ns2bt_core/data/map_sort.json`) in
  NS2BT's user folder (shown at the bottom of the preferences). The add-on preferences' **Map**
  section keeps the raw hierarchy instead, turns the skips off, and sets whether the map collides
  in bakes and how near (*Collide within*, 1.5 m). A map
  imported before this came in can be sorted with **Tidy the map** on the Studio panel; importing
  the scene again still updates it.
- **Lighting Method: Neo Studio 2 / Blender** - how the map is lit, per scene; the pressed button
  is the current one, and switching back and forth puts every value back exactly.
  - **Neo Studio 2** (the default) is what Studio drew. The map's own baked light (Unity's
    lightmaps) is seen by the camera, in reflections and through glass, but lights nothing; the
    map passes no Blender bounce on, and the sky does not light it a second time. So the room is
    Unity's baked bounce plus the live light of the scene's lamps, and the glowing surfaces glow
    at the game's strength.
  - **Blender** is the clean start for relighting by hand. The bake is off; the glowing surfaces
    and the real lights do the work (Blender samples only the surfaces the game lit with as
    lights), the sky lights everything, and Unity's trick of casting shadows only from faces that
    point at the light is off, so a relit room does not leak light through its walls.
  - The decoded bake is also written to a Shader AOV, `ns2bt_lightmap`, in both methods, for the
    compositor. The method a new scene starts in is a preference (*Lighting*).
  - **Repair map lighting** appears under the row when the file holds a map imported before
    2026-10-19: it puts each object's own baked light back (those imports read one object's patch
    of the lightmap on every object sharing a material), gives the glowing surfaces Unity's
    strength, weights the bake as Unity does, refiles the map's own lights, and splits the world.
    It needs the scene's export where it was, names anything you changed by hand instead of
    overwriting it, and never saves. A map imported fresh needs none of it.
- **Import character** / **Import prop** - one export folder, the one that directly holds
  the `.fbx`. A character and a prop use different buttons on purpose. Pointed at the other's
  folder, each one fails.
- **Watch for Studio exports** - with it on, everything Studio exports comes into the current
  scene by itself: a scene this file already holds is updated in place, and any other scene, a
  character (*Export Characters*) or a prop (*Export Selected Props*) is imported. Nothing asks
  first. Off at every start of Blender; it needs the HS2 install set in the preferences. Only
  while Studio is open, and only an export from the last ten minutes: an older one is left for
  the Import buttons, and the panel says *Studio is closed* while nothing can be taken.
- **Wardrobe** - change a character's clothes, hair and accessories, or load an outfit card,
  without exporting the character again. Open it once from **Libraries** (it builds itself), then
  double-click an item in the Asset Browser's **NS2BT Wardrobe** library, or use the
  **Wardrobe** section of the deck's **Clothes** page (*Change*, *Remove*, *Add accessory*,
  *Original outfit*). Studio must be open with the plugin. Studio dresses the character - in the item's own
  colours - and sends only what changed; the pose and everything else stay as they are. If the
  character is not in the open scene, Studio adds it from the card saved with its export (exports
  from before the wardrobe have none: export the character once more). A character linked from a library file changes
  in that file.
- **Export for game (glTF)** - in the character's *Reuse this character* panel and under
  *File > Export*: every material baked to base colour, normal and roughness pictures, and the
  character written as one `.glb` (skin, deform bones, shape keys) for a game engine. Minutes,
  since every material is baked; its materials in Blender are left as they are.
- **A character in more than one scene** - save the character's `.blend` once it is set up, and bring it
  into any scene with Blender's own *File > Link* or *Append* (or mark it as an asset: *Reuse
  this character* > *Mark as Asset*). NS2BT does not manage this for you.
- **Prop Browser** / **Pose Browser** / **Expressions** - every Studio item, pose and HS2PE
  expression in Blender's Asset Browser (`docs/prop_library.md`, `docs/pose_library.md`). Each
  builds itself the first time it is opened from **Libraries**, and again when Studio's list
  has changed since; *Rebuild* is in the add-on's preferences. The expressions are filed
  by head variant with the lip-sync set apart; their names come from a file NS2BT writes the
  first time (`<Blender user data>/ns2bt/face_names.json`) which you can edit; *Save this face*
  on the deck's Presets page keeps a face of your own under *Mine*, and *Render pictures* gives
  them the character's face as pictures.
- **Anims** - every animation in Studio's Anim menu, by Studio's own group and category. It
  needs Studio to have been opened once with the plugin (it writes the list). Double-click
  one with a character selected to bake it onto the character from the current frame, on its Rigify
  controls; one not recorded yet is recorded through the running Studio first. To have them all
  without Studio, press F10 → *Record All Animations* in Studio once (it can be stopped and picks
  up where it stopped).

**The import dialog** opens with the options most imports want already set. **Skin detail** is
how strongly pores and skin relief show (0 smooth, 1 the game's); the deck changes it later. Face
morphs, the Rigify switch, triangles to quads, the eye parts and **Character units** are under the
closed *Advanced* section; each is right for nearly every import. Character units (on) brings the
character in at its real height, 1 Blender unit = 1 metre, and the report gives the height in cm; off keeps
Studio's own scale, about ten times life size, and is only for matching coordinates read out of
Studio - the materials' light scattering, the gaze targets, Mixamo retargeting and Rigify's root
widget assume metres. The defaults for both are in NS2BT's preferences.

## 4. Working on a character: the deck

**Deck > Open Deck** (sidebar) puts NS2BT's control surface in the viewport: drag it by its title,
resize it from the bottom-right corner, hover a control for what it does. **Open control window**
gives it a window of its own for a second monitor. It acts on the selected character. The pages:

- **Face**, **Presets**, **Pose** - the character's face dials, expressions and saved faces, and posing
  (FK / IK on the Rigify rig).
- **Anim** - *Animations* lists every animation made for the character; click one to put it on, and
  **Take off** stops it (the animation stays in the file). A new animation **loops** by default
  (*Loop On / Off*), and the timeline grows to hold it, never shrinks. Putting another animation
  on clears a physics bake, which only fits the animation it was baked on.
- **Physics** - **Bake** at the top (with **Clear bake** beside it) bakes all the character's physics - hair,
  flesh and cloth - over the scene's frames, so a render shows what the viewport does; it is the
  only physics bake button in NS2BT (Bake to PBR on the Attitude page is a different bake).
  It works on the character you have selected, or the deck is on, even when it has nothing to
  bake (then it is greyed and says whose nothing it is). With no character selected it would do
  every character in the scene, so the sidebar says *None selected: Bake does all N* and a press
  asks first (*Bake all N characters?*); Cancel bakes nothing. **Live** runs the simulation as the timeline plays. **Body** sets what the whole body is made of: **Average** (the default, a
  little livelier than the game's own breasts), **Muscular** (less motion), **Soft** (more) or
  **Game** (the export's own numbers). *Made of* on each section and chain overrides it there.
  The materials' numbers are in *Preferences > NS2BT > Physics materials*, with a button to put
  the researched values back; a character already made of a body keeps its numbers until a body
  is picked again. A body mod's belly chain is left to the animation.
- **Attitude** - where the character's eyes look (**Gaze**), the game's Attitude sliders, and **Skin detail**.
- **Clothes** - **Names...** (under the Clothing header, and in the sidebar's Character panel)
  lets you type the names you want to read for the character, its garments, accessories and hair and the
  parts of a garment; Ctrl+click on a garment's row, or on a Cloth: row or a Cloth parts tick,
  names just that one. Only what is shown changes - nothing in the file is renamed - and the names
  come back when the character changes outfit or is imported again (the *Remember* tick, on).
  Clearing a name (an empty field, or the automatic name typed back) resets the row and takes
  the name out of that list too, whatever the tick says: Ctrl+click the row, leave the field
  empty, Apply.
  **On / Half / Off** for each slot; **Show all** puts every slot in its full state,
  **Hide all** hides everything. **Add a garment > Choose a file...** puts a downloaded garment (FBX, OBJ, glTF) on the character: sized, put on
  the way its kind needs, and what it covers of the character's own clothes hidden - never deleted, and each
  piece can be shown again from the list under it. **Fit selected** does the same for a mesh you
  placed by hand. Under **Slots**, **Cloth** puts a garment on Blender's cloth: its fabric,
  tightness, bands, elasticity and skin gap are dials there, **Warm-up** lets it settle before the
  shot; the Physics page's **Bake** simulates it with the rest (**Clear bake** lets go of it, to
  change the dials). **Select cage** shows and selects the mesh the cloth runs on, for
  Blender's own Cloth panel; it hides again when you select anything else.

## 5. The import report

**Character > Import report** shows what needs attention after an import, in plain words (or
*Nothing needs attention*), and how many more lines of detail the importer's log has; **Show log in
the Text Editor** writes the whole log into a text block, needs-attention lines first. Every import
writes what it did into that report, and the same as a file:
**`<name>_import_report.log` in the export folder**, beside `<name>_export.json`. A scene import
writes `scene_import_report.log` in the scene's folder (and the *NS2BT Scene Report* text block),
and each of its characters writes its own in its folder. The file is written even when an import
fails, with the error at the bottom. Its header says which NS2BT, Blender and operating system
made it, which plugin wrote the export, and **the settings the import ran with** - the texture
budget and the import options - because a later look cannot recover them. Every path under a
user's profile is written `~` in it and email addresses are removed (any user's, not only
yours), so it can be attached to a public issue as it is. The panel's *Open its folder* button
shows it in Explorer.

### Send a report

To report a problem, press **Send a report**: *NS2BT tab > Help > Send a report*, or the same
button under *Character > Import report*, or on the deck while it says *No character*
(where a failed import leaves it). A small window asks *What went wrong?* (a sentence or
two), which export (filled in: the last import's, or the selected character's), and where to save
the zip (empty: next to the export). **Make the zip** writes `NS2BT_report_<name>.zip` there,
opens its folder and says its path; the panel then says *Attach this file to your GitHub issue*.
It works after a *failed* import, when no character exists to select, after a prop import (a
prop writes no report file, so its zip holds its JSON and the facts), and for a scene (from its
own folder).

What is in the zip, and what never is:

- **In:** the import report(s); from the export folder (and, for a scene, each character's, prop's
  and the map's own folder) the JSON files - `<name>_export.json`, `<name>_materials.json`, and
  the clothing-states, physics and expressions files (whole when under 1 MB, otherwise as a header:
  every top-level value, each list reduced to its length); `SUMMARY.txt`, which reads first;
  `report.json`, the same for a program. They hold the versions of NS2BT, the Studio plugin that
  wrote the export *and* the one installed in the game, the range of plugin versions this add-on
  reads, Blender's version, the operating system, Python, the processor count and memory, the
  graphics card and its driver, the settings (the import's, from its report, and the preferences
  that matter - never a folder of yours), your sentence, whether any 3D view is in Solid shading
  (which draws no textures: the summary warns before you blame the textures), and the set-up check's
  answers.
- **Never in:** the FBX, the textures, the card, any picture or mesh, the rig and pose dumps - a
  character is somebody's work and a texture can be a gigabyte. Only JSON and the report are read
  from the export folder, so no new kind of file can slip in. A file over 8 MB is left out (a
  clothing, physics or expressions file over 1 MB is cut to its header), the zip stops at 20 MB
  before compression (a seven-character scene is under 6 MB of JSON and a zip under half a
  megabyte), and `SUMMARY.txt` lists everything that was left out and why.
- **Scrubbed:** every path under a user's profile (`<drive>:\Users\<anyone>`, `/Users/<anyone>`,
  `/home/<anyone>`) is written `~`, in every file, in every spelling a log or a JSON file uses; an
  email address becomes `<email removed>`; this machine's account name is removed wherever it
  stands as a folder. The zip's own file names are paths *inside* the export folder, never
  absolute ones. A name you type into your sentence is not a path and is left as you wrote it.

From a source checkout the zip goes where the import reports go (`build/import_reports`, or
`NS2BT_IMPORT_REPORT_DIR`), never into the exports; a folder that cannot be written to sends it to
the temporary folder, and the message says where.

The lines that mean something is wrong are at the top of the report:

- *"versions: this export was made by plugin 1.0.0; this add-on expects 1.1.x - re-export from
  Studio after updating the DLL"* - the Studio plugin that wrote the export is not the one this
  add-on reads (older, newer, or the export does not say). A warning, never a refusal: the import
  went on, and what is likely to be missing is data the newer half writes. Update the DLL and
  re-export (the plugin is older), or update the extension in Blender and restart it (the plugin
  is newer). The release's plugin and extension carry one version; this line is how a mixed pair
  shows. An export whose manifest cannot be read at all (another schema) says so in the same
  place.
- *"... NS2BT has no recipe for yet, built plainly"* - materials on a shader NS2BT has not read
  (on the body that includes HS2's own skin and eye shaders, for a card without Hanmen's
  Next-Gen ones): textured, but without that shader's own effects. The line names the shaders.
- *"left as a flat placeholder"* - a material nothing could build: it matched no record in the
  export's `<name>_materials.json` and has no texture.

- *"... is not exported"*, *"has no export folder"* - Studio could not export that subject. It is
  named, not silently dropped. Export it again, or check the Studio log.
- *"composed in Studio's map ..."*, then *"the map's geometry is not exported yet"* - the scene
  was built on a map this export does not carry. The characters, props, cameras and the map's own
  lights are all there. *"no Studio map"* means the scene was built on the empty set.
- *"hung off ... which is not in this import"* - a parented item whose parent did not come
  across. It stays where Studio had it.
- *"in its Studio pose (N bones, worst X mm off)"* - how close the pose landed. Under a millimetre
  is normal.
- *"export: ..."* lines are the exporter's own notes (a particle system, a playing animation):
  things a Blender file cannot hold, said once.

## When something is off

- **Everything is white or flat, with no textures.** Check the viewport's shading first: Solid
  view draws each material's flat viewport colour (white on most skin) and no texture. Press `Z`
  and choose Material Preview, or render. The import's closing message says so when the view is
  in Solid.
- **The fix you just installed does not show.** Restart Blender (for the extension), or check the
  build stamp in `LogOutput.log` (for the plugin).
- **An export fails at once.** Grey's MeshExporter is missing or failed to load. Check
  `LogOutput.log` for `HS2MeshExporter`.
- **Blender crashes during a render.** Check the Windows event log for a GPU driver reset before
  suspecting NS2BT. A scene with seven characters is texture-heavy for EEVEE: the scene import's
  *Texture budget* at 4096 px took one from 10.5 GB of textures to 6.3 GB, a change no one can see
  (the import dialog, or the add-on preferences for every import).
- **Nothing works, or something basic is missing.** Open *NS2BT tab > Studio > Set-up check* and
  press **Check my setup** (the add-on's preferences have the button too, and a one-line result). It
  looks at, and does not change: the Blender version (5.2 or later), the packages the extension
  bundles (UnityPy, msgpack), Rigify, the **HS2 install** folder (the preference, or the folder
  the last import came out of), the Studio plugin - found by looking for `HS2Exporter.dll`
  under `<HS2>\BepInEx\plugins`, its version read from the file and set against the range this
  add-on reads - Grey's MeshExporter, and whether the game's `Export` folder holds an export.
  Each line is green or red, red with the one line that fixes it. It runs when you press the
  button, never while the panel draws.
- **Something else is wrong.** Press **Send a report** (*The import report*, above) and attach the
  zip to a GitHub issue.
