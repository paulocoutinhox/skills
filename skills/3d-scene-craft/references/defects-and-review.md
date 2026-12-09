# Defects and review

This reference lists the visual defects that 3D scenes show most often, with their causes and fixes, and then gives the review procedure that finds them. Fix the cause of each defect. Moving the camera, darkening the frame or adding fog leaves the cause in place for the next scene.

## Common defects

| Defect | What it looks like | Usual causes | Fix |
| --- | --- | --- | --- |
| Shadow acne | Speckles, stripes or moiré patterns on lit surfaces, often on slopes | Depth bias too small, a light frustum fitted too loosely, low depth precision of the shadow map | Use a slope-scaled depth bias or a normal offset, fit the light's projection and its near and far planes tightly to what the camera sees |
| Detached shadow, called peter-panning | A gap between an object and its shadow, so the object seems to float | Depth bias too large, thin geometry, front-face culling in the shadow pass | Lower the bias, give thin walls a back side and real thickness, add a contact shadow or ambient occlusion |
| Shimmering shadow edges | Shadow edges crawl when the camera moves | The light projection moves by fractions of a texel each frame | Snap the light projection to whole texels and keep its size constant |
| Blocky shadows | Stair steps along shadow edges | Too few shadow texels for the area the camera sees | Fit the projection to the view, use cascades for large views, filter the edges |
| Noise that never settles | Grain in shadows, ambient occlusion, reflections or fog that changes every frame, even when nothing moves | Random sampling without temporal accumulation, history thrown away every frame, wrong motion vectors, a jitter sequence that never repeats or never advances, a camera that moves by tiny amounts | Accumulate samples over frames with reprojection and a sound history test, fix the motion vectors, freeze the camera when still, or switch to a filter with a fixed pattern |
| Z-fighting | Flickering stripes where two surfaces meet at the same depth | Coplanar faces, a near plane too close, a far plane too far | Delete or move one of the faces, push the near plane out, use reversed depth with a floating-point depth buffer |
| Aliasing | Stair steps on edges, thin lines that break up or crawl | No anti-aliasing, details thinner than a pixel, textures without mipmaps | Enable the engine's anti-aliasing, make thin parts at least a pixel or two wide at the viewing distance, generate mipmaps |
| Wrong normals | Dark wedges, black facets, smooth gradients across flat faces, faceting on curves | Normals smoothed across hard edges, normals not exported, normals not renormalized after scaling, morph targets without normals | Split normals by angle, export normals, weight normals by face area, export morph target normals |
| Inverted faces | Surfaces that look see-through or missing from one side, dark faces, light inside a closed object | Winding reversed by modeling or by a negative scale | Recalculate faces to point outside, apply scale, check the face orientation view |
| Under or above the ground | Feet sunk in the ground, a crate hovering a few centimeters up | Pivot not at the base, wrong height in code, a model built in other units | Put the pivot at the base, place objects at ground height from the ground's real surface, convert units at import |
| Wrong scale | A cup as large as a table, light falloff that looks wrong, physics that feels floaty | Mixed units, a model exported with an unapplied scale | Model in meters, apply scale before export, compare with the size table of the modeling reference |
| Smeared or lumpy deformation | A mouth that smears, a face that looks like a blob, elbows that collapse | Too few vertices or no edge loops where the shape bends, single vertices moved without falloff | Add loops around mouths, eyes and joints, move regions with falloff, test the extreme pose |
| Item at the wrong place or angle | A held item upside down, at the wrong hand or drifting during a clip | Wrong joint, a joint looked up by index, socket axes that do not match the item, an axis conversion missed | Name the joint, attach through a socket, turn the socket to the item convention, check bind pose and extreme pose |
| Crude primitive shapes | A hook made of a plate and a ball, a tree made of a cylinder and a sphere | The model was assembled from primitives instead of built from the real shape | List the object's defining features and model them from curves, profiles and loops |
| Clipped subject | The subject cut by the frame edge or hidden under a card, a header or touch controls | The camera framed the whole window instead of the free view | Frame inside the free rectangle with its margin, capture every target size |
| Unexplained state | A test that shows objects but not the tags, the results or the change it is about | Nothing in the frame shows the state | Add labels, highlights, a legend and visible cause and effect |
| Blown or crushed exposure | White areas without detail, shadows without shape | Exposure too high or too low, lights too strong, automatic exposure that wanders | Fix the exposure, rebalance the key and the fill, keep material values away from pure white and black |
| Texture seams and stretching | Visible lines across a surface, stretched patterns | UV islands split in view, UVs not scaled to the surface | Move seams to hidden places, keep texel density even |

## Two frames in a row

Many defects only show over time: noise that never settles, shimmering edges, z-fighting and flicker. Capture two frames in a row of a moment when nothing in the scene moves, after the scene has had time to settle, such as one second after its last change. Then compare them.

- Look at both frames at full size, then at 200 percent on the shadows, the edges and the subject.
- Compare them with an image tool, such as ImageMagick: `magick compare -metric AE -fuzz 1% first.png second.png difference.png` prints how many pixels differ beyond a small tolerance and writes an image that marks them.
- A still moment should give zero differing pixels, or a count that falls to zero as the scene settles. Pixels that keep differing are noise, shimmer or z-fighting. The difference image shows where.
- Repeat for a moment of slow camera motion when the scene has one, and look for edges that crawl.

## Review procedure

Review every scene against its brief before calling it done. A rendered frame is not evidence that the scene works.

1. **Read the brief.** Note the purpose, the three-second message, the states, the list of things the viewer must notice and the looks that count as failure.
2. **Plan the captures.** Choose the first frame, every key state, the middle of each important motion and the last frame, plus two frames in a row of a still moment. Add each target size and orientation the scene runs at.
3. **Capture.** Save each image with the scene, the moment and the target size in its name, such as `crane-lifted-1280x720.png`. Capture only the scene's window or canvas, never the whole screen.
4. **Look at every image.** Open it, look at the whole frame for three seconds, then zoom into the subject, the edges, the shadows, the contact points and the labels.
5. **Check it against the brief.** Ask whether the three-second message reads, whether each listed thing is visible, whether each state change shows its cause and effect, and whether the framing keeps everything inside the free view.
6. **Check it for defects.** Walk the defect table above. Check the grayscale version for value contrast.
7. **Give a verdict.** For each image, write one of three verdicts with its cause:
   - **Good**: it shows what the brief asks and no defect.
   - **Defect**: something is broken, such as an inverted face, acne or a floating object. Name the defect and its cause.
   - **Weak**: nothing is broken, but the image does not explain the idea, such as a test that does not show its results. Name what is missing.
8. **Fix and repeat.** Fix the causes, capture the same moments again and review again. The scene is done when every image is good.

Record the review in [the review sheet](../assets/review-sheet.md): the brief, each image with its moment and size, its verdict and cause, the fixes and the result of the second review.

## Reviewing a scene someone else built

Do the same procedure without fixing anything. Report each defect and weakness with its capture, its cause and the fix you suggest, in order of how much it hurts the idea of the scene. Do not mark a scene good because it matches its code or because it renders without errors.
