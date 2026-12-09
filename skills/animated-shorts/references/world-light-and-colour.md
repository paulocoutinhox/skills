# World, light and colour

Read this when you build the place, the light presets, the sky, fog, water, textures and props, or
when a frame looks flat, pastel, muddy or lilac. Build the world in a few files with clear jobs, for
example `lights.ts` for presets, `shade.ts` for the shading patch, `paint.ts` for painted textures,
`build.ts` for buildings and props, `world.ts` for sky, fog, water and per-frame posing, and
`grade.ts` for the final grade.

## Targets for the frame

| Measure | Day | Golden hour |
| --- | --- | --- |
| Median brightness (Y', the brightness of the display colour) | About 0.57 | About 0.52 |
| Darkest non-ink 5 % | About 0.23, no black areas | Violet, never brown |
| Lit colour strength (C*) | Median 34, top 10 % about 55 | Warm with rose and violet accents |
| Shade compared with lit | About half the brightness, same hue | 15 to 27 % of the brightness, violet-blue |
| Vignette, corner to centre | 0.86 | 0.75 |
| Ink share of pixels | 2 to 2.6 % | Same |

Specular shine appears only on metal, as one broad soft highlight. There is no ambient occlusion
look. Contact comes from the ink line plus a cast or blob shadow.

## Two-tone shading

Plain light intensities cannot give day shade that keeps its hue or sunset shade that turns
violet-blue. Patch every Lambert (matte) and Phong (shiny) material with `onBeforeCompile` and read the real shadow
visibility inside three.js's own light loop. Albedo is the surface's own colour before light.

- `sunTerm = sunVis * smoothstep(0, term, dot(N, L))`
- `colour = albedo * mix(shadeCol, litCol * mix(1, dot(N, L), 0.35), sunTerm) * skyK + lift * (1 - sunTerm)`
- The factor `skyK` is 0.84 on walls and 1 on surfaces facing up. Turn the hemisphere and fill lights off.

Keep the cool tint only in `shadeCol` and `lift`, so lit areas stay warm. Scale the lift down to
0.15 on iron, steel and chain so dark metal does not turn milky. Raise albedo saturation inside the
shader by 1.08 for day and 1.10 for golden. In golden light, add a small warm bounce of
`[0.04, 0.02, 0]` to shaded faces that point at the camera.

| Preset | Day | Golden |
| --- | --- | --- |
| Sun angle from camera (azimuth / elevation) | 75 / 48, side-back | 6 / 7, low behind the subject |
| Lit colour | `[1.58, 1.50, 1.33]` | `[1.5, 0.68, 0.24]` |
| Shade colour | `[0.30, 0.29, 0.36]` | `[0.15, 0.15, 0.30]` |
| Lift | `[0.05, 0.06, 0.11]` | `[0.04, 0.06, 0.17]` |
| Terminator softness `term`, how soft the edge between light and shade is | 0.2 | 0.07 |
| Sun light for unpatched materials | Colour `#fff3e0` at 2.8 | Colour `#ffab5e` at 5.5 |

## A sun placed for each shot

Place the sun relative to the camera and freeze it for the shot. Average the camera's flat forward
direction over the shot's frames, turn it by the azimuth toward screen right, raise it by the
elevation and keep that direction. The sun then never swims during a camera move, and every shot gets
designed light. Override a shot when it fails: a front-lit town wide can use azimuth 120, and a park
shot that falls into tree shadow can move the sun.

Shadow map: soft PCF (percentage-closer filtering, which softens shadow edges) at 4096, fitted to the subject with radius `clamp(dist * 1.15 + 7, 12, 95)`.
Golden light needs a radius of at least 30, because a 2 m card throws a shadow of about 16 m at
elevation 7. Use bias -0.00025 and normal bias `0.015 * radius / 12` for day, and -0.0006 and
`0.03 * radius / 12` for golden. Shadow acne shows as violet speckles in two-tone shading, so check
low-sun shots first.

## Golden sun

Draw the sun as a sprite at `camera + sunDir * 900` with a radius of about 1.7 degrees and an HDR
colour brighter than white, `(6, 4.4, 2.4)`, so bloom catches it. Add an additive halo sprite of 24 degrees with fall-off
`0.55 * exp(-(u / 0.25)^2) + 0.35 * exp(-(u / 0.6)^2)` and colour `#ffcf9e` x 1.3.

## Sky, fog and clouds

Use a back-side sphere of radius 1100 that follows the camera, drawn first, with no fog and on the
`NOINK` layer. Colour it with five stops by elevation, blended with smoothstep:

| Elevation | 0° | About 3-4° | About 8-10° | About 16-20° | 40° |
| --- | --- | --- | --- | --- | --- |
| Day | `#b8d0ec` | `#9cbfea` | `#6a9fe0` | `#4f8cdb` | `#3373cc` |
| Golden | `#ffc47c` | `#f7ae78` | `#e8967c` | `#c4848e` | `#8a6f8a` |

A level lens with the default 40 degree view sees only 0 to 20 degrees of sky, so a two-colour blend never
shows the strong top colour. Blue mixed straight with orange also passes through grey, so golden sky
must turn through coral and rose.

Self-lit colours such as sky, fog and water go through tone mapping too. Write them as
`untone(target)`, an inverse of the neutral curve found by a few iterations, so the screen shows the
measured hex. The grade runs after tone mapping, so invert the grade too, or check the hex on a
graded still.

Fog is linear and equal to the horizon colour: day `#b8d0ec` from 25 to 300 m, golden `#efb489` from
50 to 380 m. Pull skyline objects toward the horizon colour so distance reads blue by day and peach
at sunset.

Clouds are 9 billboards, flat cards that turn to face the camera only around the vertical axis, 620 to 740 m away, 120 to 234 m
high and 130 to 220 m wide. Paint each with three tones, a lobed top and a flat soft bottom, with no
outline: day `#fbf8f1`, `#e1e5f3`, `#c3cbe9`, golden `#ffd2a8`, `#f2a08f`, `#a98fc4`. Swap
textures per light. A tint on a white cloud cannot make a cool belly.

## Water

Use a flat plane with its own shader. Pick the base colour by how far the view ray points down,
`f = 1 - smoothstep(0, 0.42 rad, dip)`, and blend near, middle and far colours. Day:
`#22a7b6`, `#167fb2`, `#1a5596`. Golden: `#1e3a6e`, `#355f96`, `#d4a48e`, so the far water takes
the sky colour.

Mark the surface with short arcs in randomly turned directions from two tiled textures, one at 8 m
and one at 40 m, crossfaded by distance from 25 to 90 m and drifting at 0.35 m/s. Put a dark trough
right under each bright crest. Keep crests sparse: up to about 1 % of the near area and 1.5 to 5 % of
the far area. Long strokes in one direction turn into vertical streaks when the camera looks along
the river. Give water its own shadow term so cast shadows read on it.

## Painted textures

Paint textures once on cached Canvas2D with seeded randomness and marks that wrap at the edges, so
they tile without seams. Use a few flat colour fields with a broad drift, no photo grain. Painted
lines are 0.7 to 0.9 x the ink width with about half its contrast, so surfaces never compete with
outlines.

Screen pixels per metre are `1920 / (2 * distance * tan(fov / 2))`, about `2637 / distance` at the
default 40 degree view. A texel is one pixel of a texture. Keep at most 6 screen pixels per texel
at the closest lens and at most 3 at working distance.

| Surface | Recipe |
| --- | --- |
| Wood deck | 2048 px for 2 m, boards of 0.25 m, ochre fills such as `#c99669`, `#c18e64`, `#d19f6e`, ±5 % per board, thin grain strokes, a light lip on one edge and a dark gradient on the other, seams with a dark core and a soft rim, anisotropic filtering 16 so it stays sharp at low angles |
| Beams | Darker ochre such as `#a8743f`, seams `#4a2510`, never below L* 27 in shade (L* is lightness from 0 to 100) |
| Stone | Warm beige such as `#d6c4a8`, `#cbb89c`, with saturation cut by 35 %, mortar about 5.5 % of a course, soft top bevel, a few cracks, ±10 % brightness and ±5° hue per block |
| Cobbles | Staggered warm granite setts with sand joints and soft light from the top left, never round outlined stones that read as polka dots |
| Roofs | 2 px joints and soft course shadows, no outline per tile, terracotta, slate or mauve |
| Facades | About 72 px/m, light trim, mid-tone blue-violet glass with two glints, curtains on some windows, plus real 3D plinth, cornice, sills and chimneys |
| Iron | Phong `#3d414c`, soft specular, never darker than about L* 18 |
| Grass | Base `#73b23d`, broad soft patches and a few flowers, no inked tufts |
| Trees | Smooth sphere lobes in several greens, so each lobe gets a lit cap and a cool belly and clean ink |

Use real dark colours at L* 16 to 22 instead of black: navy `#262c51`, aubergine `#2e2439`, plum
`#3d2530`, oxblood `#4d2725`. Give repeated tiles about ±10 % colour jitter.

## Buildings, props and clear sight lines

Recolour kit models, such as public-domain (CC0) low-poly packs, into the same two-tone Lambert look by material
name, because their default colours clash. Face houses toward the river and streets, vary heights
and colours, and keep exclusion zones for the places shots need.

Cameras end up inside houses. For each shot, every 2 frames from 8 frames before to 8 frames after,
cast 5 rays from the lens toward the subject: centre, left and right at 0.6 of the half width, 0.6 up
and 0.4 down. Hide any house whose padded box blocks a ray. Test props and plants against the centre
ray only, so they can still frame a shot. Hand-placed foreground props skip this test and exist only
inside their own shot.

## Colour grade

Grade last, in one effect after bloom and neutral tone mapping, in display colour:

1. A smooth RGB curve through seven points at 0, 0.1, 0.25, 0.5, 0.75, 0.9 and 1, with a curve that never bends back.
2. Saturation around brightness, with separate shadow, middle and highlight weights.
3. A small colour tint per zone that does not change brightness.
4. A vignette `1 - k * smoothstep(r0, 1, r)`, with `r = 1` at the corners.

| Preset | Curve points | Saturation shadow / mid / high | Vignette |
| --- | --- | --- | --- |
| Day | 0, .1, .28, .6, .835, .945, 1 | 1, 1.05, 1 | 0.12 from 0.45 |
| Golden | 0, .09, .245, .54, .8, .93, 1 | 1, 1.12, 1.15 | 0.20 from 0.40 |

Grade each crossfade layer with its own shot's preset. Fit the grade on the final light and colours,
never before. A strong grade fitted to an early dark render washes out the final one. The grade also
raises colour strength, so recheck albedos afterward: an orange deck can turn lemon.

A grade cannot separate shade from light at the same brightness, fix brown shadows, rescue dark
albedos or add missing hues. Fix those in materials and light.

## Readability traps

| Trap | Fix |
| --- | --- |
| Grey or greige surfaces turn lilac in shade | Use warm brick, cream, ochre and terracotta colours with saturation cut by 35 % |
| Warm shadows go muddy | Neutral tone mapping crushes a tiny blue channel, so use two-tone colours with lift |
| A painted sign goes grey-blue under side sun | Give the sign face an unlit material |
| A flat red banner looks pasted on | Fold the cloth with smooth normals in a muted crimson such as `#b8553a` |
| A thin ledge flickers as a lit dashed line in low sun | Make it nearly flush |
| A flag looks like a real country's flag | Use a flag that is correct for the time and place, or a neutral design |
| Distant low-poly facets get ink lines | Use smooth normals so ink draws only silhouettes |
| A near prop becomes a huge cut-off blob | Keep props more than about 2 m from the lens, and recheck after any camera move |
