# 3D scene prompts

3D scenes for demos, samples, tests, showcases and small games, built with an engine's API, meshes made in code or Blender models exported to glTF. Read [how to use the prompts](../task-prompts.md) before you copy one.

## Build a 3D scene

```text
Use 3d-scene-craft from paulocoutinhox/skills.
Read [SKILLS_ROOT]/3d-scene-craft/SKILL.md and name the path really loaded. If it is missing, say so.
When the engine has its own skill in this collection, such as haylen-app, read it too for the API and the build commands.

Build [SCENE] in [REPOSITORY] with [ENGINE_AND_VERSION] for [TARGET_SIZES_AND_PLATFORMS].
Purpose and three-second message: [PURPOSE_AND_MESSAGE]. States: [STATES].
Style guide: [PROJECT_GUIDE_OR_DEFAULT]. Model source: [PRIMITIVES_CODE_BLENDER_OR_EXISTING_ASSETS].
UI that covers the view: [OVERLAYS].

Read the engine's coordinate and unit conventions and the existing scenes first. Write the scene
brief from the skill's template. Block the scene out in gray at real size with the camera and the
UI in place, and capture it before any detail. Model every object in meters with bevels, clean
normals, closed meshes and a pivot at its base. Build Blender models from a headless script, export
them to glTF and run the glTF Validator on each file. Apply the palette, light and exposure, frame
the subject inside the free view, and add the labels, legends and visible state changes the brief
names. Animate with easing and holds.
Review with captures of each key moment and two frames in a row of a still moment, at every target
size. Give each image a verdict of good, defect or weak with its cause, fix the causes and review
again until every image is good. Report an engine limit instead of hiding it inside the scene.
Deliver the scene, its brief, the model scripts, the validator results, the captures with their
verdicts and the checks that really ran.
```

## Review a 3D scene

```text
Use 3d-scene-craft from paulocoutinhox/skills.
Read [SKILLS_ROOT]/3d-scene-craft/SKILL.md and its references/defects-and-review.md, and name the path really loaded. If it is missing, say so.

Review [SCENES] in [REPOSITORY] at [REVISION] without changing them.
Purpose of each scene, or where its brief lives: [PURPOSES_OR_BRIEFS]. Target sizes: [SIZES].
Capture method: [HOW_TO_SAVE_A_FRAME_AT_A_CHOSEN_TIME].

Write down each scene's purpose and three-second message, from its brief or from its code and docs
when no brief exists. Capture each key moment and two frames in a row of a still moment at every
target size, capturing only the scene's window. Look at every image at full size and zoomed in.
Check it against the purpose and against the defect list: shapes, normals, winding, scale, ground
contact, shadows, noise, z-fighting, aliasing, framing under UI, value contrast, labels, legends and
motion. Fill the review sheet with a verdict of good, defect or weak for each image, its cause and
the fix you suggest, ordered by how much it hurts the scene's idea. Do not mark a scene good because
it renders without errors.
```
