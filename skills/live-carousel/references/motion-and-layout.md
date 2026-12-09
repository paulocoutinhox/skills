# Motion and layout

Read this when you build the page frame, write slide content and time each element.

## Page frame

Each slide is its own page of 1080x1350 at 30 fps. The shared frame adds, in this order:

1. **Live background:** a deep radial gradient, a faint 90 px grid drifting diagonally, two big blurred glows drifting and returning, a soft light sheen and a vignette. Every drift closes its cycle exactly at the slide length, so the loop is invisible.
2. **Top bar** at y 52 with 64 px margins: a glowing dot and the carousel title on the left in tracked mono caps, and "N/total" in a pill on the right.
3. **Content layer** with this slide's elements.
4. **Time ruler** at y 1210 to 1280: ticks every half second, a major tick and an "MM:SS" label every 2 seconds, a fixed cursor in the middle, and a strip that slides under it at 140 px per second through this slide's part of the whole carousel's time. Slide 1 runs from 00:00 to 00:04, slide 2 from 00:04 to 00:08.
5. **Ball** in pure-motion mode.
6. **Audio** for this slide as a clip: `<audio id="track" class="clip" src="assets/audio/slide-1.wav" data-start="0" data-duration="4" data-track-index="10" data-volume="1"></audio>`. The `id` is required, or the render leaves the sound out.

The root element carries `data-composition-id`, `data-start="0"`, `data-width="1080"`,
`data-height="1350"` and `data-duration` equal to the slide length, such as `4`. Write asset paths as
`assets/...` and load fonts with `@font-face` from `assets/fonts/`.

The ruler is the one planned exception to the loop rule. Its ticks repeat every 2 s, so only its
labels change when a slide loops.

Register one paused GSAP timeline per page as `window.__timelines["<composition-id>"] = tl`, with
every tween at an absolute time. Never use `repeat: -1`, timers or random values. Give background
drifts a finite repeat count that ends exactly at the slide length. A helper `b(n)` returns the
time of beat `n` in seconds, `n * 60 / bpm`, so at 120 bpm `b(6)` is 3 s and `b(7.5)` is 3.75 s.

## Default theme

| Token | Value |
| --- | --- |
| Navy background | A gradient from `#050d24` to `#0a1a45` |
| Blue | `#1f4fff` |
| Cyan | `#5fd4ff` |
| Ice text | `#dff3ff` |
| Dim text | Ice at 55 % |
| Ball accent | Orange `#ff7a3d`, darker `#d9572a` |

Swap these for the user's brand colours, keeping one warm accent for the ball and the hot tag.

## Type tiers

| Class | Font | Use |
| --- | --- | --- |
| Kicker | Italic serif, about 62 px, such as Playfair Display | The lead-in phrase |
| Big | Condensed caps, 250 px, or 190 and 140 px, such as Anton, with a white-to-ice-to-cyan gradient and a blue glow | The one hero word |
| Sub | Italic serif, about 40 px, dim, with bold sans for key words | The support line |
| Mono | Tracked caps, about 24 px | Labels, sources, footnotes |
| Tag | A glass pill with a cyan border, or a hot tag in the accent colour | Short labels and the swipe cue |
| Card | Rounded box with a glowing cyan border | Screenshots, photos, stats |
| Terminal | Mono text on a dark box | Commands that type out |

Condensed fonts have a tall inner space. Give gradient text about 0.14 em top padding and a -0.08 em
top margin, or accents on capitals, such as the one on the Portuguese "É", are cut by the gradient clip. The top of the
letters then sits about 10 px below the box top.

## Helpers to build

| Helper | Behaviour |
| --- | --- |
| Split and words | Wrap each word in a mask, then make each rise: `yPercent` 150 to 0, rotation 4 to 0 degrees, blur 8 to 0 px, 0.55 s `expo.out`. The first word starts on a beat or half beat, the rest a fixed step of 0.15 to 0.5 beats apart |
| Enter | From an explicit start state such as y 40, opacity 0 and blur 10 px, to the resting state with every transform reset, 0.5 s `expo.out` |
| Pop | Scale 0 to 1, 0.45 s `back.out(2.4)` |
| Punch | Scale to about 1.08 and back in a quarter beat each way |
| Count | A number from start to end within 2 beats with `power3.out`, formatted as text. It must finish at least 2 beats (1 s) before the exit at beat 7.5 |
| Type | Terminal text at a set number of characters per beat |
| Ball path | A list of `[beat, x, y, options]` points. Move x and y separately with `power2.inOut`, use `power2.in` on y for a fall, and squash on contact |
| Exit | Everything in the content layer blurs 12 px, rises 30 px and fades over 0.2 s from beat 7.5 (3.75 s), finishing at 3.95 s, before the last frame at 3.967 s. Never include the ball |

When an enter helper takes `yPercent` in its start state, its end state must set `yPercent: 0`, or
the element rests below its place by its starting `yPercent` and covers the next line.

## The ball

The ball is the thread through the whole carousel. It enters from the left edge at about x -100 at
beat 0, bounces on the key elements of the slide on their beats, squashes on each landing, and leaves
past the right edge at about x 1200 by beat 7.875 (3.94 s). The y where it leaves one slide equals
the y where it enters the next, and it is fully off screen in the first and last frames. The next
slide picks it up from the left. Do not land it on a number or pass it across a word while the word
is being read. Keep its path and the background drifts in empty space beside the text. Hide it on
slides where it gets in the way, such as a dense photo slide, but keep it on the first and last.

## Photo mode

Ask for a sharp source photo at least 1080 px wide. Cut out the person with a background remover,
such as `npx hyperframes remove-background photo.jpg -o cutout.png`, and soften the cut-out edge
with a 1 to 2 px feather so it does not look pasted on. Stack the layers:

1. Background.
2. The giant word.
3. The person, overlapping the bottom of the word.
4. Floating cards and tags in front.

Place the person's head below y 300 so the top bar stays clear. The person may hide at most 40 %
of the giant word, so the word still reads. Give each layer its own slow drift of 8 to 20 px so the
slide has depth, and close every drift cycle exactly at the slide length. Keep drifting layers from
moving behind text while it is being read. Use a frame from a video as a still in a
card, because a `<video>` in a card can come out empty in stills. When a video frame has burned-in
captions, crop above them.

## Worked slide timelines

**Hook slide, 8 beats:**

| Beat | Event | Sound |
| --- | --- | --- |
| 0 | Kicker "your coding agent is" rises word by word, 0.2 beats apart | `hit` |
| 0.5 | "PAID." enters from 60 % below with blur | |
| 1.5 | An accent line strikes through it over 1 beat | `pop` |
| 3 | "PAID." and the strike fall away with rotation over 1 beat | `whoosh` |
| 3.5 | | `thump` |
| 4 | "FREE." enters with `back.out(1.6)`, the sub line rises | `hit` |
| 5 | Footnote "tested on my PC" | |
| 6 | Swipe cue pops | `pop` |
| 7.5 | Exit over 0.2 s, ball gone by 7.875 | `swoosh` |

**Number slide, 8 beats:** a label at beat 0, the big time counting from 0:00 to 1:54 over beats 0.5
to 2.5 with a punch at 2.5, three comparison bars growing from beat 3 at half-beat steps with their
times popping as each bar lands, a footnote with the real hardware at 5.5, the swipe cue at 6 and
the exit at 7.5. Sounds: hit, ticks on the counter, a ding when it lands, pops on each bar.

## Stills to check

Take 4 stills per slide at 12, 35, 60 and 85 % of its length, which is 0.48, 1.4, 2.4 and 3.4 s
for a 4-second slide, and check for these problems:

- Text overlapping other text or the ruler.
- A word clipped at the edge or by its mask.
- The ball covering a number or word.
- A counter still moving in the last still.
- Content outside y 150 to 1180 or the 64 px margins.
- Text on screen for less than about 1.5 s per 10 words.
- Sub and mono text under 4.5:1 contrast against the brightest glow behind it.
- Anything that flashes more than 3 times per second.

Also compare the first and last frames, at 0 and 3.967 s. Only the ruler labels and one frame of
ruler and drift motion may differ.
