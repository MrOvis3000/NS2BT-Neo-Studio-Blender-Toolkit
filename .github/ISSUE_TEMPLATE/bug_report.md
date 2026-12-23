---
name: Bug report
about: Something went wrong exporting from Studio or importing into Blender
title: ""
labels: bug
---

**What happened**
<!-- What you did, and what went wrong. A screenshot helps. Missing textures? Check the viewport
is in Material Preview (press Z) - Solid view shows flat colours and no textures. -->

**What you expected**

**Please attach**
- **The zip from *Send a report*.** In Blender: *NS2BT tab > Help > Send a report* (also under
  *Character > Import report*). Type a sentence, press *Make the zip*, and drag the
  `NS2BT_report_<name>.zip` it saves into this box (Blender opens its folder for you; NS2BT 1.1.0
  saved it next to the export). It holds the import
  report, the export's JSON files, your NS2BT, plugin and Blender versions, your system and
  the settings the import used - no pictures, textures, meshes or characters, and your home
  folder is written `~`. (`SUMMARY.txt` inside it shows what it holds.) It works after a
  failed import too.
- For an export problem, one that happens in Studio: **`LogOutput.log`**, in the HS2 folder
  itself: `<HS2>\BepInEx\LogOutput.log`.

**If you cannot use *Send a report*** (NS2BT 1.0.0 does not have it), attach from the export
folder, the `<timestamp>_<name>` folder in `<HS2>\Export\`:
- the import report: use *Character > Import report > Show log in the Text Editor* (*Whole report in the Text Editor* in 1.0.0) and paste
  the text block *NS2BT import report - <name>*, or for a failed import the system console
  (*Window > Toggle System Console*); NS2BT 1.1.0 wrote the file
  **`<name>_import_report.log`** next to the export (in the `<timestamp>_<name>` folder), and NS2BT 1.2 and later writes it in NS2BT's own user folder,
  `import_reports/<the export folder's name>/` (the path is shown under *Character > Import report*; a scene import: `scene_import_report.log`);
- **`<name>_export.json`** (it lists what the exporter worked around);
- for a material or texture problem, **`<name>_materials.json`** (each material's shader and
  texture files - no pictures);
- and say your NS2BT version (*Edit > Preferences > Add-ons > NS2BT*, or `LogOutput.log`'s "NS2BT
  HS2 Exporter" line), your Blender version, and your HS2 setup (BetterRepack? which shader packs?).

Please don't attach characters or textures you don't have the rights to share.
