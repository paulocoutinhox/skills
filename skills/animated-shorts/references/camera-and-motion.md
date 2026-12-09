# Camera and motion

Read this when you write the shot plan or fix a short that feels slow, jumpy or frozen. Pixel speeds
are given at 720p, the size the motion was measured at. Multiply by 1.5 for 1080x1920.

## The timeline file

Keep the whole timeline in one file, such as `story.ts`, so camera, light, depth of field and
events read the same frame numbers. It holds these tables:

| Table | What each entry holds |
| --- | --- |
| `SHOTS` | The fields `id`, first frame `a`, end frame `b` (not included), light preset, crowd mode, and `tau(t)`, a function that gives the story time at shot time `t` |
| `XFADE` | Shot id and crossfade length in frames, only where place or time of day changes |
| `FLASH_AT` | Frame of the short white flash after the hook |
| `CAMS` | Per shot, a list of camera keys |
| `KICKS` | Story event time in seconds and shake strength |
| `DOF` | Lens blur strength and focus target per beat |
| `FOREGROUND` | Near props that frame a shot, limited to that shot's frames |

Story time `tau` keeps the physics apart from the edit. The story clock drives the march, the bounce
and the fall. A shot maps its own time to story time. A flash-forward hook can then show the
collapse first with `tau = 29.5 + t`, and later shots replay the same physics in order. Two shots
that share one key list join with no visible seam.

A shot entry and a camera key look like this:

```ts
const SHOTS: ShotDef[] = [{ id: 1, a: 0, b: 130, light: "day", crowd: "march", tau: (t) => 29.5 + t }, { id: 2, a: 130, b: 283, light: "day", crowd: "march", tau: (t) => t }];
const glide = (x: number) => { const u = Math.max(0, Math.min(1, x)); return u * u * u * (u * (u * 6 - 15) + 10); };
```

## Camera keys

Each key is `{f, dur?, cut?, s}`, where `s(f)` returns `{pos, look, fov, roll}`. Framings are live
functions, so the camera can follow a moving column or a falling deck.

- Walk the keys in order. A `cut` key replaces the camera on its frame.
- A glide key blends from the live result of the keys before it: `mix(current, key, glide((f - k.f) / (dur ?? 24)))` for position, look point, field of view and roll.
- The function `glide` is the smootherstep curve, an S-curve that starts and ends with zero speed and zero acceleration, `x³(6x² - 15x + 10)`. Its top speed is 1.875 x distance / duration, in the middle of the move.
- Use a field of view of 34 to 46 degrees, with 40 as the default. Near plane 0.2 m, far plane 1500 m.

## Cut or glide

| Change | Choice |
| --- | --- |
| Reframe wider than about half the frame width (360 px at 720p) or a zoom over 40 % | Hard cut on the key frame |
| Smaller reframe | Glide of 18 to 40 frames, with duration at least 0.075 x the move size in 720p pixels |
| Change of place or time of day | Crossfade of 6 to 8 frames, centred on the boundary |
| After the hook | White flash of 4 frames with opacity 1, 0.75, 0.45, 0.2 |
| Fast travel between subjects | One whip pan, a pan so fast the picture smears, per short at most, always with directional motion blur |

Measured smooth moves ease in for about 10 frames and out for about 10 frames, about 23 frames in
total, with a top speed of 14 to 16 px per frame. A fast ease-out that snaps into place in 3 frames
reads as cheap. During a crossfade, draw two canvases and fade the new one with
`(f - (a - x/2) + 1) / (x + 1)`.

## Never a frozen hold

Every hold creeps toward the subject with `k = exp(-rate * frames)`:

- Dolly, a real camera move: move the camera toward the look point by `k`.
- Zoom, when the lens sits next to walls or rails: `fov = 2 * atan(tan(fov / 2) * k)`.
- Quiet rate: 0.0015 to 0.003 per frame, 0.001 for a calm explanation.
- Punch word: 0.006 for 30 to 35 frames with 8-frame soft edges, or 0.004 for 24 frames when it must melt into a creep.
- Stop the push on an impact, with a cut or a key that ends on the hit.

Measured quiet frames creep at a median 0.14 % per frame, upper quarter 0.34 %. About 10 % of frames may be
truly still, never in runs of 12 frames or more.

## Rolls, height and crane moves

- Roll only on emphasis: a key with the same framing and a new roll, glided over 18 frames or more. ±0.035 to 0.04 rad (±2 to 2.3 degrees), about 4 to 4.6 degrees from side to side. Hold a tilt of at most 0.07 rad, about 4 degrees.
- Default lens height is 0.7 to 1.0 x character height (1.4 to 2.0 m). Keep very low shots under half that height to about 15 % of shots.
- Crane out on a curved path, such as a quadratic Bézier, with smootherstep over about 90 frames and field of view opening from 40 to 44. Route the path over obstacles so the lens never passes through a wall.
- When a dolly would pass through hangers, rails or walls, use a zoom push or a curved path.

## Impact kicks

For an event at time `t0` with strength `gain`:

- The frame count is `n = floor((t - t0) * 30 + 1e-6)`, so the kick starts on the first frame at or after the event.
- For `n < 7`: `a = gain * (±1, flipping every frame) * (1 - n / 7) ^ 1.5`.
- Move the look point sideways by `m = (3 / 640) * tan(fov / 2) * L * a` metres, where `L` is the look distance, plus `0.6 * m` upward. One unit is about 3 px at 720p.
- Add `a * 0.004` rad of roll.
- Use strengths from 0.5 for a thud to 1.6 for the big break.

A slow sine shake over 15 frames reads as a wobbly camera, not as a hit.

## Words drive the timing

- Cut on the start of the word.
- Centre a glide on its word, or on its whoosh in the mix, by starting the key `dur / 2` early. This is a style choice, not a measured rule.
- Put punch pushes on punch words and depth-of-field changes on the same cuts.
- Change expressions and actions 0 to 3 frames before the word starts, with 2 frames as the default lead. Swap faces instantly and hide the swap with a blink.
- A wind-up holds 6 to 7 frames, strikes on one frame 2 frames before the word, then bursts for 4 to 5 frames.
- Store cues by word index from `words.json`, not raw frames, so a new voice or a second language re-times shots, kicks and sound in one place.
- Background extras stay still except inside cue windows taken from `words.json`, so the eye goes to the action.
- Choose a character's front or side view from the frame where a camera key ends, so cards never flip during a glide.

## Example and failure

Shot 8 holds the snap. The key glides 24 frames toward the bolt, centred on "snaps". The bolt
breaks 2 frames before the word, a kick of strength 1.6 starts on that frame, the push stops on the
hit, and a cut lands on "drops" to the falling deck. If the break instead starts on the word and the
camera keeps pushing through the impact, the hit feels soft and late.
