# Installing NS2BT

> This is the manual that ships inside the extension (*NS2BT tab > Help > Open the manual*).
> Download the release zip from the [releases page](https://github.com/MrOvis3000/NS2BT-Neo-Studio-Blender-Toolkit/releases/latest).

This page is for a developer setting NS2BT up on their own machine: a Honey Select 2 install with
StudioNEO V2, and Blender 5.2 or later (tested on 5.3). NS2BT has two halves. The **Studio plugin** exports a scene, a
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
| **Blender 5.2 or later** (Windows x64) | yes | 5.2.0 is the minimum; NS2BT is tested on 5.3 and also checked on the 5.2 LTS |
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
NS2BT HS2 Exporter 1.2.0 (build 2026-12-22 09:00:00) ready. Press F10 for the NS2BT export menu.
```

The build stamp is when the DLL was compiled. It is how you tell an old copy from a new one.

Update both halves together. The Blender extension runs with an older plugin, but idle mode,
the memory release below, the picture wrap modes, the Characters library and the wardrobe's
outfit requests all need the new plugin.

### Idle mode: Studio stays quiet while you work in Blender

A Studio left open, even with an empty scene, can use over half of a modern graphics card (58% of
one high-end card in one measurement; yours will differ). Idle mode stops that. While Studio is not the window in front and
nothing is running, it draws only about 5 frames a second. It goes back to full speed the moment
you click into it, and it always runs at full speed during an export, a recording, a request from
Blender, the link's start-up and the first 60 seconds of a scene load. It stays at full speed for
about 3 seconds after each of those ends, so a long queue of requests from Blender never drops to
the slow rate between one item and the next. A video or screenshot recorder that steps Studio's
frames (the VideoExport plugin, for one) counts as running while it records. So an export carries
on while you are in Blender, and Blender's requests are still noticed within about a second. Your
own VSync and frame limit are put back each time.

Three settings, in Studio's ConfigurationManager (F1), under **Idle mode**:

- **Slow down when Studio is not in front**: on by default. Turn it off to keep full speed always.
- **Frames per second when slowed down**: 5 by default, 1 to 30. Lower uses less of the card;
  Blender's requests are noticed a little later.
- **Show a message when Studio slows down or speeds up**: off by default. When on, a message is
  shown on screen each time Studio slows down and each time it comes back to full speed (every time
  you click back onto it). When off, those two lines are only written to the log file.

Two things idle mode cannot see, so keep Studio in front for them (or turn the first setting off):

- **An export you start with MeshExporter's own hotkey** (Grey's plugin, not NS2BT's F10 menu and
  not a request from Blender). NS2BT is not told that one is running, so behind another window it
  may run at the slow rate and take several times as long.
- **A recorder that does not set Unity's `Time.captureFramerate`**, which is the one signal NS2BT
  reads to tell that a plugin is stepping Studio's frames.

One setting of another plugin works against it. The common *Graphics Settings* plugin has a
**Run in background** option. Set to *No*, it makes Unity stop Studio altogether whenever it is
not in front: an export pauses, and Blender's requests wait until you click back into Studio.
Leave it at *Default* or *Yes*. NS2BT turns run-in-background on itself while idle mode is on or
something is running, and turns it on again if Graphics Settings sets it back to No, but it logs
one warning in `LogOutput.log` ("run in background was off") so you can fix the cause. The log also
has a line each time Studio enters and leaves idle mode (on screen too, if you turn that setting on).

### Studio gives its memory back after each request

Every request from Blender (a pose, an outfit, a character from a card) makes Studio load pictures
and meshes it does not need afterwards, and Studio used to keep them: its memory climbed with each
request. Now, after a request is answered, Studio unloads what is no longer used and collects
garbage, so it falls back toward its start-up size. There is no setting. It waits while a scene is
loading, while another plugin is recording, and between requests that arrive less than 20 seconds
apart (the last one of a queue always frees). `LogOutput.log` gets one line each time:
*"Blender link: memory freed after ... request: A GB -> B GB private"*. It applies to requests
from Blender, not to exports you start from F10.

## 2. The Blender extension

In Blender: **Edit > Preferences > Get Extensions > (the arrow, top right) > Install from Disk**,
and pick **`ns2bt-1.2.0.zip`** (the version in the name changes with each release). An **NS2BT**
tab appears in the 3D viewport's sidebar (`N`). This manual is inside it too: **Help > Open the
manual**.

Then set **one preference**: *Edit > Preferences > Add-ons > NS2BT > **HS2 install***, the game
folder (the one that holds `abdata/`, `mods/`, `UserData/`). Everything else is found from it:
the export folders, the pose library, the saved poses, the item catalogue. If you skip it, NS2BT
finds the install from the first character you import, but the Prop and Pose Browsers need it
before that. The rest of the preferences are in folds: *Studio* and *Import* open; *Working in
Blender*, *Libraries*, *Storage* and a *Testing* fold at the foot (the map, physics and texture
settings few people need) are shut until you open them (Blender remembers which). The four settings
that matter on arrival are in the first two: the HS2 install, what the Import menu opens on, the
**Texture budget** (a ceiling on the size of every imported picture, off by default; set it only if
a scene is too heavy for your card) and **New scenes start in** (the lighting method a newly
imported map starts in: Blender or Neo Studio 2; Blender by default).

**Then press *Set up***, at the top of the same preferences page. It lists what NS2BT uses and
does not ship - Rigify and Retarget - with each one's state; one press enables what
is installed and installs what is missing. Installing comes from extensions.blender.org and needs
Blender's *Allow Online Access* (Preferences > System > Network), which *Set up* never switches
on for you: the page shows Blender's own button for it when it is off. Offline, Rigify - the one
an import needs - is enabled anyway, since it ships with Blender. If you import before pressing
*Set up*, the import switches Rigify on by itself and says so in the first line of its report.

**To check the whole setup,** press *Check my setup* (under *Set up*, or in the NS2BT tab,
*Studio > Set-up check*, where the list is drawn): it lists Blender, the extension's packages,
Rigify, Blender's own FBX importer, the HS2 folder, the Studio plugin and its version, Grey's
MeshExporter and your exports, each green or red with the line that fixes it (*When something is
off*, at the end, says what it looks at). The preferences show only a one-line result and a pointer
to that list. When something is red, up to three red rows, each with its fix, also show at the top
of the **Studio** panel with a *Check again* button, and go away when everything is green.

**After updating the extension, restart Blender.** A running Blender keeps the modules it loaded
at startup, so the old code keeps running until it restarts. Reload Scripts is not enough for
everything.

**Updating from an earlier release:** close Studio and Blender, copy the new `HS2Exporter.dll` over
the old one, install the new extension zip over the old one (*Install from Disk* replaces it), and
start Blender again. Your preferences stay. Libraries you built keep working, but the pose library
wants one rebuild to sort by what each pose is (see *Libraries* below), and an export made with the
old plugin imports fine but carries no picture wrap modes: export it again to get them. The
Import menu now opens on a preset, and the default one does more than 1.1 did (see *The import
dialog*).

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
  duplicated, and your own edits and added lights are kept. The dialog has three groups: *Bring in*
  (characters, props, map, look), *Characters* (the Rigify control rig, animations, **Improved
  joints** Off / Core / Full, which starts from the Import menu's preset, and the parallel workers)
  and a closed *Mesh and textures* (subdivision, the texture budget, packing). Characters of a scene
  come in plain: the preset's other steps are for the Import character button. Every import
  (scene, character or prop) turns on Blender's **Lock Interface** (Render menu), a crash guard: the
  window cannot be edited while a render runs. A character import also raises Cycles'
  *transparent bounces* to 64 if they were lower (stacked hair cards turn into black blotches at
  Blender's default 8). Big maps import faster than before: the light linking, the sky (a much
  smaller packed picture) and the check for clothes that would cut off are quick now, and the same
  picture found in two folders is made once.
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
  NS2BT's user folder (shown at the bottom of the preferences). The **Map** box in the
  preferences' closed *Testing* fold keeps the raw hierarchy instead, turns the skips off, and sets
  whether the map collides in bakes and how near (*Collide within*, 1.5 m). A map
  imported before this came in can be sorted with **Tidy the map** on the Studio panel (it is
  greyed, with the reason, when there is nothing left to tidy; Ctrl+Z undoes a half-finished
  tidy); importing the scene again still updates it.
- **Lighting Method: Neo Studio 2 / Blender** - how the map is lit, per scene; the pressed button
  is the current one, and switching back and forth puts every value back exactly.
  - **Neo Studio 2** is what Studio drew. The map's own baked light (Unity's
    lightmaps) is seen by the camera, in reflections and through glass, but lights nothing; the
    map passes no Blender bounce on, and the sky does not light it a second time. So the room is
    Unity's baked bounce plus the live light of the scene's lamps, and the glowing surfaces glow
    at the game's strength.
  - **Blender** (the default for a newly imported scene) is the clean start for relighting by hand. The bake is off; the glowing surfaces
    and the real lights do the work (Blender samples only the surfaces the game lit with as
    lights), the sky lights everything, and Unity's trick of casting shadows only from faces that
    point at the light is off, so a relit room does not leak light through its walls.
  - The decoded bake is also written to a Shader AOV, `ns2bt_lightmap`, in both methods, for the
    compositor. The method a new scene starts in is a preference (*New scenes start in*, in the
    *Import* fold); a scene that already has one keeps it when imported again.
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
  the Import buttons, and the panel says *Studio is closed* while nothing can be taken. It waits
  while the timeline plays, while Blender is not in Object mode and while a render, bake or
  shader compile runs, then takes the export; one Ctrl+Z removes a whole watched import.
- **Wardrobe** - change a character's clothes, hair and accessories, or load an outfit card,
  without exporting the character again. Open it once from **Libraries** (it builds itself), then
  double-click an item in the Asset Browser's **NS2BT Wardrobe** library, or use the
  **Wardrobe** section of the deck's **Clothes** page (*Change*, *Remove*, *Add accessory*).
  Studio must be open with the plugin. Studio dresses the character - in the item's own
  colours - and sends only what changed; the pose and everything else stay as they are. If the
  character is not in the open scene, Studio adds it from the card saved with its export (exports
  from before the wardrobe have none: export the character once more). A character linked from a library file changes
  in that file. A swapped part now gets the finishing steps the import gave the character (fitting
  to the body, the hat cut, the joint weights, the hair net, fur, and the bake if the character is
  baked), new hair keeps the wearer's own colour and material, and swapped hair gets its physics
  numbers worked out again. Outfit cards are listed on their own, under **NS2BT > Outfits**
  (Women / Men), by the name saved in the card. Exports made for a swap hard-link the picture
  files that did not change, so a swap costs little disk.
- **Export for game (glTF)** - in the character's *Reuse this character* panel and under
  *File > Export*: every material baked to base colour, normal and roughness pictures, and the
  character written as one `.glb` (skin, deform bones, shape keys) for a game engine. Minutes,
  since every material is baked; its materials in Blender are left as they are.
- **A character in more than one scene** - save the character's `.blend` once it is set up, and bring it
  into any scene with Blender's own *File > Link* or *Append* (or mark it as an asset: *Reuse
  this character* > *Mark character as asset*). NS2BT does not manage this for you.
- **Prop Browser** / **Pose Browser** / **Expressions** / **Characters** - every Studio item,
  pose, HS2PE expression and character card in Blender's Asset Browser, all under one top
  catalog, **NS2BT** (*NS2BT > Poses*, *Wardrobe*, *Anims*, *Expressions*, *Characters*,
  *Outfits*). Each builds itself the first time it is opened from **Libraries** (the Characters
  library waits for its own *Build characters* button), and again when Studio's list has changed
  since. *Update* (writes only what changed), *Rebuild everything*, *Check for changes* (shows
  what an Update would do without writing) and *Measure size on disk* are in the preferences'
  *Libraries* fold. A library builds in a second, hidden Blender, with progress in the status bar,
  so a hung build costs the build and not your session (one with no progress for five minutes is
  stopped). The switch *Update libraries by themselves* (off until you tick it, and off again at
  every start) keeps the libraries you have built up to date when Studio's lists change. The
  expressions are filed by head variant with the lip-sync set apart; their names come from a
  file NS2BT writes the first time (`face_names.json`, in NS2BT's user folder, or under the
  library folder's *Faces* once you set one) which you can edit; *Save this face* on the deck's
  Presets page keeps a face of your own under *Mine* (it keeps the face points, the tears and,
  if you like, the gaze too), and *Render previews* gives them the character's face as pictures.
- **Expressive faces** - fifteen ready-made expressions (Smile, Grin, Smirk, Stern, Furious, Sad,
  Sad (deep), Crying, Surprised, Shocked, Disgusted, Contempt, Skeptical, Laughing, Flirty) in the
  Expression Browser under *Expressive*. They need nothing from the game folder; the character's
  sex picks the men's or women's numbers. The *Strength* slider on the Presets page scales the next
  face you wear: 1 is the face as it is, above 1 goes past it, up to each dial's limit. *Expressive
  pictures* renders their previews.
- **Characters** - every Honey Select 2 character card under `UserData/chara/female` and `/male`,
  listed by the name and sex saved in the card, with the card's own picture. Double-click one (or
  right-click > *Export from Studio and import*) and Studio, which must be open with the plugin,
  adds the character, exports it and removes it again; Blender then imports it with the preset
  chosen in Preferences > Import and that person's character rules, if you have any. With the
  default preset (Blender Evolve) the import includes the Bake to PBR step, which takes several
  minutes during which Blender does not answer. It waits while Blender is in Edit mode, playing or
  rendering.
- **The NS2BT library folder** (*Preferences > Libraries*) - one folder where everything NS2BT
  builds or receives as a library lives, in fixed subfolders (*Props*, *Poses and Animations*,
  *Wardrobe*, *Faces*, *Characters*). Studio's plugin follows it: F10 > *Record Current*, *Record
  All* and scene recordings write their animations into the same folder, and the F10 menu says
  which. Empty (the default) changes nothing: every library keeps its old place. A library's own
  folder setting, when set, still wins. Libraries already built elsewhere stay there until you
  build them again or copy the folders.
- **Poses** are sorted by what each pose is (*Standing*, *Sitting*, *Kneeling and crouching*,
  *Lying*, *Action and fight*, *Intimate and pairs*, and *Unsorted for review*), men and women
  apart; a pose the sorter is unsure of carries the tag *check*, and a pose that suits both sexes
  is listed under both. *Pose sort > By pack folder* gives the pack folders instead, and *Top
  pack* keeps one pack of your choice (named by its folder) as a top group of its own. Your own
  corrections go in `overrides.json` in the library folder: per pose (catalog, sub-catalog, sex,
  name, tags, suits both) or per pack. The sorted library needs one rebuild after the update.
  VNGE pose cards and zipped pose packs are read as poses too.
- **Anims** - every animation in Studio's Anim menu, sorted by what it is (*Idle and waiting*,
  *Walk, run, move*, *Gestures and reactions*, *Emotes and acting*, *Sit, sleep, floor*, *Daily
  actions*, *Dance*, *Fight and weapons*, *Poses as clips*, *Intimate and pairs*, *Unsorted*);
  *Anim sort > By Studio group* gives Studio's own groups. It
  needs Studio to have been opened once with the plugin (it writes the list). Double-click
  one with a character selected to bake it onto the character from the current frame, on its Rigify
  controls; one not recorded yet is recorded through the running Studio first. A clip made for the
  other sex is refused, in plain words. To have them all
  without Studio, press F10 → *Record All Animations* in Studio once (it can be stopped and picks
  up where it stopped).

**The import dialog** opens on a **preset**, one choice that sets every other option for this import
(*Preferences > Import > The Import menu opens on* picks which one it starts on):

- **Blender Evolve** (the default) is the character with NS2BT's upgrades: richer skin (tone, light,
  detail, veins, mouth, a pupil size, lids that follow the eyes, clearer tears), the hair kept out
  of the body and off the chest and lying on the clothes, clothes fitted to the body, joints that
  keep their volume (**Improved joints: Full**), 23 face points, a tongue rig, and fur turned into
  real strands. It also ticks **Bake to PBR (several minutes)**: at the end of the import every
  material is baked to plain pictures, which makes the character cheap to render. Blender does not
  answer while the bake runs. Untick it to keep the live shaders (the bake is also a button on the
  deck's Attitude page, any time).
- **NS2 Copy** is the character as Neo Studio shows it, with NS2BT's own shaders and rig and
  nothing added. No bake. It is the closest to what version 1.1 gave.

Under the preset sit two groups. **This character** holds the choices a preset never makes for you:
*One head of hair* (one hair shader for the whole head), *Fit broad areas too*, *Accessories that
bend with the body are clothing*, *Hair over the chest*, *Hair meets the clothes* and *Head follows
the neck*. **Custom (this import only)** is closed; it holds every other option in groups (pose and
rig, skin and hair, clothes and accessories, mesh and textures, and a closed *Troubleshooting*
group), its title counts how many differ from the preset, and *Back to the preset* puts them
back. A change under Custom is for that import only; the preset is the memory. **Skin detail** is
how strongly pores and skin relief show (0 smooth, 1 the game's); the deck changes it later.
Under *Troubleshooting*: face morphs, triangles to quads, the eye parts, removing unused shape keys
and **Character units**; each is right for nearly every import. Character units (on) brings the
character in at its real height, 1 Blender unit = 1 metre, and the report gives the height in cm; off keeps
Studio's own scale, about ten times life size, and is only for matching coordinates read out of
Studio - the materials' light scattering, the gaze targets, Mixamo retargeting and Rigify's root
widget assume metres. The **Texture budget** preference is a ceiling for every import; the dialog
says so when it is in force. While an import runs, the status bar names each step and the time;
there is no Cancel.

**Character rules.** If you keep a file of rules by character name (*Preferences > Import >
Character rules file*: *Make my rules file*, *Open the file*, *Check again*, and a *Test a name*
field that says which row would match), the import applies the row that matches: the tick boxes
under *This character*, the skin layers, the nipple sliders and a note. A name no row matches is
imported as it is. With no file nothing changes.

## 4. Working on a character: the deck

**Deck > Open Deck** (sidebar) puts NS2BT's control surface in the viewport: drag it by its title,
resize it from the bottom-right corner, hover a control for what it does. **Open control window**
gives it a window of its own for a second monitor. It acts on the selected character. The pages:

- **Face**, **Presets**, **Pose** - the character's face dials, expressions and saved faces, and posing
  (FK / IK on the Rigify rig).
  - **Face** also holds the **Face points** (23 handles that ride the skin, with *Reset*, *More
    points* and *Linked sides*, which is Blender's X-axis mirror for this character) when the
    character was made with them.
  - **Presets** has the **Strength** slider and the *Expressive pictures* and *Render previews*
    buttons (see *Expressive faces*).
  - **Pose** works on a rig built with Rigify's posing rules: joints only rotate, with three detail
    levels (Body, Detail, Shape), a turning handle at each elbow and knee, a ring across each
    joint, left in blue, right in red and the middle in yellow, and four selection sets (Body,
    each hand, Face). *Lock joints and set handles* brings a rig made earlier up to date.
    **Improved joints** (Off / Core / Full, from the preset) adds hidden half-way bones that keep
    the volume of a twisting forearm, hip or shoulder; Full adds the thigh and upper-arm twist,
    the knee and the elbow, a collarbone that rises with a lifted arm (*shoulder follow*) and a
    chest follow. A hidden bone above the head holds a master slider and one per region; at 0 the
    skin is exactly the game's. *Hands* has 26 hand poses (at rest, holding, open, closed,
    gestures) with an **Amount** slider per hand, *Save as a hand pose* and delete; poses you saved
    yourself are not touched. **Part of a pose** (a closed row) applies a library pose to only some
    of the body (arms, legs, hands, spine and head, either side) by an amount from 0 to 100 percent.
    A library pose keeps the character's own height, and applies much faster than before.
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
  is picked again. A body mod's belly chain is left to the animation. Also on this page: a
  *Hair clipping* fold - **Keep hair out of the body** (the hair net), **Keep hair off the chest**,
  **Hair rests on the clothes** (hair lies on the garments it falls on) and **Keep hair out of
  clothes** (with a *Which clothes* list, one row a garment: Auto, On, Off); **Show chain bones**
  (the bones physics moves); **Direct hair** (one handle that pushes every hair chain by hand); and
  **Capsules in playback**. The Physics tab in the Properties editor has two closed *Start here*
  panels (cloth, hair) that number the steps, and **Derive hair settings**, which works a
  character's hair numbers out from the hair's own shape. *Show hair net while working* (a scene
  setting, off) draws the net in the viewport; renders always keep it. Every garment on cloth now
  uses collision quality 3.
- **Attitude** - where the character's eyes look (**Gaze**), the game's Attitude sliders, and **Skin
  detail**. The sliders now also include **Pupil size**, **Tears**, **Blush**, **Skin gloss**,
  **Wetness** and, with *Lids follow the eyes*, **Face follows**. They write their values straight
  into the materials (no drivers); a file made by an older NS2BT offers **Update materials** and
  **Update keys** to bring it across. **Make local** appears when the character comes from a
  library file: it makes its own materials and meshes local, with Blender's own Make Local. The
  page also holds **Bake to PBR** (and **Back to live materials**), **Clothes to live** (puts the
  clothes back on live materials for wet scenes while skin, hair and face stay baked), the
  upgraded-skin buttons (*Add* / *Take off*), and the **Tongue rig** tick. The upgraded skin has
  its own layers: tone, light, detail, veins and mouth.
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
  change the dials). The mesh the cloth runs on is always in the viewport as a wire and cannot be
  clicked; **Select cage** makes it the active object, so Blender's own Cloth panel shows it, and
  **Back to garment** gives you the garment again. The page lists what is worn first, in folds,
  with these tools:
  - **Check fit** (shown as **Re-check** once a record exists) moves out a garment that clips the
    skin; *Clips: N of M fixed* says how it went, and **Fit broad areas too** does the large flat
    areas as well. An import with *Fit clothes to the body* ticked (Blender Evolve) does it for you.
  - **Layer** says which layer a garment lies in (Blender's search list); a garment over another
    stands further out.
  - **Hold out** keeps the body from poking through a garment.
  - **Stays** (and a small pin at the end of the Accessories row) keeps an item on the character
    through outfit changes, *Remove all* and clothing states.
  - **Unsettle** undoes **Settle all**.
  - **Nipples under clothes** (shown when a top or bra is worn): two sliders, *With a bra* and *Top
    only*, 0 to 100 percent, where 0 is exactly the game's shape; remembered per character in the
    rules file.
  - **Hats**: with *Hide hair under hats* on (the default, in *Preferences > Working in Blender*),
    the hair is cut live where a hat covers it, by a Geometry Nodes modifier called *NS2BT Hat Cut*,
    with a soft edge near the brim, so the cut follows the hat when you pose it; nothing is edited,
    and no hat means no change.
  - **Cloth you add collides with** (an import option under *Custom > Clothes and accessories*):
    Nothing, a light proxy or the full body, for cloth you add by hand.

## 5. The import report

**Character > Import report** shows what needs attention after an import, in plain words (or
*Nothing needs attention*), and how many more lines of detail the importer's log has; **Show log in
the Text Editor** writes the whole log into a text block, needs-attention lines first. Every import
writes what it did into that report, and the same as a file:
**`<name>_import_report.log` in NS2BT's own user folder** (`import_reports`, never in your Export
folder; the panel names the path and opens it). A scene import
writes `scene_import_report.log` there (and the *NS2BT Scene Report* text block),
and each of its characters writes its own. If a file `signed_off_plugins.json` is in that same user folder (written by hand: `{"plugins": {"<plugin id>": "<version>"}}`, the Studio plugins your exports were made with), an export made with a different set of Studio plugins gets one needs-attention line saying which differ; with no file nothing changes. Every import also checks the export itself: one that does not pass is still imported, with an *export check* line naming the reasons. The file is written even when an import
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
the zip (empty: NS2BT's report folder, `import_reports/<export name>/` in NS2BT's user folder, the same place as the import report; NS2BT 1.1.0 saved it next to the export). **Make the zip** writes `NS2BT_report_<name>.zip` there,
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

A folder that cannot be written to sends the zip to the temporary folder, and the message says
where.

The lines that mean something is wrong are at the top of the report:

- *"versions: this export was made by plugin 0.9.0; this add-on expects 1.0.x to 1.2.x - re-export
  from Studio after updating the DLL"* - the Studio plugin that wrote the export is not the one this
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

- *"... is not exported"*, *"has no export folder"*, *"did not export (see the console)"* - Studio
  could not export that subject. It is named, not silently dropped. Export it again, or check the
  Studio log. (Studio's F10 menu now says so too: *Scene exported: X of Y character(s)*, not just
  done.)
- *"... uses N part(s) from mods this install does not have"* - the character's card names mods
  that Sideloader dropped (a zipmod you removed), so a part such as a brow may be missing. The
  line names the mods.
- *"textures: memory - ..."* and *"textures: the .tx cache holds ..."* - what the import's pictures
  cost in memory, and where the `.tx` cache is and how big. Useful when a scene is heavy.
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
- **An export, or a request from Blender, only moves when I click back into Studio.** Graphics
  Settings' *Run in background* is set to *No*, which stops Studio whenever it is not in front.
  Set it to *Default* (see *Idle mode*, section 1).
- **An import takes minutes and Blender does not answer.** The Blender Evolve preset ticks *Bake to
  PBR (several minutes)*. Untick it on the dialog, or choose *NS2 Copy*, to skip the bake; the bake
  is a button on the deck's Attitude page whenever you want it.
- **The fix you just installed does not show.** Restart Blender (for the extension), or check the
  build stamp in `LogOutput.log` (for the plugin).
- **An export fails at once.** Grey's MeshExporter is missing or failed to load. Check
  `LogOutput.log` for `HS2MeshExporter`.
- **Blender crashes during a render.** Check the Windows event log for a GPU driver reset before
  suspecting NS2BT. A scene with seven characters is texture-heavy for EEVEE: the scene import's
  *Texture budget* at 4096 px took one from 10.5 GB of textures to 6.3 GB, a change no one can see
  (set it in *Preferences > Import*; it caps every import, and the import dialog says so while it
  is in force).
- **Nothing works, or something basic is missing.** Open *NS2BT tab > Studio > Set-up check* and
  press **Check my setup** (the add-on's preferences have the button too, and a one-line result). It
  looks at, and does not change: the Blender version (5.2 or later), the packages the extension
  bundles (UnityPy, msgpack), Rigify, Blender's FBX importer (looked up, never run), the **HS2 install** folder (the preference, or the folder
  the last import came out of), the Studio plugin - found by looking for `HS2Exporter.dll`
  under `<HS2>\BepInEx\plugins`, its version read from the file and set against the range this
  add-on reads - Grey's MeshExporter, and whether the game's `Export` folder holds an export.
  Each line is green or red, red with the one line that fixes it. It runs when you press the
  button, never while the panel draws.
- **Something else is wrong.** Press **Send a report** (*The import report*, above) and attach the
  zip to a GitHub issue.
