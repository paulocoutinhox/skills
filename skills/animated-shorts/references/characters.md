# Characters

Read this when you design the cast, draw faces and outfits, place cards in the 3D world, light them
or animate walks, blinks, crowds and effect sprites. Keep drawing in one file, such as `toon.ts`,
casting and posing in `cast.ts`, and card lighting in `cardshade.ts`.

## Drawing space

Draw each character with Canvas2D on a 600 x 1000 design canvas with the soles at y = 975. In the
world, 1000 units are 2.16 m, and the card pivot sits at the feet. A small pen helper with polygon,
ellipse, line and stroke calls keeps the drawing code short. Here `W` is head width, `HH` is head
height and `u` is 1 % of `W`.

## Body

| Build | Shape |
| --- | --- |
| Adult | Head half-width 118, torso 1.10 HH, legs 1.40 HH, about 3.5 HH tall, torso 0.80 W wide |
| Stout | Torso 1.15 HH, legs 1.32 HH, torso 0.92 W wide, rounder belly |
| Child | Head half-width 112, torso 0.85 HH, legs 1.0 HH, about 2.85 HH tall, torso 0.72 W wide |

Short bodies of 2.7 HH with thick tube limbs read as baby-like stickers. Make bodies longer and limbs
thin. Do not shrink the heads.

- **Head:** a bean, not a circle or a plain ellipse. Height / width 0.94, a slightly pointed crown, a fuller jaw, narrower toward the chin, a 6 to 10 % bulge on the side the character faces, a tilt of up to ±4° and a little seeded contour noise. Every value comes from a seed per character, so each one keeps its own face.
- **Torso:** an upright bean, widest low, with a round bottom and no neck. The head overlaps the top. Clip clothing to the torso so belts and sashes wrap it. Use at most about five details, such as buttons, a belt or a sash.
- **Limbs:** single strokes with no tubes, knees or elbows in front view. Legs 5.8u, arms 5.2u, coloured as a mix of the cloth and the ink. Arms hang outside the torso, or they vanish into it. Hands are ink dots of radius 5.5u. Feet are short strokes.
- **Side view:** the far arm and leg are darker, mixed about 0.7 with ink.

## Outline and colour

- Outline in dark plum `#241726`, never pure black, which crushes on screen.
- Vary width with `w0 * (1 + 0.45 * cos(angle - thickAngle))`, `w0 = 5u`, about 3 to 1 from thick to thin. Put the thick side away from the light and toward the ground.
- Hats and props use 0.85 x `w0`. Inner lines are thinner: brows taper from 5u to 2.5u, the mouth is about 4u, cloth seams 1.5 to 1.8u.
- Skins such as `#ffe2c2`, `#f5c9a0`, `#ecd0b6` and `#c99067`. Faces must read at a brightness of 0.85 to 0.93 on screen.
- Shade colours inside the drawing: skin x (0.96, 0.86, 0.84), cloth x (0.64, 0.66, 0.74). Use a soft radial gradient on the head toward the light and a linear gradient on the torso, never a hard cel edge.
- No blush and no catchlights in the eyes.
- Hats in dark grey such as `#3a3d47`, not black, so the plum outline still reads.
- Pick 4 to 6 coat colours by character index.

## Faces

Place eyes slightly toward the facing side, about ±13u apart, brows about 20u above, and the mouth
about 20u below. Draw the face last so brows can overlap a brim. Keep a library of about 14
expressions:

| Expression | Eyes | Brows | Mouth |
| --- | --- | --- | --- |
| Neutral | Half-lidded | Flat | Small smirk |
| Stern | Half-lidded | V shape | Frown |
| Grin | Happy arcs | Raised | Open D with teeth |
| Laugh | Squeezed `> <` | High | Big D with tongue |
| Whistle | Dashes | Raised | Small o |
| Nervous | Small ovals | Worried | Wave plus a sweat drop |
| Shock | Big white circles with tiny pupils | Raised arcs | Tall O |
| Relief | Happy arcs | Soft | Wide smile |
| Dazed | Spirals | Worried | Wave, with circling stars |
| Pained | One squeezed, one lidded | Worried | Teeth box |

A profile face has one eye, a tapered brow, a small nose tick and a smaller mouth near the front edge.
Hats sit low, cover the top quarter to two fifths of the head, sag a little at the base and tilt
with the head.

## Cards in the 3D world

- Each character is an upright billboard, a flat card that turns to face the camera, here only around the vertical axis. Put it on the `NOINK` layer so world ink skips it.
- Cut out the shape with an alpha test of 0.5, which drops pixels under half opacity, and keep alpha-to-coverage off. With it on, MSAA (multisample anti-aliasing, which smooths edges) leaves 1 px seams on blurred far cards.
- Choose the side view when the cosine between the camera and the walk direction drops below about 0.57. Mirror side cards when the walk runs left on screen. Choose the view from the frame where the camera key ends, so it never flips mid-glide.
- Pick texture size by distance: 1800 x 3000 under 3.2 m, 1080 x 1800 under 6.5 m, 480 x 800 under 16 m, 240 x 400 beyond.
- Cache drawings by outfit, rounded pose, expression and light, so soldiers marching in step share one canvas.
- Round the light direction on the card to 45° steps to keep the cache small.

## Card lighting

Cards must look lit by the scene, not pasted on. An emissive glow flattens them, and no grade can
recover that.

- Use a Lambert material, three.js's simple matte material, with a patched shader and no emissive glow. Tint by the scene light colour at a 0.55 share, normalised so faces keep the same value in day and golden light.
- Where a cast shadow falls on a card, dim it only to about 0.86, never to black.
- Add a side gradient toward the real sun: about 14 % on the head and 10 to 15 % on the torso, with a lavender tint on the far side. Lift the sunny side by about 4 % and the top of the head by up to 5 % under a high sun.
- Golden hour only: a warm inner rim about 2 px wide on the sunny edge of the head and torso, colour `(0.95, 0.52, 0.16)`. Never draw the rim as an offset outer copy, which frames every hat like a picture.

## Contact and shadows

- Day: cards do not cast. Draw a multiply blob on the ground before the cards, with no mipmaps, about 0.52 x 0.40 m, blue-violet with a dark core, plus a soft tail away from the sun of length `1.6 / tan(sunElevation)` m clamped to 0.5 to 2.4 m.
- Golden: cards cast real long shadows, plus a lighter blob.
- A character sitting in water gets a darker waterline blob.

## Motion

| Motion | Rule |
| --- | --- |
| Front-view walk | Bob 2.5 % of body height for a march, 1.5 % for a stroll, lowest at foot contact. Sway ±1.6° or ±1.0° about the hips. Arms swing against the legs |
| Side-view walk | Two-bone legs, a thigh and a shin that bend at a knee pointing forward. The planted foot slides back at walking speed, the swinging foot lifts and lands with zero ground speed. Lean `4 + 3 * cos(4π * phase)` degrees. Steps of 0.8 m at 2 steps per second for a march, 0.7 m for a stroll |
| Blinks | 4 frames: half, shut, shut, half. Gaps seeded per character at 15 to 69 frames. Force a blink across every expression swap |
| Crowds | About 7 head seeds x 4 outfits, small position jitter, expressions set by index such as every third laughs. Extras react only inside cue windows |

## Effect sprites

Effects are flat unlit cards: bursts of about 10 rays with a white core for 5 frames on a hit and
longer on a big break, music notes that rise about 0.85 m over 1.7 s and wobble, splash crowns with
falling droplets, dust puffs, circling stars, strain ticks, water rings and speed lines. Quantise
their timing to whole frames so their canvases can be cached.

## Traps

| Trap | Fix |
| --- | --- |
| A swing with one rope behind the child reads as a hanging | Two ropes to a wide seat with the child between them, and a frame that clears the arc |
| Thick limbs and ball hands look like stickers | Ink strokes and ink-dot hands |
| Round symmetric heads look cheap | Bean shape with tilt and a facing bulge |
| A brim covers an eye in side view | Drop or shorten the brim |
| A rail at chest height cuts through characters | Raise the lens to about 2.5 m so rails cross legs |
| A blob shadow fades at low camera angles | Turn mipmaps off on the blob texture |
