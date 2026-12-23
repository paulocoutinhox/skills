---
name: 3d-scene-craft
description: Plan, build and review 3D scenes that are well made and explain their idea at a glance. Use when building or reviewing 3D scenes for demos, samples, tests, showcases and small games with an engine's API, procedural meshes or models made in Blender and exported to glTF. Covers the scene brief, gray blockout, modeling at real scale with clean normals and closed meshes, materials and palette, key, fill and rim light with exposure, camera framing clear of UI overlays, labels, legends and visible state changes, readable motion, rig sockets, morph targets and additive clips, and a strict review of captures that catches defects such as shadow acne, noise that never settles, z-fighting, inverted faces and floating objects.
license: MIT
---

# 3D Scene Craft

Build a 3D scene that a person understands in three seconds and that holds up when someone looks closely. A scene that renders is not finished. It is finished when every capture shows the idea it was built for, with clean shapes, readable light, a clear camera and no visual defect.

This skill owns the craft of the scene: the brief, the shapes, the materials, the light, the camera, the labels, the motion and the review. It works with any engine, with meshes built in code and with models made in Blender. The engine's own documentation, or a skill for that engine when one is installed, owns its API, its file layout and its build commands. Use that source for how to call things, and this skill for what to build and how to judge it.

Read [sources](references/sources.md) for the evidence behind each rule.

## Settle the inputs

Read the project before you ask anything: the engine's coordinate and unit conventions, the existing scenes and samples, the art style guide, the UI that sits over the scene and the way the project takes screenshots. Then settle these inputs.

| Input | What to decide |
| --- | --- |
| Purpose | One sentence that says what the scene shows, such as "A crane lifts a crate by a hook that hangs from a cable" |
| Three-second message | What a viewer must notice first, such as "The hook carries the crate up" |
| States | Every state the scene shows, such as idle, lifting, lifted, with what changes between them |
| Conventions | Up axis, forward axis, handedness, units, front-face winding and depth range of the engine |
| View | Window or canvas sizes, orientations and every UI element that covers part of the view |
| Style | The project's style guide, or the default stylized low-poly look of this skill |
| Asset source | Engine primitives, meshes built in code, Blender models exported to glTF, or existing assets |
| Target hardware | The weakest GPU and screen the scene must run on |
| Capture method | How to save a frame at a chosen time and two frames in a row |

Use these defaults when the project has none: meters, real-world sizes, a stylized low-poly look with soft bevels, five to eight hues plus neutrals, a 35 to 50 mm camera on a 36 × 24 mm sensor, and the subject filling 40 to 70 percent of the free view. Ask before you build when the purpose or the three-second message is missing, because every later choice depends on them. Ask when the engine's conventions are unknown and cannot be read from its docs, because a wrong axis turns every attached item and every light the wrong way.

Write the inputs into a scene brief from [the brief template](assets/scene-brief.md). Keep it next to the scene or in the task notes, and check every capture against it.

## Workflow

Each step ends with a capture or a check. Do not start the next step on a step that failed.

1. **Concept.** Write the brief: purpose, three-second message, states, the list of things the viewer must notice and the looks that would count as failure. One scene shows one idea. When the brief needs two ideas, make two scenes or two clearly split halves.
2. **Blockout.** Place gray boxes, cylinders and spheres at real size. Set the camera, the UI overlays and the ground first. Capture one frame. The idea must already read in gray. Fix the layout now, because moving the camera after the detail work hides the detail.
3. **Model.** Build each object with real proportions, a pivot at its base, closed meshes, faces that point out and normals that are split at hard edges and smooth on curves. Give shapes that deform, such as mouths, joints and cables, enough vertices to bend. Read [modeling](references/modeling.md). For models built in Blender, read [Blender scripting](references/blender-scripting.md).
4. **Materials and palette.** Use metallic-roughness materials with a small palette and strong value contrast between the subject and what is behind it. Check the frame in grayscale. Read [art direction and materials](references/art-direction-and-materials.md).
5. **Light.** Light the subject with a key light, a softer fill and a rim when the edge gets lost. Add sky or ambient light and shadows that touch the ground. Set exposure so whites keep detail and shadows keep shape. Read [lighting and camera](references/lighting-and-camera.md).
6. **Camera.** Choose the focal length and the angle that show the concept, frame the subject at 40 to 70 percent of the view that UI leaves free, and keep a clear foreground, middle and background. Read [lighting and camera](references/lighting-and-camera.md).
7. **Readability.** Show what the scene is about: labels with leader lines, a legend for every color code, state changes that are visible, before and after splits when the idea is a difference. Read [readability](references/readability.md).
8. **Motion.** Animate with easing and timing a person can follow, hold each state long enough to read it and loop with a pause. Attach items through sockets with the right axes, and layer additive clips over a base pose. Read [animation and rigging](references/animation-and-rigging.md).
9. **Review.** Capture several moments and two frames in a row of a still moment. Judge every image against the brief and give each one a verdict: good, defect or weak, with its cause. Fix causes and capture again until every image is good. Read [defects and review](references/defects-and-review.md) and fill [the review sheet](assets/review-sheet.md).

## Choose where each model comes from

| Source | Use it for | Watch for |
| --- | --- | --- |
| Engine primitives | Ground planes, simple props, markers, gray blockouts | Boxes and spheres stacked into a "model" look crude. Use them as parts of a real shape, not as the shape. |
| Meshes built in code | Rocks, terrain, ropes, gears, shapes with parameters, many variants from one seed | Random offsets break faces. Build from a method that stays closed and convex where it should, then smooth by angle. |
| Blender from a script | Characters, faces, hooks, vehicles, anything with curves, bevels, rigs or morph targets | Axis conversion, applied scale, shape keys lost when modifiers are applied on export. Validate every file. |
| Existing assets | Anything the project already has in its style | A license that allows the use, the same style, and the same scale. |

A recognizable object needs its recognizable features. A crane hook is a thick curved J with a pointed tip, a shank and an eye for the cable, not a flat plate with a ball. Look up the real object, list its three to five defining features, and model those first.

## Worked example

The brief says: "A crane lifts a crate by its hook. The viewer must see that the hook carries the crate up, and that the cable shortens."

- **Blockout.** A boom 12 m long on a tower 15 m tall, a cable as a thin cylinder 2 cm thick, a hook block 0.5 m tall, a crate 1.2 m wide on the ground. Camera at 50 mm, 3/4 view from slightly below the crate's top, so the cable and the boom tip are both in frame. The settings card at the bottom covers 25 percent of the height, so the free view is the upper 75 percent and the crane is framed inside it.
- **Model.** The hook is a curve with a round cross-section that tapers to a tip, a straight shank and an eye, made in Blender with a curve bevel, converted to a mesh, bevelled at the eye and smoothed by angle. The crate has bevelled edges 1 cm wide so its edges catch light. The cable is a cylinder with eight sides whose length is set by the lift.
- **Light and camera.** A warm sun at 40 degrees above the horizon from the camera's left as the key, a cool sky as fill, a ratio of about 3 to 1, shadows that land on the ground next to the crate.
- **Readability.** A label "Cable length 8.0 m" with a leader line to the cable that updates while it moves. The crate turns from gray to the accent color when it leaves the ground, explained by the legend "Lifted".
- **Motion.** The lift eases in and out over 2 seconds, holds the lifted state for 1.5 seconds, lowers and pauses 1 second before the loop.
- **Review.** Captures at rest, mid-lift, lifted and back on the ground, plus two frames in a row at rest. Mid-lift shows the hook upside down because its socket's up axis points down. Verdict: defect, socket axis. The fix turns the socket, not the hook mesh, and the next set of captures is good.

A failing case: a garden of nodes where each node carries a tag, and the captures show green spheres on grass with no tag in sight. Every image renders cleanly, but the verdict is weak, because the purpose is the tags and nothing shows them. The fix adds a label over each node with its tag, colors the nodes by tag with a legend, and highlights the result of the query.

## Quality bar

- Every object has its real size, its pivot at its base and sits on the ground or visibly hangs from something.
- No face is inverted, no mesh is open where it should be closed, and no hard edge shows a smooth gradient or a dark wedge.
- The subject separates from the background in grayscale.
- Shadows touch the objects that cast them, and no surface shows speckles, stripes or crawling edges.
- Two frames in a row of a still moment are the same, apart from motion the scene really has.
- The subject fills 40 to 70 percent of the free view, no part of it sits under UI, and nothing important touches the frame edge.
- A person can say the three-second message from one capture, and every color code has a legend.
- Motion eases, holds each state long enough to read it and never snaps.

## Boundaries

- Fix the cause of a defect. Never hide it by moving the camera away, darkening the scene, adding fog or cutting the frame. When the cause sits in the engine, such as a shadow filter that never settles, report it to the owner of the engine with the captures, and do not cover it inside the scene.
- When the engine lacks something the brief needs, such as morph targets or soft shadows, say so with the exact missing capability and offer a design that works within what exists.
- Use only art, models, textures and fonts that the project may use. Take ideas from real objects, never another product's look or assets.
- A capture you did not look at is not evidence. Open every image, zoom into the subject and the edges, and write what you saw.
- Report each scene with its brief, its captures, their verdicts and the checks that ran. Keep a scene that is not yet good marked as in progress.

## Resources

- [Modeling](references/modeling.md): scale, bevels, normals, closed meshes, pivots, levels of detail and vertex density for deformation.
- [Blender scripting](references/blender-scripting.md): headless scripts with bpy, export to glTF 2.0 and validation.
- [Art direction and materials](references/art-direction-and-materials.md): stylized low-poly and toon looks, palette, value contrast and PBR materials.
- [Lighting and camera](references/lighting-and-camera.md): key, fill and rim, sky and ambient, shadows, exposure, focal length, framing and safe areas.
- [Readability](references/readability.md): one idea per scene, labels, legends, state changes and before and after splits.
- [Animation and rigging](references/animation-and-rigging.md): easing and timing, bind poses, sockets and additive clips.
- [Defects and review](references/defects-and-review.md): common defects with their causes and the review procedure.
- [Sources](references/sources.md): the specifications, documents and books behind the rules.
- [Scene brief](assets/scene-brief.md) and [review sheet](assets/review-sheet.md): templates to copy into the project or the task notes.
