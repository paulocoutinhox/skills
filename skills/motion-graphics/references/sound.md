# Sound

Read this after the picture times are set. The sound of this style is soft: it marks world changes
and a few moves, and it never fights the voice.

## Rules

- One soft sound per world change: a sub thump plus air. Not one per word.
- Inside a world, only moves that carry the story get a sound: a cut-out rising, the highlighter, a number rolling, a name landing.
- One riser into the payoff, a few sparkles on sheens and logos.
- No harsh ticks and no glitch noise.
- The effect's peak lands one frame after its picture event. Align each effect by its loudest point, not its start.

## Cue list

Write `sound.json` with the bed and a list of cues `[time, sound, dB]`, using times from the build,
such as a whoosh about 0.16 s before a scene ends. Expect close to 2 cues per second, mostly very
quiet.

| Sound | Typical level |
| --- | --- |
| Sub thump on a world change (2.4 s, falling 55 to 30 Hz) | -9 to -16 dB |
| Pop | -8 to -14 dB |
| Whoosh (about 0.6 s of filtered noise) | -10 to -15 dB |
| Swish (about 0.35 s) | -14 to -20 dB |
| Bass impact (falling 110 to 38 Hz) | -11 to -17 dB |
| Riser into the payoff (2 to 2.4 s) | -15 to -16 dB |
| Sweep down | -16 to -20 dB |
| Sparkle | -13 to -19 dB |

Make these sounds in code from noise and sine waves with a fixed seed at 48 kHz, or use a licensed
library of soft sounds.

## Bed and mix

- Use the user's licensed track. Start it about 1 s into the track, fade in over 0.25 s and out over 1.6 s.
- Keep the bed 7 to 10 LU under the voice, about 9 LU by default. LU means loudness units, so a bed 9 LU under the voice is clearly quieter but still heard. A bed that low needs no ducking, which means lowering the music automatically whenever the voice speaks.
- Dip the bed about 5 dB under the thesis line, with 0.25 s ramps.
- Sum voice, bed and effects with `amix=inputs=3:normalize=0`, then bring the mix to -15 LUFS (loudness units relative to full scale) with true peak, the highest level between samples, at most -1 dBTP in two passes: first `loudnorm=I=-15:TP=-1:LRA=11:print_format=json` to measure, then the same filter with the measured values and `linear=true`.
- With no licensed track, deliver voice and effects only.

## Check

Measure integrated loudness and true peak with `ffmpeg -i renders/final.mp4 -af ebur128=peak=true -f null -`.
The result must read about -15 LUFS and at most -1 dBTP. Listen once on headphones and once on a
phone speaker. The thesis line and every number must be clear on the phone speaker.
