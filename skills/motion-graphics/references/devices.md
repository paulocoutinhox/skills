# Devices

Read this when you plan and build scenes. Every time is in seconds on the one paused timeline.
The time `t(i)` is the onset of shown word `i` and `e(i)` its end, both from forced alignment. Sizes are for a
1080-wide frame.

## Words

Each shown word is a span with its word index, an entrance mode and an optional offset. It starts at
`t(i) + offset - 0.04`, so the picture leads the voice by about one frame.

| Mode | Entrance |
| --- | --- |
| Blur (default) | Blur 10 to 0 px, opacity 0 to 1, 0.16 s, `power2.out` |
| Rise | Blur 6 px, y +40 to 0, 0.22 s, `expo.out` |
| Slide right or left | Blur 14 px, x ±260 to 0, 0.32 s, `expo.out` |
| Pop | Blur 4 px, scale 1.35 to 1, 0.2 s, `back.out(2)` |
| Grey | Colour from `#B9B7B1` to dark, 0.12 s |
| Type | Typewriter at about 22 characters per second, one step per character |
| Letters | Per letter y 40 to 0, blur 4, 0.24 s, `back.out(2.2)`, 0.035 s apart |
| Scramble | Letters in a fixed shuffled order over 0.45 s, each a 6 px blur-in of 0.12 s |
| Cut | A one-frame switch |

Exit: blur 0 to 8 px, opacity to 0, 0.14 s, `power2.in`. Exits are shorter than entrances.

GSAP's SplitText and DrawSVG plugins are free under the standard licence. SplitText suits the letters
and scramble modes. DrawSVG, or `pathLength=1` with a dash offset, suits pen marks. A ribbon word
sits in `<textPath href="#ribbon" startOffset="50%" text-anchor="middle">` and drifts by tweening
`attr: { startOffset: "60%" }`.

A CSS blur on a large layer slows the render. Blur the smallest wrapper and set `filter: none` once
the tween ends.

## Schedule

- Scene `k` starts 0.14 s before the first word of its line and ends 0.04 s after scene `k + 1` starts. The last scene ends about 1 s after the voice. The root's `data-duration` equals that end.
- Words leave together 0.14 s before the next scene starts, unless a device keeps them.
- A device tied to word `i` starts at `t(i) - 0.04`. A highlighter starts at the first word of its phrase and ends by the last word's end.
- All scenes start hidden in CSS. Show and hide each with two `set` calls at its start and end.

## Worlds

A film uses 3 to 6 worlds and changes world with a transition device. Never two plain monochrome
worlds in a row.

| World | Look | Best for |
| --- | --- | --- |
| Paper | Off-white `#E9E7E1`, faint 90 px grid, soft blurred grey spheres drifting | Cut-outs on cards, dark ink type |
| Paper with leaves | Paper plus blurred palm-leaf shadows drifting about 60 px | A calm or nostalgic beat |
| Satin | White cloth light | A script feeling word |
| Grey | Grey `#BEBEBC` with floor `#55564F` and a faint document texture | Grey-on-grey type, gradient cards, tape |
| Ink | `#0F0E13` | Thin light type, thin white strokes, echo rings |
| Black | Pure black | Label cards, small window clips, staircase captions |
| Real page | A captured page tilted 7 to 9 degrees, paper look, vignette, shallow focus | Highlighter proof |
| Photo | Full-bleed black-and-white photo with a dark gradient | Huge condensed stacked type |
| Colour | Terracotta `#C8684A`, cream `#EFEBE0`, sand `#CFA57E`, charcoal `#1A1A1C`, a real sky photo, each as a soft radial gradient. On a world that matches the accent, draw accent marks in ink or cream | Objects that act, headlines |

## Arrivals

| Device | Recipe |
| --- | --- |
| Cut-out rises out of its card | A mask whose bottom is the card's bottom edge. It moves from y +520 to 0, 0.55 s, `expo.out`. The head breaks the card's top edge |
| Cut-out drops from the top | From y -900 to 0, 0.5 s, `back.out(1.15)` |
| Cut-out slides in behind another | From x +700 to 0, 0.5 s, `expo.out` |
| Hero word with colour split | From x +300 to 0 with red and cyan text shadows at ±26 px going to 0, 0.4 s, `expo.out` |
| Slam | Scale 1.7 to 1, blur 10 to 0, 0.28 s, `back.out(2.2)` |
| Odometer | One column per digit, moved with `translateY` of minus the digit times a fixed line height in px, so a late font cannot shift it. Changed digits roll through the digits between, 0.7 to 1.1 s, `power3.inOut`. Columns further right take longer. A 5 px blur peaks in the middle |
| Bar to card | Clip inset from 48 % top and bottom to 0, 0.45 s, `expo.inOut` |
| Sliver to card | Clip inset from 47 % left and right to 0, 0.4 s, `expo.inOut` |
| Logo focus-in | Blur 22 to 0 px, 0.35 s |
| Pen arrow, circle or underline | SVG path with `pathLength=1`, dash offset 1 to 0, 0.45 s, `power2.inOut`, round caps, 5 to 6 px wide. Underlines 0.3 s |
| Handwritten label | Clip inset that opens left to right. Never fake a real signature, write the name as a label |
| Highlighter | A bar on the word's box padded 6 px left and right and 2 px top and bottom, accent colour at 0.62 alpha with multiply blend, scale x 0 to 1 with `transformOrigin: "left center"`, 0.35 s, `power2.inOut`. A phrase across two lines gets one bar per line, 0.12 s apart |
| Redaction bar | A black bar grows under a caption, then retracts to reveal an italic word, about 0.4 s |
| Echo rings | Scale 1 to 1.32, opacity 0.8 to 0, 0.7 s, `power2.out` |
| Sheen | A light band from -160 % to 160 % across a disc or logo, 0.9 s |
| Photo stack | Photos wipe up from their masks, faster each time: 0.5, 0.45, 0.35, 0.3 s apart |

## Objects that act

Every scene needs one physical action by an object or the type.

| Device | Recipe |
| --- | --- |
| Fly in and park | From y +900, rotation 220 degrees, scale 0.5, blur 14, over 0.55 s `expo.out`, then keep turning at 25 to 45 degrees per second until the scene ends with one `fromTo` and `ease: "none"` over the remaining scene time |
| Letters assemble | Letters start on a 420 px circle at golden-angle positions, rotated ±45 degrees, scale 0.3, blur 8, and land in 0.45 s `expo.out`, 0.025 s apart |
| Building rises | A mask and y +1200 to 0, 0.75 s, `expo.out` |
| Ribbon | A thick round-capped stroke, 150 to 168 px, on a path that starts and ends outside the frame. A visible segment slides in in about 0.4 s, parks, drifts a little, then leaves in about 0.33 s. Its word rides the middle on a text path |
| Word search | A tilted letter grid. A highlight bar sweeps one row and the hidden word pops |
| Phone snap | A phone with a real page slides in on a tilted colour card, then the camera snaps into its screen with a scale of about 1.75 |
| Selection box | A design-tool box with corner handles opens from a sliver around a word |
| Chart line | An SVG line draws through the real numbers, dots pop in order, an arrow leaves the top |
| Walk away | A 14 to 16 px vertical bob at about 3.3 steps per second, as a `yoyo` tween with a whole-number `repeat` worked out from the scene length, while the wrapper shrinks to 0.72 and moves up |
| Objects over a stat | Banknotes spin in under "BILLION", a ring draws around a percentage |
| Text inside an object | Words build behind a basket mesh or inside a laptop dialog that types the line |

## Camera

The camera always drifts. Animate a camera wrapper, never a timed clip.

- Drift: scale 1.0 to 1.05 to 1.10 over the scene, with x ±40 to 90 px, y -30 to -60 px and sometimes -0.6 to 0.8 degrees of rotation.
- Pan held photos and pages at 40 to 120 px per second. Pans under 12 px per second read as static and count as dead in the motion check.
- Snap zoom: scale 1 to 1.14, 1.22 or 1.75 onto a point, 0.32 s `expo.inOut`, with a blur of 6 to 10 px peaking halfway.
- Punch and settle: 1 to 1.14 in 0.16 s, then back to 1 in 0.2 s.

## Transitions

Use 4 to 6 kinds per film. Transitions take 0.15 to 0.45 s. Never crossfade worlds.

| Device | Recipe |
| --- | --- |
| Flash and streak | A horizontal streak grows in 0.07 s and fades over 0.1 s. A white frame appears one frame later and fades over 0.16 s |
| Zoom blur | Out: scale x1.45, blur 0 to 16, opacity to 0, 0.2 s `power3.in`. In: scale 1.25 to 1, blur 16 to 0, 0.28 s `expo.out` |
| Whip | Out: x 0 to -900, blur 22, 0.16 s `power3.in`. In: x 900 to 0, 0.24 s `expo.out` |
| Blur dissolve | 18 px. In 0.3 s, out 0.25 s |
| Iris | A shape on screen becomes the window: clip circle 0 to 150 %, 0.5 s `power3.in` |
| Light leak | Red, amber and pale-yellow radial gradients in screen blend sweep across in 0.45 s |
| Colour slabs | Two full-frame slabs skewed -14 degrees sweep across in 0.22 s, the second 0.08 s later |
| Ink blots | About 9 large circles grow and clear in 0.5 s under an SVG filter that blurs them and then sharpens the alpha with a colour matrix, so the circles melt together like ink |
| Letterbox | Bars grow to 230 px in 0.35 s |
| Bloom to white | 0.25 s up, 0.3 s down |
| Barcode glitch | Full-frame stripes for 2 to 3 frames |
| Slice glitch on a word | Copies of slices jump sideways for 2 frames |

## Editorial details

These small details make a frame read as an editorial design rather than a slide. Use a small mono
text block in the top left, an italic serif index number such as "001" in the top right, `+`
crosshairs, a bottom ticket with a rule, mono text, a barcode and a mark, spec labels with a barcode
or QR code, tracked micro caps between cards and source tags on real pages. Draw barcodes, QR codes,
word-search letters and scatter positions from a fixed seed so every render matches.

## Proven patterns

- **Hook in 0.6 s:** A short light flash, a word glitching in, a hero word sliding in with a colour split, then a snap zoom out to a poster frame with tiny text, crosshairs and a bottom ticket, a punch back in, and a thin caption building word by word.
- **Same person, three ages:** Cut-outs 0.3 s apart, from alternating sides, behind each other, heads above the card.
- **Team drop:** Cut-outs drop 0.2 s apart, each followed by a pop 0.22 s later and a name tag 0.3 s later.
- **Page strobe:** 5 to 7 real pages for about 4 frames each, each tilted so the highlighted word stays on the same spot of the screen.
- **Typewriter at a turn:** "But he said" types with a cursor while a giant faint ghost word drifts behind it.
- **Staircase thesis on black:** A small real clip at the top, script words underlined, then bloom to white and the call to action.
