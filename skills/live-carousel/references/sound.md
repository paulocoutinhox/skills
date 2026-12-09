# Sound

Read this when you score the carousel. Make the song and effects in code, for example a small Python
program with numpy and scipy run with uv in the user's project. No music model and no stock track
are needed. Use a licensed track only when the user supplies one, and cut it to whole bars.

## Grid

- 120 bpm (beats per minute) by default: one beat is 0.5 s, one bar is 2 s, one slide of 2 bars is 4 s.
- Every slide is a whole number of bars. A slide of 4.3 s makes the loop jump.
- Slide `N` starts at the bar where slide `N-1` ended, so the chord progression continues across slides.

## Song

| Part | Recipe |
| --- | --- |
| Chords | One chord per bar, for example A minor, F, C, G for a tech style, with added sevenths for a calm style |
| Drums | Kick on every beat at energy 2 and 3, or beats 1 and 3 at energy 1. Clap on beats 2 and 4. Drum beats count from 1 inside each bar, so drum beats 1 and 3 are slide beats 0, 2, 4 and 6, and drum beats 2 and 4 are slide beats 1, 3, 5 and 7. Closed hat on every off-beat, extra sixteenth hats at energy 3, an open hat before the next bar at energy 2 and 3 |
| Bass | The chord root two octaves down, in eighth notes, jumping an octave on the fourth eighth of each half bar |
| Pad | A held background chord: the chord one octave up, from detuned saw waves through a soft low-pass filter (which cuts high sounds), with a slow fade-in |
| Arpeggio | The chord's notes played one after another: plucked triangle notes in sixteenths at energy 3, eighths at energy 2, none at energy 1 |

Set `energy` per slide from 1 to 3. The hook and number slides usually take 3, the call to action 2.

## Effects

Each slide lists its effects as `[beat, type]`. Synthesize them:

| Type | Recipe | Use |
| --- | --- | --- |
| `hit` | Kick plus a short burst of filtered noise | The main element lands |
| `thump` | A softer kick | A fall or a second weight |
| `pop` | A short sine sweep up from 500 to 1400 Hz, about 0.09 s | Tags, cards, counters landing |
| `whoosh` / `swoosh` | 0.45 s of noise through a sweeping low-pass | Moves and the exit |
| `click` | 25 ms of high-passed noise | UI clicks |
| `tick` | A 2400 Hz blip of 40 ms | Counters running |
| `shutter` | Two clicks 60 ms apart | A photo appears |
| `ding` | A bell from three sines with a 0.35 s decay | A result lands |
| `riser` | 2 s of high-passed noise rising | Into a reveal |
| `type` | Six clicks 75 ms apart | Terminal typing |

Keep effects soft. Many people find sharp ticks and glitch noise painful.

## Seamless loop

For each slide, synthesize only the notes and effects that start inside its own bars, keep their
ring-out (the fading tail) past the slide end, and add that ring-out onto the start of the slide. Never fold in the
next slide's notes. The decays of the last beat then sound under the first beat when the slide
loops, and the loop has no click or gap.

## Levels and export

- Mix drums, music and effects so effects sit just above the music.
- Build every folded slide first. Then apply one shared gain, chosen so the joined slides measure about -14 LUFS (loudness units, a measure of how loud people hear the sound). Then check that no slide's true peak, its highest level after playback conversion, passes -1 dBTP. Lower the shared gain if one does. Every slide then has the same level.
- Export each slide as a 4-second 48 kHz stereo WAV, `assets/audio/slide-N.wav`, for the render, and the whole song for review.

## Checks

Play each slide on loop three times and listen for a click, jump or drop at the loop point. Play the
joined preview and listen for the song to continue across slides. Measure loudness and true peak on
every slide and on the full preview.
