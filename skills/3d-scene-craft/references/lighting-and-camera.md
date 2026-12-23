# Lighting and camera

This reference covers how light shows the shapes of a scene and how the camera frames its idea. Light and camera are decided together, because a key light only works from the side the camera sees.

## Key, fill and rim

Three lights with clear jobs show the shape of a subject. Most outdoor scenes get all three from the sun, the sky and a bounce.

| Light | Job | Placement |
| --- | --- | --- |
| Key | The main light that shows form and casts the main shadow | 30 to 60 degrees to the side of the camera and 30 to 50 degrees above the subject. Outdoors this is the sun. |
| Fill | Lifts the shadow side so shapes stay readable | Opposite the key, lower and softer. Outdoors this is the sky and the light that bounces off the ground. |
| Rim | Draws a bright edge that lifts the subject from a dark background | Behind the subject, opposite the camera, above it. Use it only when the edge gets lost. |

The key to fill ratio sets the mood. About 2 to 1 is soft and friendly, 3 to 1 is a balanced default for demos and 4 to 1 or more is dramatic. Measure it by the brightness of the lit side against the shadow side in a capture, not by the light settings alone, because the fill also includes ambient and bounce light.

Avoid a key light from the camera's direction, which flattens every shape, and a key light from straight above, which hides faces and leaves black eye sockets. Avoid several lights of the same strength from different sides, which give crossed shadows and no clear form.

## Sky and ambient light

Ambient light is the light that comes from everywhere, mainly the sky. Without it, shadow sides go black and the scene looks like it floats in space.

- Use the sky color for ambient light from above and the ground color for light from below. A hemisphere light or an environment map does this.
- Tint the key warm and the ambient cool for daylight, or the other way around for night and interiors. The difference in temperature separates lit and shadowed sides without darkening them.
- Add ambient occlusion where objects meet, so corners and contact points darken a little. Check that it stays local and does not paint dark halos around objects.

## Shadows that ground objects

A shadow tells the viewer where an object stands. A box without a contact shadow floats.

- Every object that stands on the ground must show a shadow or a contact darkening where it touches.
- Angle the key so shadows fall to the side and slightly toward the camera, where the viewer sees them. A sun straight behind the camera hides every shadow behind its object.
- Fit the shadow map to what the camera sees, not to the whole world. A tight fit gives sharp shadows, and a loose fit gives blurry, blocky ones.
- Tune the depth bias until the lit surfaces show no speckles and the shadows still touch the objects. Read [defects and review](defects-and-review.md) for shadow acne and detached shadows.
- Keep shadow edges soft enough to look natural and stable. A soft edge that flickers between frames is a defect, not a style.

## Exposure

Exposure maps the light of the scene to the brightness of the screen. Physical light values range widely: direct sunlight gives tens of thousands of lux, an office a few hundred. Exposure value, EV100, describes a camera setting. About 15 suits bright sun, about 12 an overcast day and about 7 to 8 a lit interior.

- Set the exposure once for the scene, and keep it fixed while you judge light. Automatic exposure that changes with the view makes every capture different.
- Whites should keep detail: the brightest lit surface of a light material stays below full white. Shadows should keep shape: the shadow side of a dark material stays above black.
- Use a tone mapper that keeps hues, such as the Khronos PBR Neutral tone mapper for product-like views, or the filmic curve of the project for scenes. Apply it once, at the end of the frame.
- Check the histogram or the grayscale capture. A frame squeezed into the middle grays looks flat, and a frame with large clipped areas looks harsh.

## Focal length

Describe focal length as the millimeters of a camera with a 36 × 24 mm sensor, because people know those numbers. The vertical field of view follows from the sensor height of 24 mm.

| Focal length | Vertical field of view | Use |
| --- | --- | --- |
| 24 mm | About 53 degrees | Interiors and wide spaces. Stretches objects near the edges. |
| 35 mm | About 38 degrees | Scenes with several objects and their surroundings. |
| 50 mm | About 27 degrees | A natural default for a subject in its setting. |
| 85 mm | About 16 degrees | A single object, a face or a product. Flattens depth a little and avoids distortion. |

The vertical field of view is `2 × atan(12 / focal length)` in degrees for this sensor. When the engine takes a field of view, convert once and keep the focal length in the brief.

Place the near plane as far out as the scene allows, such as 0.1 m for a scene of a few meters and 0.5 m for a city block, and the far plane just past the farthest object. Depth precision depends mostly on the near plane, so a near plane of 0.001 m invites z-fighting.

## Framing

Frame the subject so it fills 40 to 70 percent of the view that UI leaves free, measured on its larger side. Below 40 percent the subject gets lost, and above 70 percent it touches the edges and loses its context.

To place a camera for a subject of height `h` meters that should fill a fraction `f` of the frame height, use the distance `d = h / (2 × f × tan(vertical field of view / 2))`. A subject 2 m tall at 50 percent with a 50 mm lens needs about 8.3 m.

- Show a foreground, a middle ground and a background. The subject lives in the middle ground. A low foreground element, such as grass or a rail, gives depth, and a simple background gives context without competing.
- Put the subject on or near a third of the free view, and leave room in the direction it moves or looks.
- Keep the horizon away from the exact middle and away from the subject's neck or top edge.
- Keep every important part inside the frame. A cut at the frame edge reads as a mistake unless it is clearly on purpose, such as a close-up.

## Safe areas and UI overlays

UI covers part of the view: headers, cards, buttons, touch controls, captions and the system's insets on phones. The camera must frame the subject inside the view that stays free.

1. List every overlay and its size at each target size and orientation.
2. Compute the free rectangle: the view minus the overlays and the system's safe-area insets.
3. Add a margin of 5 percent of the width and height inside the free rectangle, the graphics-safe margin of broadcast practice, for labels and the subject's edges.
4. Frame the subject inside that rectangle. When the engine supports an off-center projection or a viewport, use it so the free rectangle becomes the camera's center. Otherwise aim the camera so the subject's center lands in the middle of the free rectangle.
5. Capture at every target size and orientation, because a frame that fits a wide window often cuts the subject on a tall phone.

## Angles that show the concept

Pick the angle that shows the idea, not the default angle of the editor.

| Idea | Angle |
| --- | --- |
| A layout, a garden, a grid or a path | Three-quarter view from 30 to 45 degrees above, so ground and height both read |
| Height, lifting or falling | Lower camera, slightly below the action, with the vertical axis clear |
| A character, a face or a hand | Eye level or slightly above, three-quarter from the front |
| A mechanism | Three-quarter view that shows the moving part and what it moves together |
| A profile or a cross-section | Straight side view, only when the idea is the profile |

Avoid straight front, side and top views for 3D ideas. They hide depth and make 3D look like 2D. Move the camera only when the motion helps the idea, such as a slow orbit that shows a shape from several sides, and keep it still while the scene changes state, so the viewer sees the change and not the camera.

## Light and camera checklist

- [ ] The key comes from the side and above, the fill lifts the shadows and the rim appears only where edges get lost.
- [ ] Every grounded object shows a shadow or contact darkening that touches it.
- [ ] Exposure is fixed, whites keep detail and shadows keep shape.
- [ ] The focal length and angle suit the idea, and the near plane sits as far out as the scene allows.
- [ ] The subject fills 40 to 70 percent of the free view at every target size, with nothing important under UI or at the edge.
