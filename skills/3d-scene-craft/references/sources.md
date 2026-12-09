# Sources

Checked: **2026-12-09**. Scope: 3D scenes for demos, samples, tests, showcases and small games, built with an engine's API, meshes built in code or Blender models exported to glTF 2.0. The Blender facts apply to the Blender 5.3 manual and Python API pages of that date, and the glTF facts to the glTF 2.0 specification, revision 2.0.1.

## Specifications and tool documentation

| Source | What it supports here |
| --- | --- |
| [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) | Meters as the unit of all linear distances, right-handed axes with +Y up and the front of an asset facing +Z, the winding of triangles chosen by the sign of the determinant of a node's world transform, flat normals computed when a primitive has none, morph targets as displacements, `mesh.extras.targetNames` for target names, inverse bind matrices and the rule that only joint transforms move a skinned mesh, metallic-roughness materials with a dielectric reflectance of 0.04, and sRGB base color and emissive textures |
| [Khronos glTF Validator](https://github.com/KhronosGroup/glTF-Validator) | The `gltf_validator` command line tool, its JSON report, its nonzero exit code on errors and its `-o`, `-m` and `-a` options. The latest tagged version on the check date was 2.0.0-dev.3.10, also published as the `gltf-validator` npm package. |
| [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | Reference files for checking how an engine loads materials, morph targets, skins and animation |
| [Khronos PBR Neutral tone mapper](https://github.com/KhronosGroup/ToneMapping) | A tone mapper that keeps the hues of base colors, for product-like views |
| [Blender manual: command line arguments](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html) | The `-b`, `--factory-startup`, `-P`, `--python-exit-code` and `--` options |
| [Blender manual: glTF 2.0](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html) | The exporter's support for metallic-roughness and unlit materials, Apply Modifiers, Y Up, Shape Keys and Shape Key Normals, Use Rest Position Armature, and Backface Culling as the source of the double-sided flag |
| [Blender Python API: export scene operators](https://docs.blender.org/api/current/bpy.ops.export_scene.html) | The parameters of `bpy.ops.export_scene.gltf`, their defaults, and the warning that `export_apply` prevents exporting shape keys |
| [Blender Python API: Mesh](https://docs.blender.org/api/current/bpy.types.Mesh.html) | `shade_smooth`, `set_sharp_from_angle` and `validate` |
| [Blender Python API: bmesh operators](https://docs.blender.org/api/current/bmesh.ops.html) | `convex_hull` with its interior and unused outputs, `delete`, `dissolve_limit`, `translate` and `recalc_face_normals` |
| [Blender Python API: Material](https://docs.blender.org/api/current/bpy.types.Material.html) | Materials always use their node tree, so scripts set Principled BSDF inputs without switching nodes on |
| [Blender manual: Bevel modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html) and [Weighted Normal modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/weighted_normal.html) | Bevel width, segments, angle limit and Harden Normals, and normals weighted by face area |
| [Blender manual: normals](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/normals.html) | Recalculate Outside, Flip and the Face Orientation overlay |
| [Blender manual: bone structure](https://docs.blender.org/manual/en/latest/animation/armatures/bones/structure.html) | A bone's local Y axis runs from its head to its tail |
| [Blender manual: cameras](https://docs.blender.org/manual/en/latest/render/cameras.html) | Focal length and field of view, and the sensor that relates them |

## Rendering practice

| Source | What it supports here |
| --- | --- |
| [Common Techniques to Improve Shadow Depth Maps](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/common-techniques-to-improve-shadow-depth-maps) | Causes of shadow acne and peter-panning, slope-scaled depth bias, tight light frustums and near and far planes, snapping the light projection to texels against shimmering, and giving thin walls a back side |
| [Cascaded Shadow Maps](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/cascaded-shadow-maps) | Cascades against perspective aliasing in large views |
| [Depth Precision Visualized](https://developer.nvidia.com/content/depth-precision-visualized) | The near plane as the main factor of depth precision, z-fighting, and reversed depth with a floating-point buffer |
| [A Survey of Temporal Antialiasing Techniques](https://doi.org/10.1111/cgf.14018), Computer Graphics Forum 39(2), 2020 | Temporal accumulation of samples, history validation and the causes of noise or ghosting when either fails |
| *Real-Time Rendering*, fourth edition, 2018 | Physically based materials, metal reflectance values, shadows, anti-aliasing and levels of detail, as a reasoning framework |
| *Physically Based Rendering: From Theory to Implementation*, fourth edition, 2023, [online edition](https://pbr-book.org/) | Light units, cameras and exposure as a reasoning framework |

## Composition, readability and motion

| Source | What it supports here |
| --- | --- |
| [EBU R 95, Safe areas for 16:9 television production](https://tech.ebu.ch/docs/r/r095.pdf) | An action-safe margin of 3.5 percent and a graphics-safe margin of 5 percent on each edge, used here as the margin inside the free view |
| [WCAG 2.2, contrast minimum and use of color](https://www.w3.org/TR/WCAG22/) | A contrast of 4.5 to 1 for normal text and the rule that color is never the only cue |
| [Color Universal Design](https://jfly.uni-koeln.de/color/) | A palette of colors that people with color vision deficiency can tell apart |
| *The Illusion of Life: Disney Animation*, 1981 | Staging, timing, slow in and slow out, anticipation and follow-through as the basis of readable motion |

## Decisions and limits

- The 40 to 70 percent framing range, the bevel widths, the roughness ranges, the durations of moves and the key to fill ratios are working defaults of practice, not standards. Change them when the style guide or the target screen needs it, and write the change into the brief.
- The real-world sizes in the modeling reference are typical ranges. Use the measured size of a specific object when the scene depicts one.
- The 35 mm equivalent focal lengths assume a 36 × 24 mm sensor. Engines that take a field of view need the conversion in the lighting and camera reference.
- Tool versions change. Check `blender --version` and the validator version at work time, and read the API page of the installed Blender when an operator or a parameter differs from the examples.
