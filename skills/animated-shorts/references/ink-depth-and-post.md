# Ink, depth and post

Read this when you build or fix the outline pass, the lens blur, bloom, tone mapping or the grade.
All pixel values are at 1080x1920. Multiply each one by the drawing buffer height / 1920 inside the
shader, reading the height from the renderer with `gl.getDrawingBufferSize`, so a half-size still
and the 1440x2560 final look the same.

## Pass order

1. Ink pass, as its own pass.
2. Lens blur, pre pass.
3. Lens blur, main pass.
4. One merged pass with bloom, neutral tone mapping and the colour grade.
5. Grain, only when the user asks for it.

Use `multisampling={4}` on the composer (its default is 8), a canvas with `antialias: false`, `stencil: false` and
`preserveDrawingBuffer: true`, and turn on the composer depth texture. Set `needsDepthTexture = true` on the ink and blur passes.
Check that tone mapping runs only once: no renderer tone mapping on top of the neutral effect.

The ink must be a `Pass`, not an `Effect`. The `EffectComposer` class merges neighbouring effects into one
shader, and a blur in that shader reads the frame before the ink, so the lines vanish. As its own
pass before the blur, the ink blurs together with the surface it belongs to. Bloom runs after the
blur so glows soften with their source. The grade works on display colours, so it runs after tone
mapping.

## World ink

Render the world a second time into its own target: no MSAA (multisample anti-aliasing, which
smooths edges), half-float, nearest filtering, a depth
texture, a view-space normal material as `scene.overrideMaterial`, the `NOINK` layer turned off, no
background and no shadow map update.

- Geometry without normals builds them from screen derivatives of the view position.
- Double-sided planes flip the normal on back faces.
- A plain override material drops `map` and `alphaTest`, so give alpha-tested objects their own normal material that copies both. A sign outline then follows the painted sign.

Each pixel samples 1 to `RMAX` pixels along x, y and both diagonals. Diagonal steps count as 1.414.

| Test | Rule |
| --- | --- |
| Depth jump | The test is `s = (1/z1 + 1/z2 - 2/zc) * zc`. It is zero on any flat surface, so floors seen at a low angle get no false line. Ink only the near side with `smoothstep(depthLo, depthHi, -s)`. Silhouettes against the sky come from the same test. |
| Crease | Compare the normal with a neighbour at the same depth (`abs(zq - zc) < zc * depthLo`): `1 - smoothstep(cosHi, cosLo, dot(n0, nq))`. Scale inner folds, such as wall-to-ground joins, by `concaveGain`. |
| Coverage | The coverage is `clamp(w + 0.5 - d, 0, 1)` with `d = (r - 0.5) * stepLength`. Width changes smoothly, so lines never pop while the camera moves. |
| Width over distance | Set `t = clamp(log(z / distNear) / log(distFar / distNear))`, `w = mix(widthNear, widthFar, t)`. Lines stay almost the same size on screen and thin only a little. |
| Opacity | `max(depthEdge, crease) * strength * mix(1, farOpacity, t) * (1 - smoothstep(fadeNear, fadeFar, z))` |

| Setting | Value |
| --- | --- |
| Colour | `#030303` |
| Width | 5.1 px at 6 m, 3.3 px at 90 m |
| Crease width scale | 0.8 |
| `depthLo` / `depthHi` | 0.01 / 0.03 |
| Crease angle | Starts at 35 degrees, full at 50 degrees, so roof eaves get a line |
| `concaveGain` | 0.7 outdoors, 0 indoors |
| Far opacity | 0.95 |
| Fade | 150 m to 450 m |
| `RMAX` | 9, a fixed loop count that is not scaled. Clamp scaled widths to `RMAX - 2` |
| Fog tint | Past 60 m, move the ink toward the fog colour by 0.3 x the fog amount |

Use these widths for a bold look. Halve them for a lighter look of about 3 px lines.

Composite with a 3x3 tent filter (1-2-1 / 16) and blend in display gamma:
`pow(mix(pow(c, 1/2.2), pow(ink, 1/2.2), a), 2.2)`. This matches how Canvas2D draws the characters.
A blend in linear light reads about 30 % thinner and grey. Write to a temp target and copy back so
the composer's depth texture survives.

Hide world ink where a character card stands in front: take the smallest of 5 main-depth samples and
skip ink when `zMain < zWorld * 0.985 - 0.03`.

### The NOINK layer

Put these on the `NOINK` layer: character cards, effect cards, sky, clouds, smoke, lines, points,
sprites, and water whose vertices move in a shader. The `layers.set` call does not reach children, so walk the
whole group. Each frame, also move any object onto `NOINK` that writes no depth, has a
`customDepthMaterial`, is an alpha-tested `MeshBasicMaterial`, or is a sprite, point or line.
Characters keep only their own drawn plum outline, never a rectangle and never a double line.

### Lines that belong in textures

Plank seams, mortar, roof rows and window frames are painted into the textures, at the surface colour
x 0.35 to 0.45, alpha 0.8 to 0.9, about 1.2 to 2 px on screen at the usual distance. Never paint a
seam along a real geometry edge, or the line doubles.

## Lens blur

Use a thin-lens blur. The CoC, or circle of confusion, is the size of the blur disc: `CoC = cInf * abs(1 - focus / depth)`. Multiply by 1.2 in front of the focus
plane and clamp to 24 px. The value `cInf` is the blur radius of things at infinity. Below 0.25 the effect is
off. The sky sits at the far plane and gets the full `cInf`. Blur reaches its full size by about 3x
the focus distance, so a wall 1 m behind a character barely blurs.

Use two fixed gather passes:

Each tap is one sample read from the frame.

- Pre pass: 16 taps over 0.287 x CoC, rotated by 0.61, to fill the gaps between main taps.
- Main pass: 64 taps on a golden-angle disc over 0.958 x CoC, plus 32 near-field taps out to the 24 px limit. A near tap counts only when it is nearer than 0.97 x this pixel's depth.
- A sample counts only when its own disc reaches the pixel: `w = clamp(rs - rr + 0.5)`. A sample behind the pixel never spreads wider than the pixel's own blur. This prevents halos and dark rims.
- Use no per-pixel random rotation. It causes grain and flicker.

The built-in depth-of-field effect caps blur, leaves dark rims and under-blurs foregrounds, so build
this gather blur instead.

Measure focus along the view axis, not as a straight-line distance:
`focus = max(0.3, dot(focusPoint - camPos, forward))`. Focus on the eyes at 1.6 m by default, or on
the boots, a prop or the look point.

| Shot | `cInf` |
| --- | --- |
| Close-ups and inserts of faces, bolts or boots | 14 |
| Medium shots of faces | 10 to 12 |
| Low close shot over water | 16 |
| Hook wide with the front row in focus | 15 |
| Mild wide with a foreground prop | 7 to 8 |
| Golden-hour wide | 5 |
| Establishing, aerial, side views, busy crowds, crane-out ending | 0 |

Use blur on about a third of screen time. Never pull focus inside a shot. Change it on a cut, or
ramp it with a camera glide using the same frames. When a shot reads too soft, halve `cInf` before
you turn it off.

Frame about one shot in three with a near prop at 0.3 to 0.5 x the focus distance, covering 10 to
25 % of one edge and never a face. Show it only inside its own shot's frames so crossfades never see
it, and keep it out of the line-of-sight cleanup.

## Bloom, tone mapping and grain

- Bloom: additive blend, intensity 0.5, threshold 1.0, smoothing 0.2, mipmap blur with 6 levels and radius 0.6. Fix the mip chain to a 1920 px height so the glow is the same size at every output size.
- Give glowing things real HDR colours, values brighter than white: about 3x for sun, lamps and fire, and 8x for sparks. Add a flat additive halo sprite to large sources.
- White faces never glow. A low threshold makes every face bloom.
- Tone mapping: neutral. It compresses values above about 0.76, so check one still per light preset.
- Grain stays off. The measured style has none, and grain made a 2K file about 4x larger. If the user wants it: 2.5 % strength, 1.5 px cells, applied in gamma space, weaker in deep blacks and near white, seeded by the frame number.

## Headless render settling

The `ThreeCanvas` component can draw before the composer is ready, which gives empty stills. Add a settle child
that calls `delayRender`, then on the next animation frame calls `advance()` and `continueRender`.
Release asset loading only after the scene tree that uses the asset has mounted.

## Common failures

| Symptom | Cause and fix |
| --- | --- |
| No lines after adding blur | Ink was an effect merged with the blur. Make it its own pass before the blur |
| No lines on box corners | A depth-only test cannot see creases. Add the normal-angle test |
| Half the line falls on the background | Ink only the near side of the depth jump |
| Thin grey lines | Blend in gamma space with near-black ink at full strength |
| Distant towers vanish | Fade over 150 to 450 m and tint with fog instead |
| Boxes or holes around characters | Use `NOINK`, the per-frame layer check and the depth test against the main render |
| Blurry subject off centre | Measure focus along the view axis |
| Stills and final differ | A pixel value does not scale with the drawing buffer height |
