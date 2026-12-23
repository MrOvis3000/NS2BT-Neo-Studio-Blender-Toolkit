# NS2BT - Neo Studio 2 Blender Toolkit

Take a Honey Select 2 **StudioNEO V2** scene into **Blender** (5.2 or later, tested on 5.3):
characters posed where Studio had them and rigged with Rigify, their materials rebuilt from what
Studio exported, hair and body physics running on the game's own numbers, and the props, cameras,
lights and map around them.

**Version 1.2.0 · Windows 64-bit · Blender 5.2 or later**

**[Download the latest release](https://github.com/MrOvis3000/NS2BT-Neo-Studio-Blender-Toolkit/releases/latest)**
(`NS2BT-1.2.0.zip`, both halves in one zip)

---

## What it does

NS2BT has two halves. A **Studio plugin** exports from the running Studio (press **F10**), and a
**Blender extension** imports what it exported. They share nothing but the export folders.

- **Characters** arrive at their real height, posed as in Studio and bound to a Rigify control rig
  (FK and IK). Their materials are rebuilt from the values Studio's shaders actually used, with
  Hanmen's Next-Gen shaders understood in detail. Face expressions, gaze and the game's Attitude
  sliders come across as controls.
- **Two import presets.** *Blender Evolve* (the default) adds NS2BT's upgrades: richer skin, clothes
  fitted to the body, joints that keep their volume, face points, a tongue rig, fur as real
  strands, hair that stays out of the body and lies on the clothes, and an optional **Bake to PBR**
  (several minutes) that makes the character cheap to render. *NS2 Copy* is the character as
  Neo Studio shows it, nothing added. A rules file can set the per-character choices by name.
- **Physics** is the game's own. Every dynamic-bone chain (hair, breasts, skirts, tails, ears) is
  re-simulated in Blender from the numbers the character had in Studio. On top of that:
  - body types: Average, Muscular, Soft, or the game's own;
  - a soft body for thighs, hips and arms, and flex (muscle and fold shaping), both on for new
    imports and switched off in the add-on preferences;
  - Blender cloth for any garment;
  - Blender's own force fields (Wind, Force, Vortex, Turbulence, Drag, Harmonic) move the hair,
    clothes, ears and tails, and Collision objects hold them off, including the nearby pieces of
    a map when you Bake.
- **Scenes** bring every character, prop, camera and light, and the map, with the render
  settings it needs (reflections, a large shadow pool, dense foliage). The map arrives sorted
  (Structure, Furniture, Lighting, Decor, Glass, Sky) under one root, with its own baked light
  on each piece and a *Lighting Method* switch: Blender (the default, to relight by hand) or
  Neo Studio 2 (as Studio drew it). Importing the same scene again updates it in place and keeps
  your own edits.
- **Live with Studio:**
  - *Watch for Studio exports* imports whatever Studio exports as it lands.
  - Six libraries in Blender's Asset Browser: Studio's props, poses (sorted by what they are),
    animations (sorted by type), expressions (with fifteen built-in expressive faces), wardrobe and
    outfits, and your HS2 character cards (the Characters library, imported through the running
    Studio). One *NS2BT library folder* can hold them all, and libraries update item by item.
  - The Wardrobe changes a character's clothes through the running Studio without re-exporting the character.
  - Studio's animations are recorded and baked onto the rig.
  - **Idle mode:** Studio draws about 5 frames a second while it is not the window in front and
    nothing is running, so it stops using your graphics card while you work in Blender, and it
    gives its memory back after each request from Blender.
- **The deck** is a control panel inside the viewport for the selected character. Its pages cover
  face (with face points), presets, pose (improved joints, hand poses, part of a pose), animations,
  physics (hair net, hair on the clothes), attitude (skin, eyes, tears, bake) and clothes (fit
  check, layers, hat cut), each with hover help.

## What you need

| | |
| --- | --- |
| Honey Select 2 with **BepInEx 5.4**, **IllusionModdingAPI** and **Sideloader** | A BetterRepack install has all three |
| **Grey's HS2 MeshExporter** (`BepInEx\plugins\HS2MeshExporter\`) | Required: NS2BT drives it to write the FBX. An optional part of BetterRepack |
| **Blender 5.2** or later, Windows 64-bit | Tested on 5.3 and checked on the 5.2 LTS; it will not install on 4.x |
| XUnity AutoTranslator, AdvancedItemSearch | Optional: English item names and pictures in the Prop Browser |

## Install

1. **Studio plugin.** Close Studio. Copy the zip's `Studio\BepInEx` folder into your HS2 folder
   (the one that holds `abdata`), merging folders. Start Studio and check
   `BepInEx\LogOutput.log` for *"NS2BT HS2 Exporter 1.2.0 ... ready. Press F10 ..."*. The plugin
   slows Studio to about 5 frames a second while it is not in front and nothing is running (idle
   mode; the manual explains it and its three settings, in F1 under *Idle mode*). Keep Graphics
   Settings' *Run in background* at Default or Yes.
2. **Blender extension.** In Blender: *Edit > Preferences > Get Extensions*, the arrow at the top
   right, **Install from Disk**, and pick `Blender\ns2bt-1.2.0.zip` from the zip.
3. **Two settings.** In *Edit > Preferences > Add-ons > NS2BT*:
   - set **HS2 install** to your HS2 folder;
   - press **Set up**, which switches on Rigify (it ships with Blender).

   To see that everything is in place, open *NS2BT tab > Studio > Set-up check* and press
   **Check my setup**: it lists Blender, the add-on's packages, Rigify, the HS2 folder, the plugin
   and its version, and your exports, each green or red with the line that fixes it.

## First use

1. **In Studio**, press **F10**:
   - **Export Scene** exports the whole shot: characters, props, map, cameras and lights.
   - **Export Characters** exports every character, one folder each.

   Exports land in `<HS2>\Export\`.
2. **In Blender**, press `N` in the 3D viewport and open the **NS2BT** tab. Use **Import scene**
   and pick the `<time>_scene_<name>` folder, or **Import character** and pick a character's
   folder.
3. **Deck > Open Deck** puts the character controls in the viewport.
4. Every import writes a report: *Character > Import report*, and the same as a file,
   `<name>_import_report.log`, in NS2BT's own user folder, never your Export folder (a scene import:
   `scene_import_report.log` there, and the *NS2BT Scene Report* text block).
   Anything it could not do is named there, most important first, and the first line says so when
   the Studio plugin that wrote the export is not the version this add-on expects.
5. Materials show in **Material Preview** (`Z`) or a render; Solid view draws flat colours.

The full manual is inside Blender: **NS2BT tab > Help > Open the manual**.

## Updating

Update both halves, because they are released together. Close Studio and replace
`HS2Exporter.dll` (and `NS2BT_ShaderProperties.txt` beside it) with the ones from the new zip's
`Studio\BepInEx` folder: the Studio plugin's DLL is not updated by the Blender extension. In
Blender, install the new zip over the old one, then **restart Blender**: a running Blender keeps
the code it loaded.

Coming from 1.1.0, three things to know. The new add-on still reads exports from an old DLL, but
idle mode, the memory release, the Characters library, outfit requests and the picture wrap modes
need the new one, so replace both. New imports use the *Blender Evolve* preset, which bakes the character to PBR by default
(several minutes); pick *NS2 Copy* or untick **Bake to PBR** on the import dialog if you would
rather not wait. Characters you exported before need exporting again to get the new texture wrap
modes. The full list is in the changelog.

## Known limits

- Built and tested against Hanmen's Next-Gen shaders and the mods of one HS2 install. A material
  on a shader NS2BT has never seen comes in plain, and the import report names the shader.
- Big scenes are texture-heavy. If a render crashes Blender, set a **Texture budget** of 4096 in
  the add-on preferences (Import).
- A character import under Blender Evolve takes minutes, mostly the PBR bake. The progress bar
  and the status line say where it is.
- Idle mode lowers Studio's frame rate while it is in the background. It was measured on one
  machine; if Studio misbehaves in the background, turn it off in F1 (*Idle mode*).
- These have had the least testing, so reports on them are especially welcome:
  - the Wardrobe and the Characters library;
  - prop physics;
  - *Record All Animations*;
  - the glTF game export;
  - *Watch for Studio exports*;
  - linking one character into several scenes;
  - garments on cloth.

## Reporting a problem

Open an issue on GitHub (*Issues > New issue > Bug report*) and **attach the zip that *Send a
report* makes**. It holds what most problems need, so you do not have to find anything.

1. **Look at the viewport first.** Missing textures? Check that the 3D view is in Material Preview
   (press `Z`): Solid view shows flat colours and no textures.
2. **Press *Send a report*.** In Blender: *NS2BT tab > Help > Send a report* (it is also under
   *Character > Import report*, and on the deck while it says *No character*). Type a sentence about what went wrong and press *Make the zip*.
   Blender writes `NS2BT_report_<name>.zip` in NS2BT's report folder (`import_reports/<export name>/` in NS2BT's user folder, beside the import report; NS2BT 1.1.0 saved it next to the export), opens that folder and tells you
   the path. It works after a failed import too, when there is no character to select.
3. **Attach that zip to the issue:** drag it into the box.
4. **For an export problem,** one that happens in Studio before Blender, attach
   `<HS2>\BepInEx\LogOutput.log` too.

What is in the zip: the import report, the export's JSON files (`<name>_export.json`, what the
exporter worked around, and `<name>_materials.json`, each material's shader and texture names),
the versions of NS2BT, the Studio plugin and Blender, your system and graphics card, the settings
the import used, your sentence, and whether the viewport was in Solid view. **No pictures,
textures, meshes or characters are ever in it**; a file that is too big is left out and the
zip's `SUMMARY.txt` says which. Your home folder is written `~` and email addresses are removed, so
the zip has nothing private in it. Open `SUMMARY.txt` to see for yourself.

Nothing is working at all? *NS2BT tab > Studio > Set-up check > Check my setup* lists what is
missing (Blender, Rigify, the HS2 folder, the plugin and its version, an export), with the line
that fixes each. The zip carries that list too.

NS2BT 1.0.0 has neither *Send a report* nor the report file: update, or copy *Character > Import
report > Whole report in the Text Editor* into the issue instead (for a failed import, the system
console: *Window > Toggle System Console*), with `<name>_export.json` from the export folder.

Please don't send characters or textures you don't have the rights to share; the zip never holds
them.

## Credits

- **Grey**, whose HS2 MeshExporter writes the FBX NS2BT builds on.
- **Hanmen**, whose Next-Gen shaders NS2BT reads the parameters of.
- **BepInEx**, **IllusionModdingAPI** and **Sideloader**.
- **UnityPy** and the other bundled Python packages; each one's licence is in the extension.
- Blender's **Rigify**.

NS2BT is free to use. Please link to this page rather than re-uploading the zip, so everyone gets
the fixes.
