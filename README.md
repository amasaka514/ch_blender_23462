# 燕归  /  Tsubame

GT #23462  ·  Blender 5.2.6 LTS  ·  Cycles  ·  1 unit = 1 metre

Open [Tsubame.blend](Tsubame.blend) at frame 1. Press F12 for the cover. Solid viewport colours make the geometry easier to edit. The ink shells, transparent lenses, highlights and illustrated shading appear in the render. A short bilingual guide is in the **START HERE • 燕归** text block.

## Rendered views

| Camera | File | Dimensions | Glance and Soft hello |
| --- | --- | --- | --- |
| CAM • Portrait | [Portrait](01_Portrait.png) | 1740 × 1780 | Both 1 |
| CAM • Cover | [Cover](02_Cover.png) | 1320 × 2200 | Both 0 |
| CAM • Front | [Front](03_Front.png) | 1020 × 2150 | Both 0 |
| CAM • Side | [Side](04_Side.png) | 1020 × 2150 | Both 0 |
| CAM • Back | [Back](05_Back.png) | 1020 × 2150 | Both 0 |

Set the active camera and its matching resolution at 100%. Each camera in this table stores its dimensions in **preferred_pixels**. The stills use 12 samples and the Standard view transform. Z is up and the front faces −Y. The colour ramps, view-dependent fill, ink, fibre patterns, acetate and painted vertex attributes are editable in the material nodes. The studio lights can be used to inspect surfaces with a diffuse material.

## Following a lock from root to tip

Open **LOCKS • 发束索引** in Blender's Text Editor. The table maps H01 through H61 to object names and their positions. Search for the object name in the Outliner. In a front view, the character's anatomical left (.L) is on screen right.

| Region | Editable meshes | Location |
| --- | ---: | --- |
| Fringe | 8 | 03 Chignon → 01 Fringe |
| Temples and ear contours | 19 | 03 Chignon → 02 Temple |
| Back of the head and nape | 16 | 03 Chignon → 03 Nape |
| Interwoven plait strands | 6 | 04 Braid.L and Braid.R |
| Ends below the ties | 12 | 04 Braid.L and Braid.R |

**Velvet • roots** provides a separate continuous underlayer beneath the beret. The crown and hidden root paths were inferred from the visible parting, head shape and low braid joins. The same two braids pass over the shoulders to the front in every camera. The illustration's rear view was used for the nape and parting. There is no second set of plaits on the back.

1. Select a lock, enter Edit Mode, deselect the vertices and use the Select button for **01 Root**, **02 Sweep** or **03 Tip** in Vertex Groups. Each group is an editing selection. Make a small change with connected proportional editing and check the neighbouring layers from two cameras.
2. In Object Mode the corresponding fine ink and lustre curves follow each mesh's transform. When reshaping individual vertices, refit the accent curves by hand. The 36 **Wisp** curves are independently editable. Use their handles to tune the loose arcs. Inspect the tips and silhouette with the hat visible again.
3. Check **Fore**, **Flank**, **FlankR**, **Fall**, **FallR**, **BackLocks** or **BackTurn** at 728 × 660. Use **Tail** at 630 × 732, **TailS** at 570 × 732 and **Part** at 712 × 712. Temporarily disable **05 Millinery** and **05b Swallow • satin stitch** in the render to see the crown in Part.

At viewport subdivision the 61 locks and underlayer had closed surfaces, positive signed volume and no detected intersections between non-adjacent faces within each mesh. All connect to the head through the mesh contact network. All 36 loose curves meet hair geometry. The mesh test detected no intersections with the ears or lenses. Root layers overlap intentionally, as do the strands that form each braid. The [audit](evidence/audit.json) lists the lock IDs, control-ring positions, curve counts and the 24 plait-to-clothing checks. It also records the ten matched test renders after reopening an identical copy from a new directory. These tests use the saved pose and exclude decorative ink shells.

## Ears and upper body

- **Auricle.L** and **Auricle.R** each consist of one closed, subdivided mesh with 14 selection groups. The helix turns inward over the scapha. The two crura of the antihelix border the triangular fossa. The helical root divides the conchal bowl. Tragus, antitragus, intertragic notch and lobule are modelled in the same continuous surface. The canal ends in a shallow recess. The **Cartilage wash** attribute tints the folds.
- In Edit Mode, deselect all vertices, select a vertex group and click **Select** to inspect its region. The groups can overlap where the cartilage folds join. The ear root joins the head and the glasses rest against the ears.
- **Clavicle • neck** has six selection regions for the nape, side of the neck, shoulder slope, chest, thoracic curve and waist. **Cambric • tuck** has four regions for editing the garment. Keep the shirt, collar, sleeves, scarf, plaits and waistband aligned if changing the pose. The meshes beneath the clothing are simplified.
- Inspect **CAM • Ear** and **EarAngle** at 610 × 650, **EarOther** at 550 × 600, **Line** at 635 × 940, **LineAngle** at 748 × 940 and **LineFront** or **LineBack** at 780 × 940.

## Face, hands and assembly

- Select **Suzu • cheek to chin**. In Object Properties → Custom Properties, set **Glance** between 0 and 1 to move both irises, pupils and highlights toward the portrait camera. Select **Petal • lip parting** and change Mesh Data → Shape Keys → **Soft hello** to open the smile. The lip contours follow via drivers. Both values are saved at 0. The test exercised each control at 0, 0.5, 1 and 0.
- The head has six edit selections. Each **Metacarpus** is a continuous closed mesh with five digit selections and fourteen phalanx selections. The nails and crease curves remain separate. Use **F** or **S** at 755 × 735 for the face. Use **HF**, **HS**, **HB** or **Far wrist** at 420 × 720 and **HQ** or **Far palm** at 460 × 720 for the hands.
- Reveal the assembly pivots in collection 00 with the eye icons in the Outliner. **OPTICAL • bridge** carries the rims, lenses, bridge, nose pads, hinges and temples. **HAT • bias** carries the crown, seams and **PIN • swallow** embroidery. **BRAID.L** and **BRAID.R** each contain three interwoven strands, a ribbon and a tassel. Both plaits hang over the chest in every view.
- The cloth panels, collar, tape, neckerchief, knot, cuffs, waistband, 20 pleats and hem are editable. Subdivision Surface, Solidify, drivers, Track To and Limit Scale are preserved. Materials and geometry are embedded in the file. No external images, linked libraries, runtime scripts or add-ons are required.
- This is a clothed still character. There is no skeletal rig, animation, simulation, Geometry Nodes setup or MP4. UVs are local to each part. Open base surfaces on garment panels and eye inlays are intentional. This project does not include motion testing, a unified game atlas or a print-ready single solid.

## Editing exercise

Shorten the pleated panel by 10% while keeping the waistband fixed.

1. In the Outliner select **HEM • length**. Under Item → Transform, change local Scale Z from 1.00 to 0.90. The panel, 20 crease lines and hem trim move together.
2. Measure the world-space Z bounds of **Kilt • 20 pressed returns** and **Waistband**. The target height ratio is 90% within 0.1 percentage points, with less than 0.1 mm of waistband drift.
3. Return Scale Z to 1.00. The original length is saved in the project.

| Measurement | Original | Shortened |
| --- | ---: | ---: |
| Panel height | 601.283 mm | 541.155 mm |
| Lowest point | 448.959 mm | 509.063 mm |
| Waistband top | 1087.367 mm | 1087.367 mm |

The [original](evidence/before.png) and [shortened](evidence/after.png) renders use the same front camera, 510 × 1075, at five samples. The [audit](evidence/audit.json) records the relocated-file comparison, surface checks, ear relief, blouse sections, expression tests and skirt reset. [Contact checks](evidence/contacts.json) cover selected pairs. Zero indicates contact or overlap. The tests do not establish global collision freedom.

## Origin and scope of use

We generated the character turnaround (turnaround.png) with GPT Image for this project from our own design brief. It served as the sole visual guide for modelling. The anatomical relationships and terms for the outer ear were checked against [Hunter et al., Elements of morphology](https://onlinelibrary.wiley.com/doi/full/10.1002/ajmg.a.32599). The reference and publication are excluded from the package.

The geometry, curves, material nodes, expressions, studio and renders were authored for this commission with AI-assisted procedural Blender modelling. No third-party model, texture, HDRI, music, external script or other artwork was imported. Under the terms of order #23462, the customer may use the delivered Blender project and renders for AI model training, evaluation and internal analysis, and may modify them and derive new Blender tasks and assessment materials from them.
