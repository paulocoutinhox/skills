# Look and type

Read this when you set the palette, type, layout and photo treatment.

## Colour

- **Black-and-white photos, colour worlds.** Grade every photo to black-and-white before the build. Pages use the paper look, which keeps a trace of colour. Worlds change colour from scene to scene.
- **One accent per film,** used only where it carries meaning: the highlighter, the key number, a pen circle, the call-to-action word. Use the subject's brand colour when it reads well, otherwise the user's accent, with a warm orange such as `#E0703C` as the default.
- **Tokens:** Paper `#E9E7E1`, satin `#F3F2EF`, grey `#BEBEBC`, floor `#55564F`, ink `#0F0E13`, cream labels `#F2EEE4`, dark type `#1C1B1E`, grey type `#6F6E6A`, light type `#EDEBE6`.
- **Texture:** A 90 px grid of 1.5 px lines at 4.5 % black on paper, or 72 px at 13 % white on colour worlds. A radial vignette up to 0.42 black, or 0.18 for a soft one. A tiled grain at about 6 % opacity in overlay blend.

## Type tiers

Use free fonts with an open licence, loaded from local files before the first frame. Mix two tiers in
one line, such as thin with bold or thin with italic. Never more than one hero word per beat.

| Tier | Example font | Use | 9:16 size |
| --- | --- | --- | --- |
| Connector | Inter 300 | The small words of the line | 46 to 58 px |
| Key word | Inter 800, or 900 in caps with tight tracking | Names, places, the noun the line is about | 96 to 210 px |
| Feeling word | Playfair Display italic, Pinyon Script or a blackletter | The emotional word, such as "born" or "different" | 100 to 180 px |
| Thesis or stat | Anton caps, line height 0.88 | Huge stacked words over a photo, the number | 118 to 380 px |
| Heavy headline | Archivo Black or Anton with extrusion | Headlines on colour worlds | About 150 px |
| Micro | Tracked caps or a mono font | Labels, sources, tickets | 18 to 34 px |

**Extrusion** makes letters look like solid blocks. Stack text shadows at `(k, k)` px for `k = 1` to
a depth of 10 or 12 in a darker shade of the face colour, then add one soft drop shadow at
`(depth + 6, depth + 14)` px, blur 22, black at 35 %.

## Layout

- **9:16 at 1080x1920:** Keep words between y 200 and y 1480. Use the bottom 400 px only for the ticket, labels and source tags.
- **16:9 at 1920x1080:** Put cards on the left or right third and type on the other. Hero words 140 to 260 px. Keep captions above the lower third.
- **Depth sandwich:** Ground, then card or disc, then the big words, then the cut-out, then captions, then finish layers. Put the words before the cut-out's mask in the page and give the mask a higher stacking order.
- **Rhythm:** Worlds hold 2 to 4 seconds, words land every 0.2 to 0.4 seconds, and only about a fifth of frames carry big motion. The payoff speeds up.

## Photo looks

Convert to brightness with weights 0.299, 0.587 and 0.114, apply levels and a curve, and add a light
seeded grain of about 5 / 255.

| Look | Recipe | Use |
| --- | --- | --- |
| Mono | Levels 0.06 to 0.92, gamma 1.05, a gentle S-curve, blacks lifted to about 0.07 | Crisp portraits |
| Soft mono | Low contrast, from about 0.16 to 0.86 | Grey worlds |
| Warm | Levels 0.05 to 0.95 with a paper tint of (1, 0.975, 0.93) | Old documents and archive photos |
| Paper | 12 % of the original colour, levels 0.10 to 0.97, gamma 1.15, tint (1, 0.985, 0.95) | Captured web pages |
| Ink | Levels 0.10 to 0.90, gamma 1.25, dark output | Dark and navy scenes |

Vignettes stay in the page as a layer, not in the photo.
