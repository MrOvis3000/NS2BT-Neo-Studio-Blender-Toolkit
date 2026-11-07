# Changelog

## 1.1.0 - 2026-11-06

Three big changes since 1.0.0 - a rebuilt map import, physics that follows Blender's own force fields and Collision objects, and hand poses - and a long list of fixes, many from the first public reports.

**Updating:** replace both halves. Close Studio and copy the new `HS2Exporter.dll` over the old one, install the new zip in Blender, then restart Blender. Characters exported with the 1.0 plugin still import; a map needs a fresh export from the new plugin to get the new lighting facts (see the first item below).

### Headlines

- **The map import is rebuilt: its own baked light, a sorted map, and collisions only when you bake.**
  - *Faithful baked light.* Each lightmapped piece now reads its own patch of the map's baked light. Before, the patch was written into the shared material, so the last object processed won and most pieces showed someone else's patch (on the big restaurant map, 54 of 2,910 lightmapped slots read their own; now all of them do). The map's glowing surfaces glow at the game's own strength (an emission colour of 1.498 is read as 2.433, as Unity does), shadows-only shells no longer render to the camera, the map's own sun is the map's rather than Studio's, and the sky no longer lights a baked room a second time.
  - *Lighting Method: Neo Studio 2 / Blender.* A switch on the Studio panel, per scene. **Neo Studio 2** (the default; preferences can make Blender the default) is what Studio drew: the baked light is seen by the camera, reflections and glass but lights nothing else. **Blender** is the clean start for relighting by hand: the bake is off and the glowing surfaces and real lights do the work. Switching back and forth puts every value back exactly.
  - *A sorted map.* The map arrives as **NS2BT Map > the map's own name > Structure, Furniture, Lighting, Decor, Glass, Sky, Unsorted**, by a rough keyword sort of each piece's name and folders (chairs to Furniture, walls to Structure), with families of repeated pieces grouped (*SM_ChairA (84)*). The thousands of transform empties Studio's hierarchy came with are gone (about 2,500 on the restaurant map, down to a handful), pieces keep their exact places, and one hidden root handle moves the whole map. Anything the sort cannot place stays in Unsorted; add your own words in a `map_sort.json` in NS2BT's user folder. Importing the scene again updates the map in place, and **Tidy the map** sorts one imported earlier. Preferences > Map: keep the raw hierarchy, skip collider meshes, material-less meshes, reflection probes or markers.
  - *The map collides only in bakes.* Furniture and Structure are marked as colliders but have no Collision until you Bake: each Bake picks the pieces near where the character goes (1.5 m by default), for cloth, hair and chains, and takes them away again after. That keeps the viewport fast on a big map. Mark a piece *Always* or *Never* in the Physics tab (*Map pieces in bakes*), and *Select colliders for this bake* shows the set first.
  - *Older exports.* A map exported with the 1.0 plugin imports with fallbacks. Re-export the scene from the new plugin to give the importer each light's owner and bake and each renderer's shadow mode, which it otherwise has to guess.
- **Physics follows Blender's force fields and Collision objects.** Hair, clothes, ears and tails answer Blender's own Wind, Force, Vortex, Turbulence, Drag and Harmonic fields, one Wind can drive hair and cloth together, and they are held off any Collision object (a table, a wall, a couch). Each chain has *Responds to fields*, *Hits Blender colliders* and *Collision radius* in the Physics tab, the chains follow the scene's gravity, and a bake notes what it read and tells you when it is out of date. The physics now runs in a compiled core that ships inside the extension. The details are in the items below.
- **Hand poses.** Sixteen named hand poses taken from Studio's own pose library, per hand, and your own saved ones (see the *Hand poses* item below).

### Everything else since 1.0.0

- **One Wind moves hair and cloth together.** Cloth needs a Wind of thousands and hair wants a few, so hair, clothes chains, ears and tails now feel a thousandth of a field by default, and breasts and buttocks half of that: a Wind at 3,000 moves a loose gown clearly and moves hair as a Wind of about 3 would. The dials are in **Edit > Preferences > Add-ons > NS2BT > Physics > Wind response**: Hair, Clothes chains, Ears and tails (0.001), Breasts and buttocks (0.0005) and Cloth (1). They reach every chain with no value of its own, in any file; a chain's own *Responds to fields* row wins. A Wind of 3 on its own now barely stirs hair: raise the Hair dial, or the chain's row, to 1 to have it feel a field as it stands. *Max push* now defaults to 50,000, in the field's own units, so the most a hair chain is pushed is still 50 m/s². Each garment on cloth takes the Cloth dial when it goes on cloth or is tuned, and moving the dial reaches every garment; a bake already made keeps its bake until it is freed and baked again. Intimate chains stay off.
- **Hair, ears and tails collide with the body from the start.** A new import turns on body collision for the hair, ear and tail chains of a character that has a body. Breasts, buttocks, belly, intimate chains and clothes stay off, and so does a chain that starts inside the body. A character saved before this loads as it was.
- **Hair motion: one dial from calm to lively.** The Physics tab's *Chains* panel has a *Hair motion* slider over every hair chain's swing limit, stiffness (firm at the root, looser at the tip), head-follow, damping and wind answer. Press *Use* beside it first; *Game's* puts back what the hair had. *Hair type* picks what the dial moves between: *Short hair*, or *Short male hair*, which holds the inner half of every strand still with the head and lets the outer half move, a couple of centimetres at most.
- **The posing rig: joints that only rotate, three clear levels, poles you can drag.** FK joints and finger joints have their location locked, so a pose cannot pull a limb apart. The detail levels are *Body*, *Detail* and *Shape*, each adding to the one before. Elbows and knees use a pole target you can drag, and snapping between FK and IK places it for you. *Lock joints and set poles* brings a rig made before this up to date without moving its pose.
- **Striped rectangles on the skin are gone.** A few body quads joined triangles across a UV seam and stretched a sliver of the texture over the skin. Tris to Quads now compares UVs and leaves those apart, on any new import.
- **Hair is no longer a saturated orange cap in Cycles.** The hair material's stand-in for translucency painted brown hair orange in Cycles (EEVEE never showed it). It is gone.
- **The skin's wet drops are the game's own noise.** With the Wetness slider up, the drops on skin were shaped by a Blender Voronoi pattern standing in for the game's 3-D simplex noise. They are now the same function, written in nodes (*NS2BT Simplex Noise*), checked against a Python copy at 262,144 points. At Wetness 0 nothing changes: a test render is pixel-for-pixel the same.
- **Next-Gen Item can be lit like skin, on one material at a time.** The game lights a few items (gold trim and marble on a prop) with the skin's subsurface. A new *Lit As Skin* slider on those materials' group (Surface section, 0 by default) gives the item the skin's soft light spreading. It is off everywhere until you turn it on.
- **The pictures NS2BT makes from an export are kept in NS2BT's own folder, not in the export.** An import makes two kinds of picture the game's export does not hold: unpacked normal maps (`*_converted.png`) and the texture budget's smaller copies (`*_<size>px.png`). They used to be written beside the original texture, which filled a Honey Select `Export` folder with thousands of files (1,475 files, 10.2 GB on one machine). They now go to a `derived_textures` folder in NS2BT's user data folder, or wherever **Preferences > Textures > Derived textures folder** points; a name shared by two exports never collides. Nothing already beside an export is moved or deleted - a scene that points at those files keeps working, and a picture beside its original that is still current is used as it is. If the cache folder is cleared, or a .blend moves to another machine, **Preferences > Textures > Rebuild missing textures** makes the missing pictures again from the export's own originals (and names any whose original is gone too).
- **The character's face can be read as one record.** A script gets the preset worn, Studio's pattern pickers, every face shape away from rest, what has been moved by hand since the preset, and the gaze mode from `charpipe.face.face_state.read(armature)`; F3 > *Write face state to a text* writes the same into a text block to read or to attach to a report. Wearing a preset now keeps the face it left (the armature property `ns2bt_face_baseline`) so the hand-made change is read, not guessed; *Reset face* drops it. Nothing existing changed: `ns2bt_face`, `ns2bt_face_preset` and the preset reader behave as before. NS2BT's API number is now 2.

- **Buttons are in one case: sentence case.** The sidebar mixed *Import Character*, *Align IK Targets*, *Mark Character as Asset* and *Use Suggested Settings* with *Check my setup*, *Send a report* and *Clear bake*. Every button's label (and the right-click entries of the asset browsers, and the F3 search names) is now sentence case - *Import character*, *Import prop*, *Import scene*, *Mark character as asset*, *Use suggested settings*, *Bake all*, *Hand pose...*, *Take off animation* - while names of things keep their capitals (*Prop Browser*, *Text Editor*, *Studio*, *Rigify*, *IK*, *Lighting Method*, and *Allow Online Access*, which repeats Blender's own checkbox). A test reads every operator label and button text and names any that is not. No behaviour changes; the docs say the new names.
- **The preferences are folds, and soft contact's depth is beside its switch.** About 35 settings were one long column. They are now seven folds - *Studio* and *Import* open, *Libraries*, *Map*, *Physics*, *Textures* and *Lighting* shut until you open them - with every setting where it was, under its heading. *Soft contact: deepest push* used to live only there, far from the switch on the Physics tab; the Physics tab's *Soft body* panel now has *Deepest push (mm)* right under *Soft contact*, bound to the same preference, and the deck's Physics page says *Deepest push: 60 mm (add-on preferences)* under its switch.
- **Plainer words for the IK buttons, the deck's pose controls and the Physics header.** *Settle IK* is *Steady the IK* ("use after switching the rest pose if a limb jumps somewhere else"), *Align IK Targets* is *Line up IK handles* ("put each hand and foot handle back on its limb, and the elbow and knee aims where the limb points"), and the sidebar line under them reads *IK moved the rig 4.20 mm when it was last steadied*. No tooltip says "the legacy solver" any more (it says *Blender's IK*). On the deck, *Pose -> controls* is *Controls match the body*, a rig-only armature's *Twin bones* is *Model's own bones*, and the Physics page header is *Physics: 6 chains, simulated like Studio* (it was *6 chain(s), NS2's equations*). The line the pose-to-controls step writes in the import report is shorter and says what matters (*the body has not moved - every joint sits within 0.02 mm of the pose*).
- **Units are in the label of a number, not only in its tooltip.** The Physics tab and the deck now say *Max push (m/s²)*, *Reach (mm)*, *Swing limit (degrees)*, *Skin gap (mm)* and *Warm-up (frames)*; the tooltips keep their explanations. A file saved before is unaffected (only the names shown changed).
- **One word for one body part: *Breasts* and *Buttocks*.** The Physics tab and the deck's Physics page said *Boobs* and *Butt* on the subheaders beside buttons and tooltips that said *Breasts* and *breasts and buttocks*. The subheaders now read *Breasts (2)* and *Buttocks (2)*, the collide buttons are *Breasts* and *Buttocks*, and the tooltips and messages say *buttocks* throughout. A saved file keeps each subheader's state (its *Per-chain* switch, whether it is folded) as before: only what is drawn changed.
- **The Physics tab's status lines are no longer greyed out.** *Frames 1 to 1 - Jack* under Bake and *Physics: 121.8 ms a frame* under Characters were drawn on disabled rows, which Blender greys like a control that is not available; they are ordinary labels now.
- **Hand poses can be saved from the deck, the picker no longer reads as a pose's name, and removing one asks first.** The deck's Pose > Hands now has *Save as a hand pose: Left | Right* (it asks for a name; it used to send you to the sidebar) and, once you have saved one, *Remove one of mine...*. A hand on Preset with no pose picked used to put *As they were* on the button that opens the list, which reads as a pose; the sidebar button now reads *Pose: none picked* (or *Pose: Relaxed*) with the list's arrow, and the deck says *Left pose: none picked*. *Remove one of mine...* used to delete the pose from your folder the moment a name was picked; it now opens a window with the pose, *Delete your hand pose 'X'? This cannot be undone.* and a *Delete* button.
- **The Presets page opens on the head the character wears.** A man like Jack (the male head, *HM1*) got the page on *H1*, a female head, and every expression's tooltip said it needed a head the character does not have. The page now opens on the head chosen for the character, or the one the last expression worn was made for (*Sleeping 1 (HM1)* -> *HM1*), or else the first head of the character's sex (read once from the export's manifest); *Head variant* still changes it, and wearing an expression now remembers its head too. The per-expression warning is gone: if the head shown is the other sex's, one line says so (*H1 is a female head; this character is male.*), and an entry the character has no shape for is still reported when the expression is worn. Checked on a copy of Jack's scene against the real 419-file library: HM1, with no tooltip saying *need a head*.
- **The import report shows what needs attention, in plain words, and the log is behind a button.** *Character > Import report* listed twenty lines of the importer's own log under *What ran (217)* (*injector_present*, *stage: rebuild_torso: body verts 7566->7276 ...*) before the lines that mattered. It now shows only *Needs attention*, each line without its developer tag and with a count that agrees with its noun, and the two commonest lines say what to do (*1 skinned mesh could not be checked against the skin and was left as it is (G8MMemphisBoots.Shape). If it floats or sinks, use Settle on the Clothes page.*); a clean import says *Nothing needs attention* and how many lines of detail the log has. The button is now *Show log in the Text Editor* (it was *Whole report in the Text Editor*) and writes the same text block as before; the report file beside the export is unchanged.
- **The Physics tab's Cloth list offers clothes, hair and accessories only.** It listed every skinned mesh under the character with a Cloth button, so a character's eyes, lashes, eyeshadow, tears, tongue and teeth were there under their raw names (*o_eyebase_L.001 (0 chains)*). It now lists the garments, the hair and the accessories, under Clothes, Hair and Accessories headings, by the names the deck's Clothes page uses (a name you typed, else the item's name), with a line saying the deck's Clothes page has the same switches. A mesh that is already on cloth stays listed so it can be taken off. Jack's list went from 15 rows to 8.
- **The Clothes page tells look-alike rows apart.** An accessory of three meshes (Jack's belt) showed *Waist: B17 Adv Belt 3 (sk)* three times in Accessories and three more in Each garment; the three now read *..., 1 of 3*, *2 of 3* and *3 of 3* wherever they are listed (the Cloth rows and the Physics tab's Cloth list too), numbered in the order of their object names so a number stays with its piece. A name you typed is yours and is not numbered. The tooltips on Each garment name a piece the way its row does, with the object's own name in brackets once (*sjjpl_mo_top_014 (cf_o_top_tennis_a.001) moves with the game's own skin weights*), instead of the bare object name; and a game name that ends in a space (*[SENA]KR comlonk *) is read without it.
- **The add-on says "the character", not "her" or "she".** Every label, tooltip, report line, status line and deck hint that named a character as a woman now says *the character* (or *its*), so a man like Jack reads right and so does anyone else: *No animation on the character yet*, *Animations*, *Bake all the character's physics*, *Settle onto the character's skin*, *Keep the character's flesh out of what it touches*. The asset-browser names say *Put on as the outfit* and *..., replacing all the hair*. Nothing stored or named by a file changes (the add-on's own names, the HS2 file names and the internal keys are as they were), and a test now fails if a new label or message says her/she.
- **Hand poses: *Fingers: FK | Preset* for each hand, sixteen named poses, and your own.** Under Pose > Hands on the deck (and Character > Hands in the sidebar): *Preset* takes a hand off its finger controls and a named pose holds the fingers (Relaxed, Limp, Resting on a thigh, Hanging off an armrest, Half-curl, Loose fist, Fist, Open, Spread, Flat on a table, Pointing, Finger on a trigger, Pinch, Gripping a rail, Holding a tool, Holding a mug), taken from the hands in Studio's own pose library. The other hand takes the mirror; *Strength* goes from the straight hand to the pose; *FK* gives the finger controls back exactly as they were. *Save as a hand pose* keeps the fingers as they are now, whatever is posing them. A hand on Preset keeps its pose when you apply a pose, Mirror pose swaps it across, and Clear pose puts both hands back on FK.
- **The soft body's force-field setting has one name, *Squish strength*.** It was *Soft body field strength* on the Blender physics box and *Soft body strength* on the deck's Physics page; both now say *Squish strength*, and the tooltip keeps the technical name ("how strongly Blender force fields move the soft body (the soft body field strength)"). Nothing stored changes: a file saved before keeps its value.
- **The character's flesh stays out of the couch: soft contact, off for new imports.** When you Bake, any part of a character's skin that sank into a Collision object (a couch seat, a cushion, a hand on a shoulder, a wall) is pushed back out, and the result is saved in the file as shape keys on the body, so a render shows it with no add-on and Clear bake gives the body back exactly. A new import has it off for now (add-on preferences, Physics: *New imports start with soft contact on*; one character's switch is in the Physics tab, Soft body); a file you already have keeps what it has. *Soft contact: deepest push* (60 mm) is the most one point of skin is moved. Two touching characters do not push each other further on every Bake all; a body proxy or hair shell is not taken for skin; flesh past the middle of a solid up to 20 mm thick (a plastic chair's wall) goes back out the side it came in by, and a press past the middle of anything thicker is left alone and the Bake names those frames; a failed re-bake does not leave the old push playing; a map's Furniture and Structure count as solid, and a prop with only a few holes (a monobloc chair, a crate, a stool) counts as solid too, while an open shape (a bowl, a box with no lid, a plane, a curtain) stays a sheet and holds nothing in. Giving a prop the object property `ns2bt_map_category` set to `Furniture` makes it a solid. The Physics tab says when a Bake's contact work was refused, and a hidden character counts as 'will not be baked'.
- **The Physics tab's sentences say what the code does.** *Max push* says it is counted before *Field strength* and a chain's *Responds to fields* multiply it; the check before a render says a force field or Collision object *may* act on a live character, not that it does; *Fit* says why it did nothing; *Put back mine* and the other on/off buttons each have a tooltip for the way they go; *Collision radius* says a value under the chain's own Radius changes nothing and that the object's Outer thickness is added; the Select character tooltip points to the Chains panel and the deck, not to the Properties editor, which never had these rows; and no decision numbers show.
- **Blender's force fields and Collision objects have their rows in the Physics tab, and the chains follow Blender's scene gravity.** Each chain and each subheader has *Responds to fields*, *Hits Blender colliders* and *Collision radius*; *Use suggested settings* gives a character the suggested numbers for what each chain is and *Put back mine* returns exactly what she had (the Breasts and Butt buttons put back what they found too). The *Blender physics* box adds *Squish strength*, the Field Weights and a "Heavy" note for many fields. A bake keeps a stamp of the fields, colliders and settings it read, and the Physics tab says "Bake is out of date: a force field moved (Wind). Bake again." when they have moved on (a bake from before is never called out of date). The chains' gravity follows *Scene properties > Gravity* in strength and direction, exactly as before while it is left at its default.
- **A collider's mesh the depsgraph had freed no longer spoils a frame's collision.** On a jump back to a played frame with a second character's deforming body in the scene, every collision callback failed with a `ReferenceError` and the hair was not held off anything that frame.
- **A Rigify rig built by a script can use the deck's FK/IK straight away.** With Auto Run off, the snap between FK and IK was blocked on a rig that a script built (never run on this computer), and a scripted run could not sign it because it could not find your NS2BT folder. A scripted build now signs its rig with this computer's key, and the Pose page has a *Trust this rig* button for one that was not. The deck's face, physics, clothes and animation buttons no longer act on such a rig (they need an import it does not have), its one tab no longer changes the page the file opens characters on, and *Put away in this file* no longer errors on one linked from a library.
- **A Rigify rig of your own gets the deck's Pose page.** An armature rigged with NS2BT's Rigify tools but not imported by NS2BT (a bound Rigify rig with its UI script, and no export folder) is now a deck target: select it and the deck shows the Pose page, with FK/IK (the pose carries across), Detail, Copy pose, IK stretch, a Hidden/Shown switch for the skeleton it drives, and *Reset controls*. The pages that read a Studio export stay out of its way, and the buttons that rebuild or unbind a rig refuse it.
- **The rig-shapes button no longer re-files armatures that are not NS2BT characters.** *Put away in this file* treated any armature with a mesh child as a character and moved its whole tree under `NS2BT Characters`, which pulled hidden helper objects (a build target another mesh's modifier uses) into the view layer. It now touches only imported characters, and for a rig of your own only its widget collection.
- **Clothes that came in invisible now show.** Some garments (the men's trousers and jackets of one outfit set) have a Cutoff or Alpha Ex erosion that cuts away every texel, so they imported as nothing. On import, a garment whose cutoff would leave under 1% of its texels visible, over the part of the texture its mesh uses, gets Cutoff 0, as you would set it in Studio; lace and other cutouts that still show, and anything you hid on purpose with Alpha 0, are left alone. Fixed materials are listed in the import report. Preferences > Import > *Fix invisible clothes* (on by default).
- **Hair and skull that break through a hat are hidden.** A hat (marked by hand on the Clothes page, or found on import when it covers the crown) hides only the hair and the bit of skull that poke through it; hair under the hat or hanging below its brim stays, and nothing is deleted. Take the hat off, mark it *Not a hat*, or switch off Preferences > Import > *Hide hair and head through hats* and everything comes back. A Hats block on the Clothes page and an NS2BT Hat panel hold the mark and *Refresh hat clipping* (press it after you pose or move a hat).
- **The rig's control shapes no longer clutter the outliner.** Rigify's `WGTS_` collection (a hundred or so small shape objects) is taken out of the scene after a rig is built and kept in the file: the controls keep their shapes. Preferences > Import > *Keep rig shapes out of the outliner* (on by default) turns it off, and *Put away in this file* / *Bring back* apply the choice to characters already imported.
- **Changing a character's hair no longer shows the new hair's bones, and hair can replace the whole style.** On a character with the simplified rig, the bones of hair put on from the wardrobe were drawn as stray lines; they now hide with the rest of her game rig. Right-click a hair in the Asset Browser and choose 'replacing all the hair' to take off the other hair slots too (the plain choice still changes only that slot, as in HS2).
- **The Prop Browser draws a picture for any converted item Studio has none for.** Converted items get a green tick and an "in Blender" tag (search for it to list what is imported), Fill pictures in Preferences adds pictures to ones converted earlier, and a marked character gets a drawn picture too.
- **Character accessories stay through outfit changes.** On the Clothes page each accessory slot has a Keep button; a kept accessory (Nessie's ears and glasses) is not taken off, replaced or hidden when an outfit card, Original outfit or any other change comes back from Studio, and its physics and edits stay as they were. Remove and Put on in place of refuse a kept slot until you untick Keep.
- **The Prop Browser says when its library is out of date.** Converting an item rebuilds only its own category, and that partial rebuild used to stamp the current catalogue's signature on the whole library, so a library built from an old catalogue looked current and every item added since stayed missing (11,062 of 48,302 showed). A partial rebuild now leaves the index as the last full build wrote it, so the Rebuild prompt keeps appearing until a full Rebuild.
- **Glass that reflects, and five more map shaders.** Unity Standard glass in its *Transparent* mode (premultiplied) now keeps its full reflection while what is behind shows through, as in Studio; before, the reflection faded with the glass (windows, the GMCC villa's glass, a watch face). Fouetty's Skyline Restaurant: its window glass (*Standard Double Sided*) draws both faces, the table lamps' shades glow as Studio draws them (one labelled brightness node to raise), the wine and whiskey glasses are real glass (transmission, IOR 1.5) with light passing through them for shadows, and the film camera prop's two materials are built. Re-import the map (no new export).
- **Blender's Collision objects now stop the hair, clothes, ears and tails.** Any mesh that Blender's own Cloth would collide with (a visible mesh with a Collision modifier) holds the chains off it, measured against a real Blender Cloth in 21 cases; her own body and clothes, her collision proxy and the hair collider are skipped, another character's body is not. Breasts and butt do not collide until you press *Breasts* or *Butt* in the Physics tab's *Blender physics* box (Fit sets the radius they collide at from their distance to the skin). The box also has *Colliders*: all visible Collision meshes, or only the ones in one collection, and *Keep a gap from colliders* (the Outer thickness, 2 cm by default, as Blender's cloth does). A chain that starts inside a collider (a seat she sits into) ignores it until it is clear. The body still wins a squeeze. Friction and damping are not read. Move a collider and bake again. Strided collider arrays are read correctly, a not-a-number field value can no longer poison a chain.
- **Fixes for the scaled-character cloth.** The body's collision thickness was 9.48 times too
  thick for a character imported with Character units off (it is now measured and converted by her
  scale, wrapper on or off). The Clothes page says *Not applied yet: press Bake or change a dial*
  until the cloth is wrapped, and *At Studio's own scale* instead of "Scaled character" for a
  Character-units-off import. "Press Bake again" after a size change now reaches you as a warning,
  not only the console. The "move her by her bones" line also finds a parent, constraint, NLA or
  driver, and a cage parented to a bone is warned about. The pins' reach is a centimetre of her
  whatever the tick says.
- **A character scaled in Blender keeps her cloth's drape.** Cloth on a character scaled to ten
  times her size draped 36 mm (of 1,640) differently, and re-applying the cloth settings at the new
  size made it worse. Her cloth is now simulated at the size its settings were made for and scaled
  back (Geometry Nodes scales before and after the Cloth modifier, kept right by a driver), whenever
  her scale is more than 1% from the tuned one; at her tuned size nothing is added. A tick on the
  Clothes page, *Simulate at the tuned size*, turns it off. Switching it changes the cloth, so press
  Bake again; a bake made at her own size and left behind by a rescale says so. Move a scaled
  character by her bones, not by her object, and a scene collider does not meet her cloth (switch the
  tick off for that shot).
- **Blender's force fields move the hair, clothes, ears and tails.** Wind, Force, Vortex, Turbulence, Drag and Harmonic fields (Add > Force Field) push every chain along the whole strand, with Blender's own falloff, noise and Field Weights (new scene settings), and a push is the same whatever the chain's size. Each kind of chain feels its share of the field (see *One Wind moves hair and cloth together*): breasts and buttocks half as much as hair and capped, intimate chains not at all. Drag, Wind's flow and Harmonic damping feel how fast the character moves, and scrubbing never throws a strand. Blender's fields are the only wind: NS2BT's own Wind arrow and its dials are gone, and the fields always act (a file that already has a Wind object in it will now move its hair; a file that used the old arrow loads normally with the arrow's values ignored). To leave a character out, give it a gain of 0 or point its *Affect collection* at a collection the field is not in. Texture, Magnetic, Charge, Curve Guide and the like are ignored, and the Physics tab's status line names each one it ignores. Bake after you move a field. The physics runs in a compiled core that ships inside the extension; restart Blender after updating.
- **The soft body answers Blender's force fields, a little.** With *Blender physics* on, the thighs, hips and upper arms are nudged by a Wind field at half strength, capped: 1 m/s2 shifts the flesh about 1.6 mm, so it is a gentle lean, not a shake. Regions a game chain moves are left alone, and scene gravity is not added. Bake after you move a field.
- **A see-through crystal accessory is see-through again.** Hanmen's *Item Transparent* shader
  (Rose's crystal earring) is a plain alpha blend, but it was imported as a cutout, so a crystal
  that is 56% opaque in Studio came out solid. It now blends.
- **Changing a whole outfit now exports every garment of the card.** A whole-outfit change from
  Blender used to bring only the garments whose item changed since she last wore something, so two
  colour variants of one garment (the same item, different colours) left the second outfit without
  it. Now the outfit's part holds every clothes and accessory slot the card fills; changing a single
  garment or accessory is as before. Needs the new Studio plugin (close Studio before copying it).
- **Cloth parts: leave some of an outfit out of the cloth simulation.** Where a slot has cloth
  on two or more parts, the Clothes page gets a folded **Cloth parts** box with a tick for each:
  every garment of the slot (Callista Showtime's dress is six, the lacing `o_top_string_a` among
  them) and, for a garment with several materials, every material. Untick one and it stays on her
  body like worn clothing - it does not swing, fall or fold - while the rest still simulates; the
  box says how many of the parts simulate. Measured on Callista's lacing over 60 frames of swaying:
  the jitter fell from 2.05 to 0.50 mm per frame squared (what her body alone gives) and it sits
  where the game put it. The choice is kept on the garment, in the .blend, and survives taking the
  cloth off and putting it on again; a change frees that garment's bake, so press Bake again. The
  Physics tab's Cloth list gets a *Simulated* tick for each garment on cloth. A garment of one
  material shows nothing extra. Putting a part back on a baked garment clears its bake and now says
  so with a warning ("Press Bake again before rendering"); parts hidden in the scene are listed last
  and marked (hidden).
- **One Bake button for all the physics.** The Physics tab's *Bake all*, the Physics page's
  *Bake…* and *Clear bake*, the Clothes page's per-garment *Bake* / *Free bake* and the Properties
  editor's *Bake* are gone. In their place *Bake* sits at the top of the Physics tab and at the top
  of the deck's Physics page, with *Clear bake* beside it: one press bakes her hair, her flesh
  (soft body and flex) and every garment on cloth over the scene's frames, and says how long it
  took. In a window the status bar shows which step it is on and Esc stops it between steps. If a
  step fails, or you press Esc, what that press had baked is undone and the message says so, so a
  character is never left with her hair baked and her dress live. It bakes the character the deck
  names, or every character when none is. Gone from the buttons with the old ones: choosing
  frames for a bake (it uses the scene's start and end) and *Thin keys within* (a script can still
  call `ns2bt.bake_dynamic_bones`).
- **The preferences no longer look like a page of errors.** The set-up checklist's red dots and
  fixes are gone from the add-on's preferences; one line there says how the last check went
  (*Set-up check: 5 of 7 ready*), with the *Check my setup* button and a pointer to the full list,
  which is the closed *Studio > Set-up check* panel in the NS2BT tab. Rigify or Retarget not being
  enabled yet shows a plain dot, not an error icon.
- **Wet hair and clothes hang a little heavier by default.** The *Wet weight* preference starts at
  25% (it was 10%): at full Wetness, hair and clothes feel 1.25 times gravity. A number you set
  yourself is kept; no saved .blend changes.
- **Soft body and Flex are preferences, on by default.** They were two checkboxes in each import
  dialog (off) and a switch per character on the Physics tab and the deck. Now Preferences >
  Physics has *Soft body* and *Flex*, on, and every new import takes them; they are gone from the
  dialogs and the per-character switches are gone, though the sliders stay for a character that
  has them. A character already in a file keeps exactly what it has: nothing is switched on or off
  in it, and nothing you tuned is touched. To give an older character the effect, import it
  again.

- **The Clothes page can be read, and *Stretch* shows what it did.** The Settle buttons and each
  garment's buttons were squeezed into half the deck's width and cut to "All ac..", "Sett..",
  "Ren..". The fit choice (*Game weights*, *Follow body*) now stands alone; the Settle buttons are
  two rows of two with their whole names (*Settle all accessories*, *Settle selected*, *Paint
  stretch*, *Remove settling*) and a line that counts what is settled; and each garment in *Each
  garment* is its name on a line of its own with *Game*, *Body*, *Settled* and *Stretch* under it,
  in the same columns on every row. *Stretch* and *Paint stretch* now light while the piece is in
  Weight Paint, a second press goes back to Object Mode, and a piece with a painted stretch shows
  a tick. Other buttons that changed something and showed nothing now say so: a garment on cloth
  says why it cannot be settled, mixed *Game* and *Body* fits are named, and *Paint stretch* finds
  the selected piece when the character is active. The per-garment *Renders* button is gone (the
  tick boxes and *Show all* / *Hide all* still hide a garment in the viewport and in renders; to
  hide one from renders only, use the Properties editor or the Outliner). A garment already hidden
  from renders says so after its name. A resized deck can no longer be made narrower than the
  buttons need (260 px at 1x, more at a larger UI scale), a long garment name keeps its reason on a
  line of its own, and the count says how many accessories are hidden.
- **A looping walk no longer jumps back to where it started.** With *Loop* on, a clip that moves
  the character across the ground (a Mixamo walk) snapped her back to its start every round: a
  Moonwalk moved her 0.84 m in a single frame, which also threw her hair and cloth. Each round now
  starts where the last one ended (on the same Moonwalk the largest step in a frame is 87 mm). A
  new *Travel* row on the Anim page, shown for a clip that travels, offers *In place*: she walks on
  the spot with her sway kept, and *Moves* puts the travel back exactly. The NLA *Repeat…* strips
  still jump back.
- **The walk's root is picked by what it does, and a climb is named.** The bone that carries a
  looping clip along is now chosen by how far it really moves her across the ground, not by being
  the first bone that moves: a bone that only bobs, or wobbles a millimetre or two, is no longer
  taken for it, and an idle clip is never made to creep. *In place* remembers its bone, so Loop and
  *Moves* afterwards stay on it; two characters sharing one animation keep their own *In place*;
  *Separate eye parts* and the attitude sliders find the real body when a collision copy exists.
  A clip that climbs (stairs, a slope) says so: the climb repeats plainly, so she drops back each
  round.
- **Cloth, the soft body and the hair always find the real body.** The body's lighter collision
  copy (made when a garment goes on cloth) and the body's overlay layers are named like the body,
  and whichever was listed first could be taken for it: the soft body set up on the copy, or hair
  colliding with an overlay. They now always use the body itself.
- **Cloth on a fine mesh no longer buzzes.** A garment of very small triangles (lacing, ties, a
  finely cut bodice) was given a bending stiffness in the hundreds or thousands, more than
  Blender's cloth solver can hold, and its loose parts shook from frame to frame. Bending
  stiffness is now held to 30 (lowered to 20 in the next bullet). On one test scene the lacing's jitter fell from 17.8 to 0.9 and
  its bodice's from 2.0 to 0.05 (the cap alone); a leather belt's from 4.4 to 0.5. Some cloth
  did not change: two sweaters moved from about 2.8 to 2.7, and a pair of denim trousers (5.0)
  stayed as jittery, so those have another cause. **This also makes some fabrics softer than
  measured**, on any mesh finer than about 10 mm (silk and linen), 20 mm (cotton), 29 mm (heavy
  wool), 33 mm (denim) or 82 mm (leather, so nearly every leather garment): cotton at 10 mm has about
  half its measured bending length, and leather at 2-3 cm about 2 cm of it instead of 6.5. The
  old leather and denim were unstable there, so the trade is a gain, but a silk gown on a mesh
  finer than 10 mm has not been tried. The Preferences material table and the Clothes page now
  say when a fabric or a garment is held. A garment already on cloth gets the cap the next time
  one of its cloth settings is changed, or when it is put on cloth again.
- **Loose, fine cloth is calmer: the bending cap is 20, not 30.** The cap above was explained as
  "about 35-50 whatever the fabric", which measurement did not bear out: how stiff a garment can
  be before it buzzes depends on how freely it hangs (a loose lacing about 20, a gown 35-40, a
  choker 40-50, a tight bodice about 250). With the body held and the cloth settled, the lacing's
  jitter fell from 1.24 to 0.56-0.77, a long gown's from 0.36 to 0.05-0.075 and a belt's from
  0.06 to 0.04; everything else was unchanged within noise, and a walking shot did not change. A
  softer fabric keeps its own bending (the cap only lowers). The cost is a slightly different
  drape on the garments it touches: about 3 mm on the gown, about 18 mm on the lacing. The
  fine-mesh limits above move with it: silk and linen now 11 mm, cotton 23 mm, heavy wool 33 mm,
  denim 38 mm, leather 94 mm.
- **The *Worn* setting now does what it says.** Worn smooths the body under a worn garment so
  nipples and small bumps do not press through the cloth, but the smoothing was placed after the
  body's collision step and never reached the cloth: switching it off changed nothing. It now
  acts, and a character saved before is corrected the next time one of the garment's cloth
  settings is touched. Honest costs: on the test scene the lacing's jitter doubled (0.9 to 1.9;
  the cap alone had brought it from 17.8), and the cloth rests on the smoothed body, so it sits
  deeper into the real skin where the body is smoothed (the deepest cloth vertex 13-17 mm in,
  against a few vertices of 22 mm that began inside before; more vertices a little inside). The
  clothes hide the skin there. Switch *Worn* off on a garment to follow every detail of the body.
- **A garment starts with *Worn* off, and the cloth sinks into the skin far less.** The smoothing
  above pulled the body the cloth collides with up to 24 mm into the real one, and the cloth rode
  on that. A garment put on cloth now starts with *Worn* off (switch it on per garment on the
  Clothes page); a garment whose file already holds *Worn* on keeps it. Measured on the installed
  add-on, each garment taken off cloth and put on again (a still shot, a swaying one and a
  walk, two runs each): Callista's skirt had 9.8 vertices newly inside her skin with *Worn* on
  and none with it off (its jitter 1.12 to 0.67); her lacing 14.0 and none (jitter 0.78 to
  0.19); Nessie's walking pants 154 and 10 (jitter 6.7, 6.9: no calmer either way; the 10 left
  are 8-12 mm deep in the walk, from the cloth itself, not shallower than before). Her belt,
  top and choker are unchanged. It was also no calmer where it matters, and showed no nipple
  difference on the two tops checked. Nothing else changes: a file that never stored the value
  reads the new start, which only matters the next time one of that garment's cloth settings is
  touched (the smoothing, stored but idle in such a file, is then taken off the body; before this
  fix the same touch moved it ahead of the collision body and switched it on under a garment
  that read *Worn* off). The smoothing itself stays, as a switch.
- **Flex and Soft body leave nothing behind when switched off.** Turning *Flex* on made an amount
  slider on the character and *Soft body* made its list of regions, their rows on the Physics
  page and three more subheaders; turning them off again took away the effect and left all of that
  (the amount, 5 region rows, 43 subheaders against 40). Off now takes away what on made. A
  soft body the import set up, and one whose springs you changed, keep their record, and so does
  a flex amount you changed. *Clear bake* now also removes the baked keys of a soft body that was
  switched off after the bake (it used to clear only the bones simulating at that moment).
- **Shorter material panels for clothes and accessories.** A garment's or accessory's Surface
  node held the same 98 inputs whatever it was. It is now one of four smaller groups - *Cloth*,
  *Sheer* (pantyhose and sheer cloth), *Hard surface* (accessories, props, map pieces) and
  *Next-Gen item* - each with only the controls that kind of material can use: 33 to 44 you can
  change instead of 64. Pantyhose's see-through controls are at the top of *Opacity*, open. The
  look is unchanged: checked pixel by pixel against the old group. A material that needs a control
  none of the four has stays on the full *NS2BT Item (Hanmen)* group, and the import report says
  which and why. A character imported earlier keeps working as she is; *Shorter clothing panels*
  on the deck's Attitude page moves her clothes over (Ctrl+Z undoes it).
- **Rigify controls are built on every character, and knees bend the right way.** A character
  exported in Studio's neutral pose has perfectly straight arms and legs, and Rigify cannot tell
  which way a straight limb bends. On our own test scenes, Generate Rig failed outright on
  every scene with one particular character alone, and on the rigs that did build, the left and
  right legs often disagreed - in IK a knee could fold backwards by 15 cm. The control rig's
  elbows and knees now carry the least bend Rigify needs (2 to 4 mm off the line, elbows back and
  knees forward); the character's own skeleton and mesh are not touched, and a limb that already
  bends keeps its own bend. A character imported before this gets the same when *Set up Rigify* is
  pressed on her again.
- **A Generate Rig that still fails says so, and cleans up.** It used to leave a half-built rig
  beside the character, and the import's own check said "found nothing wrong". It now removes what
  it made, the report says in words that she has no Rigify controls and why (she keeps her game
  skeleton, and the metarig stays so Generate Rig can be pressed again), and the check counts it as
  a problem.
- **The import's self-check no longer says "nothing wrong" when Generate Rig failed.** A
  character whose rig could not be generated - she stays on FK, the metarig left standing - is
  now a named, failing line in the check instead of being invisible to it.
- **The lightmap report no longer claims a gain it did not apply.** A scene with a baked
  lightmap always left the world's light at its normal strength; the report said it had been
  doubled. It now says what actually happened.
- **"(inf mm from the FBX)" is gone from the import report.** An accessory hung on a bone the
  game scales to nothing (Nessie's ear flowers, among others) could not be measured against the
  FBX; nothing ever moved because of it, but the report now says so plainly instead of printing
  a nonsensical infinite distance.
- **Rigify's own console noise, when there is any, is now marked off from NS2BT's.** A suspected
  source was Generate Rig's "Invalid driver" lines (a possible false alarm about Blender 5.2.1's
  `bbone_easein`, not NS2BT's and not something NS2BT can silence) - whatever Rigify itself prints
  during Generate Rig is now bracketed by a plain marker in the log, so it cannot bury NS2BT's own
  report lines around it. The separate "cannot be made relative" noise is
  Blender's own FBX importer reacting to textures on a different drive than the `.blend` -
  expected, and left alone rather than changed without testing it on a real scene.

- **A scene import no longer adds the Studio look, and the "Match Studio's look" options are gone.**
  The *NS2BT Look* compositor node (bloom and exposure) that a scene import used to put on the
  Compositor is not built any more, nor is a compositor of any kind, and the viewport compositor is
  not switched on. The render settings a converted scene needs are still applied on a first import
  (EEVEE raytracing and Fast GI, a larger shadow pool, Cycles transparent bounces at 256 for dense
  foliage, the AgX view, dither); the import option that switched the look off is now called
  *Render settings*. Scenes already imported keep any *NS2BT Look* node they have and it keeps
  working; delete the node, or use *Remove Studio look* in the Studio panel (shown only when a scene
  carries one). Match Studio's grade and light, which copied Studio's colour grade from the scene
  card and set Cycles' bounces to 0, were never released and are removed with it.
- **Send a report: one zip for a GitHub issue.** *NS2BT tab > Help > Send a report* (also under
  *Character > Import report*, and on the deck while it says *No character*) asks one question,
  *What went wrong?*, and saves `NS2BT_report_<name>.zip` next to the export, opens its folder
  and says where it is. The zip
  holds the import report, the export's JSON files, the versions of NS2BT, the Studio plugin and
  Blender, your system and graphics card, the settings the import used, your sentence, and a
  warning when the 3D view is in Solid shading (which draws no textures). It works after a failed
  import, and for a scene. No pictures, textures, meshes or characters are ever in it; a file that
  is too big is left out, and the summary inside says so. Your home folder is written `~` and
  email addresses are removed.
- **Reports can be attached as they are.** Every path under any user's profile is now written `~`
  in the import report, not only your own (an export from a friend names theirs), and email
  addresses are removed - including a name written in Japanese, Cyrillic or with an accent, which
  the export's own JSON files hold escaped character by character and which the scrub now reads
  correctly rather than catching only its plain-ASCII start. The report's header also records the
  settings the import ran with: the texture budget and the import options.
- **A version check at the top of the report.** When the Studio plugin that wrote an export is not
  the one this add-on reads, the first line says so in plain words - *"this export was made by
  plugin 1.0.0; this add-on expects 1.1.x - re-export from Studio after updating the DLL"* - for
  a character and for a scene. It is a warning; the import goes on.
- **A set-up check.** *NS2BT tab > Studio > Set-up check > Check my setup* (and under *Set up* in
  the preferences) lists whether Blender is 5.2 or later, the extension's packages are installed,
  Rigify is on, the HS2 folder is known, the Studio plugin is in place and is the version this
  add-on reads, Grey's MeshExporter is installed and an export exists - green or red, with the
  line that fixes each. It looks at the game's folders and changes nothing.
- **Accessories can settle onto the skin.** HS2's eyepatches, chokers, bracelets and rings float
  off the body in places and sink into it in others, more so as she moves. *Settle* on the
  Clothes page lays each accessory onto her skin where it touches - no floating, no clipping -
  and keeps it there in every pose and expression; a bracelet over a glove rests on the glove.
  It is non-destructive: *Remove* puts the accessory back exactly, and *Apply* bakes the shape
  for an export. Off by default, so an import still matches Studio; the import report names
  every accessory that floats or sinks.
  Settling again keeps a contact group you painted; *Recompute contact* works it out afresh.
- **Paint where a strap stretches across her.** *Paint stretch* opens Weight Paint on a settled
  accessory: where you paint, an elastic strap spans across the face (the temple, the bridge of
  the nose) instead of following every contour, and it still never goes inside her.
- **Every import saves its report as a file** (issues #2 and #3). `<name>_import_report.log` is
  written in the export folder, beside `<name>_export.json`, with the versions at the top and the
  error at the bottom when an import fails; a scene import writes `scene_import_report.log` in its
  folder. *Character > Import report* opens its folder, and *Send a report* (above) packs it with
  the rest into the one zip a bug report attaches.
- **A character on HS2's own skin shader imports textured.** Without Hanmen's Next-Gen shaders
  the body came in white and the face took the hair colour - the picture in issue #2. The body
  and face are now built from their own textures, plainly: without the skin's subsurface glow or
  the eyebrows yet. HS2's stock eyes get their eyeball texture but still have no iris.
  folder. It is the file to attach to a bug report, and *Character > Import report* opens its
  folder.
- **A character on HS2's own skin shader imports textured, with an eyebrow and eyes with an
  iris.** Without Hanmen's Next-Gen shaders the body came in white, the face took the hair colour
  and the eyes were blank - the picture in issue #2. The body and face are now built from their
  own textures by their own recipe, read from the game: the nipple, the underhair and the
  eyebrow, the skin's pore and surface relief, and a subsurface glow stood in for the game's own
  (built on Blender's scattering, scaled by the material's translucency). The eyes now draw their
  iris, pupil and painted highlight too, and slide slightly with the view as Studio's do. Neither
  is a perfect match for Studio - no export on this machine wears either shader undressed, so both
  are checked against the game's own compiled program rather than against a render - and a stock
  eye's two eyeballs still share one material, so they cannot yet show two different eye colours.
- **The import report names every shader NS2BT has no recipe for yet**, with the materials on it,
  at the top of the report.
- **Hanmen's Eyes-for-V5 shaders are no longer built as the older Next-Gen eyes.** They were
  built with the Vanilla/Deepdive eye's formulas, which they do not share. Until they have their
  own recipe they are built plainly from their eyeball texture, without an iris, and the import
  report names them.
- **The eyelashes are no longer read as the right eye.** On most Next-Gen characters the report
  said the right eye was "left as the vendored default", while it looked for eyelash textures.
  The eye was built correctly all along; the report now says what happened.
- **The report no longer says textures "overwrote each other"** when two materials share a name.
  The exporter keeps their files apart, and each material is built from its own - a decal layered
  over a garment of the same name now included.
- **A decal layered over the skin is built like the clothing on its shader.** A Material Editor
  copy drawn as an extra pass (a cyberware decal on the body) was a plain textured surface; on
  Hanmen's Item, Clothes or Anisotropic shaders it now gets the same material as a garment on
  that shader, with its own detail, emission and cut-out.
- **A hair part made of two materials keeps both.** It was given its first material only, so the
  second piece drew with the first one's textures.
- **The import's closing message says when the viewport is in Solid view**, which shows flat
  colours and no textures.
- **Each character's materials are her own.** Editing inside a material group (Tab into "NS2BT
  Skin" and the rest) used to change every character in the file at once. Each character now gets
  her own copy of every group at import, so an edit changes only her. Characters imported before
  can be given theirs with *Make materials her own* on the deck's Attitude page. Props keep the
  shared groups.
- **Grass, bushes and other dense cut-out foliage no longer render black in Cycles.** A converted
  scene now allows 256 see-through bounces instead of Cycles' 8.
- **Mochie Standard's detail colour is read.** Maps that colour their grass or flowers through it
  (Photoshoot Room 3's lawn and blossom) were grey and white.
- **Sheer stockings on `Hanmen/Clothes True Transparent` are sheer.** They were built as a
  cut-out that kept every texel, so they rendered solid black.
- **Gloves and other clothing on `AIT/Clothes Alpha True BackCull` are built as cloth.** They were a
  flat placeholder, and are now see-through where the game's are.
- **Alloy's unlit shader is read.** A night-sky prop built on it was a black backdrop.
- **Fur-shader ears are as bright as in the game.** KKY's `Fur 20 B` (Nessie's Friesian ears)
  doubles its base colour, which the import left out, so their surface came in at half the
  brightness.
- **Bake to PBR.** On the deck's Attitude page, *Bake to PBR* turns a character's materials into
  plain PBR materials of her own: colour, roughness, normal, and metallic and alpha where she has
  them. The pictures are saved beside your file. Wetness and Blush keep working on the baked
  character. Eyes, tears and sheer garments stay live, since they change with the view. Her live
  materials are kept, and *Back to live materials* puts them back.
- **Bake to PBR is much faster and uses half the texture memory.** Isabel's bake went from about
  4 minutes 40 seconds to 2 minutes 40, and her baked pictures from 100 to 54 (4.3 to 2.4 GB of
  texture memory), with the same look: the pictures are the same within the bake's own noise
  (about 2 levels of 255), checked pixel by pixel, apart from 16 pixels of one roughness row.
  Roughness, metallic and alpha now share one picture per garment (the skin keeps its own
  layout), a glow that comes out black is not baked, and a material on two meshes is baked
  once. The report lists every emission picture that was left out. A glow under about 11 pixels
  of a 4096 picture (a thin stripe, under about 8) can be missed that way. A character baked
  before keeps working; *Bake again* writes the smaller set.
- **Baked normal pictures now hold a valid normal under every cut-out and in the eyelashes**,
  for use outside Blender (a game engine, another renderer, a glTF export). Measured on Isabel,
  Nessie, Strea and Emma: 27-48% of a hair card's normal picture, over half of the picture under
  a lace cut-out, and over half of the eyelashes' used to read as flat grey, and now hold the
  real, mapped normal; no other baked picture changes. Those texels are mostly see-through, so a
  Blender render barely shows it: the fix alone moves a close render of Isabel by at most 23-32
  levels of 255, on under 0.3% of pixels, all of it on hair, eyelashes and cut-out garments - not
  visible by eye at normal size.
- **The Attitude page shows the two controls people use: Wetness and Blush** (Studio's Face
  flushing). Tears and Skin gloss moved to Developer mode; a saved file that uses them still works.
- **Eyes on characters from a parallel scene import read the scene's ambient light again.** Each
  appended character had brought its own copy of the ambient group, which the scene's light never
  reached.
- **A body without every face part now imports** (issue #1). Some body mods ship without the
  eyeshadow mesh, and the import stopped and rolled back. Missing parts are skipped now, and the
  import report names them.
- **Fitting a garment to a character imported with *Subdivision surface* no longer fails.**
- **Cloth on a subdivided body holds a hanging garment off the legs again.** It had silently
  stopped doing so, so skirts clung where they should hang.
- **A garment in an excluded collection** fails its own fit and says so, instead of stopping the
  import.
- **Enabling cloth survives a decal overlay with a damaged vertex.**
- **Clearing a physics bake made by an older version** no longer fails.
- **Batch and headless imports** no longer fail when nothing is selected.
- **Passes that put the active object back afterwards** no longer fail when it was deleted or
  hidden. These include the accessory bones, the eye split, the game export, and the Rigify bind,
  snap and unbind.
- The *Texture budget* and *Pack textures* options no longer print two warnings on every import.
- The *Strip imported clothing* report reads correctly.
- **The release is now checked by Blender's own extension validator.** The manifest's permissions
  line was shortened to Blender's limit.
- **A garment from outside HS2 that carries its own rig keeps its shape keys.** Baking its rig
  away used to take any shape keys it shipped with along with it, silently - a loose or tight
  size morph, say, gone before `Fit` ever saw it. Each one now survives the same bake, through the
  same pose, so it can still be dialled once the garment's own rig is gone. Guarded against the
  one case that bake cannot trust (bone-envelope or curved-B-Bone deformation on the garment's own
  rig, which no file this imports actually produces) - a garment like that still imports, baked
  into its current pose as a plain mesh, with the report saying why its keys could not be kept.
- **Taking a clothing slot off in Blender no longer crashes the Clothes page** for a slot whose
  states were never sampled.
- **A scene import measures its characters' accessories too**, the same floating-or-sunk report
  line a single-character import already gives. It still only measures; settling them is a
  character import's own option for now.
- **Add a garment: one flow for clothes from outside HS2.** *Clothes > Add a garment > Choose a
  file...* takes a garment you downloaded (FBX, OBJ or glTF/GLB; unzip it first) and puts it on
  the selected character. It is **sized and turned to fit her by measuring**, not by a list of
  units: a skirt in centimetres, a shirt in millimetres, a jumpsuit at a quarter of her size and a
  pair of shoes lying on their sides all land at her size, standing and facing the right way. A
  garment modelled with the arms down (an A-pose) is fitted in that pose and put back in hers.
  The file picker asks what it is - *Find out* (a word in its name or its shape), top, bottom,
  one-piece, hat, shoes or gloves - because a shape alone cannot tell a cap from a shoe. The report
  says, in plain words, what it took the garment for, how it was scaled (and which unit that
  suggests), what was done and what to check by eye.
- **Shirts, skirts, dresses and gloves follow her skin; shoes and caps are carried by a bone.** A
  soft garment takes the skin weights of the part of her under it (a hem hanging between her thighs
  follows both; a skirt panel hanging against her arm does not fly up with it), keeps at most four
  bones per point, and (unless you untick *Keep it out of the body*, or press *Keep out* on its row
  later) is held outside her skin in every pose by a Shrinkwrap you can see in the modifier panel
  (*NS2BT Keep Out*) - it costs time every frame, about 5 ms for a small garment and 30-60 ms for a
  very heavy one. A hard shell is carried whole by one bone - a cap by the head,
  a shoe by its foot - and nothing of it bends. One shoe or glove in the file gets a mirror image
  for the other side (a tick box). Measured on the test garments, the soft ones stay within 2 mm of
  her skin in a sit and with the arms raised.
- **What a new garment covers is hidden, never deleted.** She has no slot for a downloaded
  garment, so NS2BT measures which of her own clothing pieces it covers (and which parts of her
  body). A piece wholly under it is hidden; a piece partly under it is offered, still showing. The
  Clothes page lists them under the garment (*Hide ... (74% under it)*), each with a tick to
  hide or show it, and *Show everything under it*. Taking the garment off, or hiding it with the
  garment's own switch, shows them again - unless another garment you added still covers them;
  the game's own clothing-state buttons (*On / Half / Off*, *Show all*) never bring a hidden piece
  out from under a garment that is showing. A garment of many meshes (a jacket of 133 parts) is
  one row, switched and removed as a whole. Ctrl+Z undoes the whole add.
- **A downloaded garment's materials are mended, not replaced.** Textures a file points at in
  the wrong place are found beside it (in its own folder, or a `textures` folder inside it - never
  the folder above); a material
  that came with no texture (an OBJ without its `.mtl`) gets the maps found under its name - base
  colour, roughness, metallic, normal (DirectX or OpenGL), opacity - and one that cannot be
  matched is named in the report as a plain colour (a lone loose colour map is used only when it
  is the one picture beside the file). The garment keeps its own materials.
- **A garment with stray parts is cleaned.** Points and lines no face uses and faces with no area
  are removed, and a garment made with its faces turned inward is turned round. A heavy garment
  takes longer (the test set holds a skirt of 290,000 faces and a costume of 500,000: about a
  minute for a very heavy one, longer when a garment has sleeves, because her arm angle is
  searched). A file that cannot be read - empty, truncated, not what its extension says - gets one
  plain line and leaves the scene exactly as it was, never an error pop-up.
  *Fit selected*, for a garment you placed by hand, gets the same weights and Shrinkwrap.
- **Bake asks before it does every character, and no longer bakes the others for a character with
  nothing to bake.** With no character selected, one click on Bake did every character of the
  scene - minutes of work that replaced bakes you had approved. The Physics tab now says *None
  selected: Bake does all N* beside the button, and the press opens *Bake all N characters?* with
  the frames; Cancel bakes nothing, and the progress bar and Esc stay. A character you have
  chosen, or the deck is on, that has nothing to bake (her physics off, no cloth) is the one Bake
  and Clear bake work on: Bake is greyed and names her, instead of baking everyone else. Scripts
  and the deck are not asked.
- **Names you choose, and readable names for cloth.** The *Cloth:* rows and the *Cloth parts*
  ticks showed mesh names (`Cloth: o_bot_a`, `top string a`); they now show the game's item name,
  as the Garments rows do, with the mesh in brackets where one item is several meshes (`[Boy2239]Dress
  heels (dress shoes2L)`: Callista's six shoe meshes). **Names...** on the Clothes page and in the sidebar's Character panel lists her,
  her garments, accessories and hair, and the parts of a garment, and lets you type the name you
  want; Ctrl+click on a row names just that one. The name shows in the deck's title, the Clothes
  page, the Physics tab and the Bake's lines, and tooltips keep the object's own name in brackets
  (`Lacing (o_top_string_a)`). Only what is shown changes: nothing in the file is renamed, so
  nothing linked by name can break. The names are kept in a small file in NS2BT's user folder,
  so they come back after an outfit change and a re-import (untick *Remember* to keep a name in
  this file only; a part of a garment is named in this file only). A file of names that cannot be
  read (a typing slip in a hand edit) is kept beside the new one as `display_names.unreadable.json`,
  never written over. A long name on a narrow deck is cut at its head so the bracket that tells
  two pieces apart stays.
- **Clearing a name wipes it from the name book too.** Delete the name from the label (Ctrl+click
  on a row, or *Names...*) and the garment goes back to its automatic name *and* its entry leaves
  the name book, whatever the *Remember* tick says; there is no separate button for it. Undo takes
  a name out of the file but not out of the book, so the name would return with the next outfit
  change or import: Ctrl+click the row, leave the field empty, Apply, and the entry is gone
  (this works on a label that is already empty). Nothing else in the book changes. Typing back
  the automatic name that the row shows (`Dress heels (shoe l)`) counts as clearing it, not as a
  name that happens to read the same.

## 1.0.0 - 2026-09-30

Out of beta. Everything the beta shipped, plus what the first day of use turned up.

- **Maps that Unity static-batched now arrive.** Their geometry lives only on the GPU, so the
  exporter cannot read it and says so; the same mesh is read back from the map's own `.zipmod`
  instead. A set that imported as bare empties, floor included, now imports whole.
- **Chain colliders land where they can be seen.** *Add collider* placed the empty at the 3D
  cursor, which for a character standing where Studio put her is usually far off screen; it now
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
