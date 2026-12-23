# Changelog

## 1.2.0 - 2026-12-23

The Import menu now opens on a preset that adds NS2BT's upgrades, Studio stops using your graphics card while you work in Blender, there is a sixth library (Characters) and one library folder, and the rig, the clothes and the hair got a long round of work. Big scenes import much faster.

**Updating:** replace both halves. Close Studio and copy the new `HS2Exporter.dll` (and `NS2BT_ShaderProperties.txt` beside it) over the old ones, install the new zip in Blender, then restart Blender. The add-on still reads exports from the 1.0 and 1.1 plugins, but idle mode, the memory release, picture wrap modes, the Characters library and outfit requests all need the new plugin, and picture wrap modes also need the character exported again. Rebuild the pose library once (see *Changed or removed*).

### Headlines

- **Import presets.** *Import character* opens on **Blender Evolve** (NS2BT's upgrades) or **NS2 Copy** (the character as Neo Studio shows it, nothing added). Blender Evolve gives upgraded skin, clothes fitted to the body, joints that keep their volume, face points, a tongue rig, fur as real strands, hair that stays out of the body and lies on the clothes, and a **Bake to PBR** tick box. A *This character* box holds the choices a preset never makes for you, a closed *Custom* drawer holds every other option, and an optional rules file sets them per character name.
- **Idle mode: Studio stays quiet while you work in Blender.** When Studio is not the window in front and nothing is running it draws about 5 frames a second instead of keeping your graphics card busy. It runs at full speed during an export, a recording and requests from Blender. Studio also gives its memory back after each request from Blender.
- **A sixth library and one library folder.** The **Characters** library lists your HS2 character cards and imports one through the running Studio. *NS2BT library folder* puts every library in one place, and Studio's plugin records animations there too. Libraries now **Update** item by item, show what an Update would do (*Check for changes*), build in a hidden Blender with progress, and can update themselves.
- **Poses and animations sorted by what they are.** *Standing*, *Sitting*, *Lying*, *Action and fight* and so on, men and women apart, instead of by pack. Hand poses grow from 16 to 26, **Part of a pose** applies only the arms, legs, hands, spine or head of a pose by an amount, and fifteen **Expressive faces** come built in.
- **A rig that keeps its volume.** Rigify controls are restyled (a ring across each joint, blue left, red right), **Improved joints** add half-way bones where the game's skin collapses, and upper arms and thighs carry their twist.
- **Clothes and hair.** Garments are checked and moved out of the skin (**Check fit**), a garment can be told which **Layer** it lies in, and hair is held out of the body, off the chest and on the clothes. Hats cut the hair live.
- **Big scenes import much faster.** A scene with a very dense object used to run over 20 minutes in one step; it takes seconds now. The sky picture is 7 times smaller, light linking is no longer quadratic, and the same picture in two folders is made once.

### Changed or removed - check these

- **A fresh import now does more.** The Import menu opens on *Blender Evolve* (set the one it opens on in *Preferences > Import*). It ticks **Bake to PBR (several minutes)**, and Blender does not answer while the bake runs. Untick it, or choose *NS2 Copy*, which is the closest to what 1.1 gave. Options set under *Custom* are for that import only.
- **New scenes start in the Blender lighting method,** not Neo Studio 2. The preference is renamed *New scenes start in* (it was *Lighting Method*). A scene that already has a method keeps it.
- **Studio slows down when it is not in front** (idle mode). Turn it off in F1 under *Idle mode*, or raise the frame rate there. Graphics Settings' *Run in background* must not be *No*.
- **Reports moved.** The import report and the *Send a report* zip are written in NS2BT's own user folder (`import_reports/<export name>/`), not beside the export. The panel names the path and opens it.
- **Every import turns on Lock Interface** (Render menu; a crash guard, so the window cannot be edited while a render runs). A character import raises Cycles' transparent bounces to 64 if they were lower, and lowers EEVEE's viewport samples from 16 to 8 if they were still 16.
- **The Attitude sliders write their values straight into the materials,** with no drivers. A file made before shows *Update materials*, and *Update keys* if you keyed the sliders by hand. The smile and anger dials and the Blush follow dials are gone.
- **The pose and animation libraries sort by type by default.** *Pose sort > By pack folder* and *Anim sort > By Studio group* (*Preferences > Libraries*) give the old order back. The pose library needs one rebuild.
- **Outfit cards have their own catalog,** *NS2BT > Outfits*, split by sex and named by the name saved in the card; they are no longer in *Wardrobe*. The *Original outfit* button is gone.
- **Renamed:** *Keep* is *Stays* (on an accessory) and *Keep out* is *Hold out*; *Lock joints and set poles* is *Lock joints and set handles*; *Render pictures* is *Render previews*; *Studio animations* is *From Studio*; *Hide hair and head through hats* is *Hide hair under hats*. The sidebar *Cloth* panel is gone (its tools are on the deck's Clothes page).
- **Hats cut the hair live** with a Geometry Nodes modifier (still on by default) instead of hiding the hair and skull that break through. The cut follows the hat when you pose it; nothing is edited.
- **Hand poses were redone:** 26 instead of 16, with new names and shapes, and five of the old ones dropped (*Limp*, *Resting on a thigh*, *Hanging off an armrest*, *Relaxed half-curl*, *Holding a mug or cup*). Hand poses you saved yourself are untouched.
- **A library pose keeps the character's own height,** and a pose that covers the arms sets the shoulder follow to 0 so it lands as authored. A clip made for the other sex is refused.
- **Worn smoothing is on by default again,** and smooths a patch around each nipple instead of the whole body under the garment. (1.1 started a garment with *Worn* off.) Every garment on cloth now uses collision quality 3.
- **Long hair hangs a little differently:** a long chain with almost no pull of its own gets real gravity, and a pulled chain stays close to the drawn style. *Show hair net while working* is a scene setting, off by default; renders always keep the net.
- **Tears look different:** a clearer film with a wet highlight. A file made before keeps its own copy until updated.
- **Rigify controls look different** (rings, side colours, a turning handle at each elbow and knee in place of the draggable pole target), and four selection sets are added.
- **Preferences are re-folded** (*Studio*, *Import*, *Working in Blender*, *Libraries*, *Storage*, and a closed *Testing* fold). The *mods/* folder setting is gone: NS2BT reads it from the HS2 install. *Texture budget* is now one ceiling for every import, set in *Preferences > Import*.
- **The Studio plugin no longer has the setting *Also write the NS2BT FBX*** (NS2BT only ever used the FBX Grey's MeshExporter writes).
- **Studio's F10 menu says what happened:** *Scene exported: X of Y character(s)*, not just done, and a character that did not export is marked in `scene.json` and named in the import report.

### Fixed

- A scene with a very dense UV layout no longer sends the invisible-clothes check into a 20-minute run; it finishes in seconds and names any material it skipped.
- Pictures of materials with a colon in their name are written now (mod materials lost them).
- Pictures keep the wrap mode the game used (clamp, mirror, repeat), so a clamped picture no longer bleeds across its edge. Needs a re-export.
- A part lost to a zipmod you removed is reported (*uses N part(s) from mods this install does not have*) instead of vanishing quietly.
- Studio's memory no longer climbs request after request; it falls back after each one.
- Hair and eyelashes keep their strand direction through *Bake to PBR*; dark patches on baked garment normals and blurry, finely tiled garments are gone.
- Hair that tilted one way and blotched, because a bump map was stored with the wrong flat level, is decoded correctly.
- Arms and legs no longer draw black in Solid view, and the tear sheet no longer draws a black patch.
- Hair no longer pokes through a hat or sinks into a collar after stepping back through frames, and a swapped hair keeps the game's bone direction instead of pointing 120 degrees off.
- Knees and elbows no longer kink on a deep twist; a partial pose carries the twist bones with their limb.
- A library pose no longer takes minutes to apply (one measured case: 945 seconds down to 1.2), and it no longer zeroes the character's own height.
- Saving or deleting a hand pose can no longer wipe the pose file; a prop conversion no longer deletes the old copy before the new one exists; a library build that was refused no longer reads as success.
- Parallel import workers no longer lose each other's cache entries or fail in a stock Python environment, and a worker that hangs is stopped after 15 minutes and its character built in your session.
- A wardrobe part with no mesh no longer takes things off, a part that fails to go on says what had come off, and mirrored animation clips no longer flip the hands from frame to frame.
- Studio's export steps no longer stay switched on after an error.

### Also new

- **Upgraded skin** with its own layers (tone, light, detail, veins and mouth), *Add* and *Take off* buttons on the Attitude page, a **Pupil size** slider, **Lids follow the eyes**, and **Nipples under clothes** sliders (*With a bra*, *Top only*).
- **Face points:** 23 handles that ride the skin, with *Linked sides* (Blender's X-axis mirror). **Tongue rig:** five controls that bend the tongue.
- **Fur as real strands** (Geometry Nodes) for HS2's fur shaders, with *Fuzzier* and *Shorter* presets, kept through wardrobe swaps and scene imports.
- **Bake to PBR** runs in its own view layer (minutes faster), keeps finely tiled garments live, can feather the seam between head and body skin and remove broad relief from the body's normal picture, and *Clothes to live* puts the clothes back on live materials for wet scenes.
- **Character rules file:** a JSON file of rows by character name that sets the *This character* ticks, skin layers and nipple sliders. *Preferences > Import > Character rules file* makes, opens, checks and tests it.
- **Cloth:** *Layer*, *Hold out*, *Unsettle*, *Fit broad areas too*, and *Cloth you add collides with* (nothing, a light proxy, or the full body).
- **Wardrobe switches run the import's finishing steps** (fit, hat cut, joint weights, hair net, fur, bake), new hair keeps the wearer's own colour and material, and swapped hair gets its physics numbers worked out again.
- **Hair physics:** *Keep hair out of the body*, *Keep hair off the chest*, *Hair rests on the clothes*, *Keep hair out of clothes* (with a *Which clothes* list), *Direct hair*, *Show chain bones*, *Capsules in playback*, two *Start here* panels and *Derive hair settings* on the Physics tab.
- **Libraries:** *Measure size on disk*, `overrides.json` for your own pose corrections, a *Top pack*, VNGE pose cards and zipped pose packs read as poses.
- **Make local** on the Attitude page makes a linked character's materials and meshes its own.
- **Import report:** an *export check* line (an export that fails the check is still imported), a signed-off Studio plugin set (a small file you write), texture-memory and `.tx` cache lines, and a status line that names each step of an import and the time.
- **Check my setup** also checks Blender's FBX importer, and its red rows show at the top of the Studio panel.
- **Watch for Studio exports** waits while a render, bake or playback runs, and one Ctrl+Z removes a whole watched import.
- **Import scene dialog** redrawn in three groups, with an *Improved joints* option.

## 1.1.0 - 2026-11-06

Three big changes since 1.0.0 - a rebuilt map import, physics that follows Blender's own force fields and Collision objects, and hand poses - and a long list of fixes, many from the first public reports.

**Updating:** replace both halves. Close Studio and copy the new `HS2Exporter.dll` over the old one, install the new zip in Blender, then restart Blender. Characters exported with the 1.0 plugin still import; a map needs a fresh export from the new plugin to get the new lighting facts (see the first item below).

### Headlines

- **The map import is rebuilt.** Each piece reads its own baked light, the map arrives sorted into Structure, Furniture, Lighting, Decor, Glass, Sky and Unsorted, and a *Lighting Method* switch (Neo Studio 2 or Blender) picks how the baked light is used. Furniture and Structure collide only while you bake; a map exported with the 1.0 plugin imports with fallbacks, so re-export it from the new plugin.
- **Physics follows Blender's force fields and Collision objects.** Hair, clothes, ears and tails answer Wind, Force, Vortex, Turbulence, Drag and Harmonic fields, and are held off any Collision object; the Physics tab has rows for both. The physics runs in a compiled core inside the extension, so restart Blender after updating.
- **Hand poses.** Sixteen named hand poses taken from Studio's own pose library, per hand, and your own saved ones.

### Changed or removed - check these

- **Blender's force fields are the only wind.** NS2BT's own Wind arrow and its dials are gone, and the fields always act: a file that already has a Wind object will now move its hair. A file that used the old arrow loads normally with the arrow's values ignored. Bake after you move a field.
- **One Wind moves hair and cloth together.** Hair, clothes chains, ears and tails now feel a thousandth of a field by default (breasts and buttocks half of that), so a Wind of 3 barely stirs hair; raise the Hair dial in Preferences > Physics > Wind response, or a chain's own *Responds to fields* row. *Max push* now defaults to 50,000.
- **One Bake button.** *Bake* and *Clear bake* at the top of the Physics tab and the deck's Physics page replace *Bake all*, *Bake...*, the per-garment bake buttons and the Properties editor's *Bake*. Choosing frames and *Thin keys within* are gone from the buttons. With no character selected it asks before baking every character. A step that fails or is stopped with Esc is undone.
- **Soft body and Flex are preferences, on by default** for new imports, and gone from the import dialogs and the per-character switches. A character already in a file keeps what it has; import it again to give it the effect.
- **Soft contact** keeps a character's skin out of a couch or wall when you Bake, saved as shape keys. It is off for new imports (Preferences > Physics).
- **Hair, ears and tails collide with the body from the start** on a new import. A character saved before loads as it was.
- **A garment starts with *Worn* off,** and the *Worn* setting now does what it says. Cloth sinks into the skin far less.
- **Fine cloth is calmer, and some fabrics are softer.** Bending stiffness is capped on very fine meshes, so a garment on a fine mesh can drape a little differently. A garment already on cloth gets this the next time one of its cloth settings changes. Press Bake again.
- **Wet hair and clothes hang a little heavier:** the *Wet weight* preference starts at 25% (it was 10%).
- **A scene import no longer adds the Studio look.** The compositor look and the "Match Studio's look" options are gone; the import option is now *Render settings*. A scene already imported keeps its look node; *Remove Studio look* deletes it.
- **Intermediate pictures no longer fill the export folder.** Unpacked normal maps and the texture budget's smaller copies go to a `derived_textures` folder in NS2BT's user data folder (Preferences > Textures). Nothing already beside an export is moved. *Rebuild missing textures* remakes any that are missing.
- **Every character gets its own copy of the material groups,** so editing a material changes only that character. Characters imported earlier can be given theirs with *Make materials the character's own* on the deck's Attitude page; props keep the shared groups.
- **Shorter material panels.** Clothes and accessories use one of four smaller material groups with only the controls that kind of material needs. The look is unchanged; *Shorter clothing panels* on the Attitude page moves an older character over.
- **Buttons are in sentence case, and some are renamed:** *Settle IK* is *Steady the IK*, *Align IK Targets* is *Line up IK handles*, *Pose -> controls* is *Controls match the body*. The per-garment *Renders* button is gone, and the Attitude page shows only Wetness and Blush (Tears and Skin gloss moved to Developer mode).
- **The preferences are seven folds,** and the set-up checklist there is one line pointing to *Check my setup*.
- **The add-on says "the character"** instead of "her" or "she".
- **Posing rig:** joints that only rotate, three detail levels (*Body*, *Detail*, *Shape*) and draggable pole targets. *Lock joints and set poles* updates a rig made before.
- **Rigify controls are built on every character, and knees bend the right way.** A character imported before gets this when *Set up Rigify* is pressed on it again. A Generate Rig that still fails cleans up and says so.
- **A whole-outfit change now exports every garment of the card.** This needs the new Studio plugin (close Studio before copying it).

### Fixed

- Striped rectangles on the skin are gone; hair is no longer a saturated orange cap in Cycles; wet drops on skin follow the game's own noise.
- Clothes that imported invisible now show (*Fix invisible clothes*, on by default), and hair and skull that break through a hat are hidden.
- A looping walk no longer jumps back to its start; a *Travel* row on the Anim page offers *In place*.
- Cloth on a scaled character keeps its drape; cloth, soft body and hair always find the real body.
- Accessories stay through outfit changes (Keep button) and can settle onto the skin.
- Glass that reflects, a see-through crystal accessory, sheer stockings, gloves, fur ears, dense foliage in Cycles and several other map and clothing shaders now match the game.
- A character on HS2's own skin shader imports textured, with an eyebrow and eyes with an iris.
- A body without every face part now imports; several smaller import and Clear bake errors are fixed.
- The Presets page opens on the head the character wears; the Physics Cloth list offers clothes, hair and accessories only; look-alike rows are numbered; the import report shows what needs attention in plain words.
- The Prop Browser tells you when its library is out of date.
- The release now passes Blender's own extension validator.

### Also new

- **Send a report:** one zip for a GitHub issue, with paths and email addresses scrubbed. Every import saves its report as a file, and the top of it warns when the Studio plugin is not the version this add-on reads.
- **Set-up check:** *Check my setup* lists what is missing, green or red, with the fix.
- **Bake to PBR** on the Attitude page, faster and using half the texture memory; *Back to live materials* undoes it.
- **Add a garment** from outside HS2 (FBX, OBJ or glTF), sized and fitted by measuring. What it covers is hidden, never deleted.
- **Cloth parts:** leave some parts of an outfit out of the cloth simulation. **Names...** lets you rename characters, garments and parts.
- **Hair motion:** one dial from calm to lively.

## 1.0.0 - 2026-09-30

Out of beta. Everything the beta shipped, plus what the first day of use turned up.

- **Maps that Unity static-batched now arrive.** Their geometry lives only on the GPU, so the
  exporter cannot read it and says so; the same mesh is read back from the map's own `.zipmod`
  instead. A set that imported as bare empties, floor included, now imports whole.
- **Chain colliders land where they can be seen.** *Add collider* placed the empty at the 3D
  cursor, which for a character standing where Studio put it is usually far off screen; it now
  goes to the character when the cursor has not been moved, and is selected so *Frame Selected*
  reaches it.
- The scene report no longer swallows the exporter's `unreadable_mesh` warning.

## 0.1.0 beta - 2026-09-29

The first public beta.

- **Studio plugin** (F10 in StudioNEO V2): export the whole scene, every character on its own,
  or the selected props; save the current poses; write Studio's item catalogue.
- **Blender extension** (Blender 5.2): import a scene, a character or a prop.
  - Characters are posed, at their real height, on a Rigify control rig.
  - Materials are rebuilt from the values Studio's shaders used, with Hanmen's Next-Gen shaders
    in detail.
  - The game's dynamic bones are re-simulated, with body types, soft body and cloth on top.
  - Props, cameras, lights, the map and the Studio look come with the scene.
  - Live links to Studio: auto-import, the Prop and Pose Browsers, the Wardrobe, and recorded
    animations.
  - The deck: the character's controls in the viewport.

See the README's *Known limits* for what has had the least testing.
