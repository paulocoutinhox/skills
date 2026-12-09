# Sound

Read this after the picture times are locked. Build the sound in the user's project as a small
Python program run with uv, using numpy and scipy, or in a sound tool the user prefers. All effects
and music are original. Do not use music or effects you have no right to use.

## Event table

Start from two sources: `words.json` for speech, and the timeline constants for picture events. Read
both from the same constants file the picture uses, so a retime happens in one place.

Each cue records time, frame, name, the sound it uses, a level, pan, low-pass, reverb send and a
group. Every generated sound returns its anchor, the moment of its peak, so the peak lands on the
event frame. A whoosh peaks on its cut. A swell into a flash peaks late. Cues can be cut hard at a
planned flash.

Write a cue sheet next to the mix with every event's time, frame, planned level and measured level.
It is the evidence that sound and picture line up.

## Effects you can synthesize

| Family | Examples and method |
| --- | --- |
| Steps | Boot on wood, built from a short click plus a body thump. A marching column layers about 30 boots spread over 7 ms, plus a deck boom |
| Creaks | Stick-slip friction impulses driving wood or metal resonators, with gliding rates, for groaning chains, swings and planks |
| Metal | Modal clinks and rattles, built from a few ringing tones that fade at their own rates, a strained bolt, a snap with a crack and two ringing halves, a hammer tink |
| Air | Noise with a moving band for whooshes, peaking early for camera moves |
| Water and wood | Splash built from thump, slap, body, bubbles and spray, bubble plinks, a river bed, a wood crack |
| Voices | Formant voices, buzz shaped by the vowel resonances of a mouth, for oof, whoa and oh, distant murmur from many voices, cheers and applause from many claps |
| Nature | Breeze with gusts, birds, crickets, flag flutter |

Put each effect at a distance from the camera, with `d` at least 3.5 m: gain `-14 * log10(d / 3.5)`
dB, low-pass `17000 * (3.5 / d) ^ 0.55` Hz clamped to 1.8 to 17 kHz, and a reverb send that grows
with distance.

## Music

Write an original score that follows the story beats. Tie its tempo to the picture when the story
has a rhythm. For a march, 120 bpm makes one quarter note one footfall, so the beat grid is the step
grid.

- Change sections with the picture: a full hook that stops on the white flash, a light band for the setting, a climb for the tension, and a dead stop on the turning word with silence through the impact and the deadpan joke.
- Let the explanation take its own feel, such as a slow sway or a music-box waltz whose downbeats hit the swing pushes.
- Leave holes for important lines, and end on the last spoken word.
- Synthesized brass, fife, glockenspiel, whistles, snare, timpani, pizzicato and pads are enough for a comic score.

## Mix

- Keep the voice as recorded: gain only, no EQ, compression or pitch change, unless the voice is clearly broken.
- Merge words less than 0.3 s apart into speech spans. Duck the music, which means lowering it automatically, by 3 dB from 0.08 s before each span to 0.12 s after, with a 70 ms attack and 450 ms release.
- Set music sections 9.5 to 12 LU under the voice (an LU is one step of loudness, about 1 dB), quieter in soft sections. Dip 2 to 4 dB under quiet sentence-final words and let the band bloom in the gap after them.
- Set each effect by its peak loudness against the voice, then lower it by 6 dB, plus distance offsets. Set ambience beds 19 to 30 LU under the voice.
- High-pass the effects at 25 Hz and the music at 30 Hz.
- Default master: -15 LUFS integrated (average loudness over the whole short), true peak at most -1 dBTP, through a look-ahead limiter with oversampling. Use -14 LUFS when the user wants the measured style's level.
- Output 48 kHz stereo 24-bit WAV at the exact video length, plus voice, music and effects stems, one file per group, at mix gain that sum to the mix.

A user preference such as music +3 dB and effects -6 dB applies on top of these levels. Record it in
the brief.

## Checks

- Measure integrated loudness, loudness range and true peak with ffmpeg's `ebur128` filter with `peak=true`.
- Measure the voice against the music and effects in each section. The voice should sit about 9.5 to 12 LU above the bed, and quiet moments on spoken words should still stay above it.
- Listen to the whole mix on speakers and headphones. A meter cannot hear a hit that lands late.

## Timing rules

- Actions and expressions land 2 frames before the word, within 0 to 3 frames.
- Steps land on footfalls, and music beats land on steps.
- A wind-up holds 6 to 7 frames, strikes on one frame 2 frames before the word, then bursts for 4 to 5 frames.
- A cheer starts a little before its line.
- Everything stops on the planned flash.
- If any picture time changes after the mix, rebuild the event table and the mix.
