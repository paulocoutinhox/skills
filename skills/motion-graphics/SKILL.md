---
name: motion-graphics
description: Plan, source, build, score and render narrated editorial motion-graphics stories in 9:16 and 16:9, with real cut-out people, real pages under a highlighter, real logos and product screens, every spoken word landing on screen at its onset in mixed type, colour worlds, objects that act and motivated transitions, coded in HTML with GSAP and rendered locally. Use for faceless story shorts, founder or company origin stories, inventions, ideas and explainers told as editorial motion graphics, or to fix a motion-graphics edit that feels static.
license: MIT
---

# Motion Graphics

Tell a true story with a voice and show the evidence on screen. Each spoken line is one world held
for 2 to 4 seconds. Inside it, things arrive on the words: the person's real photo cut out and rising
out of a card, the line's words landing one by one in mixed type, a pen arrow, a highlighter sweeping
the exact words on the real page. The whole film is an HTML page with one paused GSAP timeline,
rendered locally with HyperFrames.

This skill owns the story edit, the device library, real-material sourcing, word timing, the motion
targets and the sound plan for this style. The `remotion` skill from `paulocoutinhox/skills`
([SKILL.md](https://github.com/paulocoutinhox/skills/blob/main/skills/remotion/SKILL.md)) owns React
video projects. The `reliable-information` skill
([SKILL.md](https://github.com/paulocoutinhox/skills/blob/main/skills/reliable-information/SKILL.md))
owns deep fact research when a claim is disputed. The `social-post` skill owns publishing copy. This
skill never publishes.

Read [sources and limits](references/sources.md) for where each rule and number comes from.

## 1. Agree on the film

Read the project folder and any earlier film first. Then settle:

| Input | Decision |
| --- | --- |
| Story | A founder, company, invention or idea, with the one surprising angle |
| Format | Short 9:16 at 1080x1920, or long form 16:9 at 1920x1080 |
| Length | 40 to 60 seconds for a short by default, or the user's target |
| Voice | Local text-to-speech, the user's own recording, or a voice the user may use |
| Language | Narration and on-screen language |
| Accent colour | The subject's brand colour, or the user's own accent |
| Music | The user's licensed track, or voice and effects only |
| Review | Whether the user wants to approve the script and sources before the final render |

Defaults: 9:16, about 2.5 spoken words per second, 12 to 18 short lines, one accent colour, a soft
music bed about 9 LU (loudness units) under the voice, and a final mix at -15 LUFS (loudness units
relative to full scale) with true peak at most -1 dBTP. Ask when the story, the voice rights or the
music rights are missing. Source and build the scenes that do not depend on them meanwhile.

The film talks about its story, never about how it was made. Narration and on-screen text never
mention AI tools, agents, prompts or code unless the story is about them.

## 2. What makes the style work

Check every scene against these.

1. **Held worlds, busy insides.** Do not cut every second. A world holds 2 to 4 seconds and a new element lands inside it every 0.2 to 0.4 seconds, on the words.
2. **Real people as moving cut-outs.** Black-and-white, high contrast, rising out of a card or dropping from the top, with the head breaking the card's top edge. When footage of the person exists and may be used, cut them out as video so they talk and turn. Use stills only for archive people.
3. **The depth sandwich.** Ground, then card or disc, then the big word, then the cut-out. The name or heading sits behind the head, 30 to 55 % covered.
4. **Every spoken word is on screen at its onset,** as design, not subtitles: thin connector words, one bold key word and one italic or script feeling word. Word times come from forced alignment, which matches the known script to the recorded voice, never from guesses.
5. **Real pages with a highlighter.** Capture the real page, tilt it 7 to 9 degrees, grade it with the paper look (nearly black-and-white with a trace of colour), add a vignette and shallow focus, and sweep the accent highlighter over the exact words.
6. **One physical action per scene.** An object flies in and parks in front of the words, letters assemble, a building rises, a ribbon swoops, a phone slides in and the camera snaps into its screen, a chart line draws through the real numbers.
7. **Puns on top of facts.** "Walked out" can show a doorway of light. Names, dates and numbers are always the real thing.
8. **Transitions with a cause,** 4 to 6 kinds per film. Worlds never crossfade.
9. **Colour worlds and one accent.** Photos stay black-and-white, but worlds change colour from scene to scene, and never two plain monochrome worlds in a row. Headlines use heavy extruded type, with stacked shadows that make the letters look like solid blocks.
10. **Editorial details:** small mono text, italic index numbers, crosshairs, a bottom ticket with a barcode, spec labels.
11. **Soft sound:** one soft sub thump (a very low bass hit) and air per world change, a few soft accents, one riser (a sound that climbs in pitch) into the payoff. No harsh ticks or glitch noise.

## 3. Motion targets

"Static" or "boring" feedback is measurable. Measure the render and meet these targets:

| Measure | Target |
| --- | --- |
| Dead frames (no zoom, pan or local motion) | 30 % or less |
| Longest dead stretch | 1.6 s or less |
| Frames with camera motion | 50 % or more |
| Median local motion after removing the camera | 0.8 px or more at 1080 wide |

For calibration, a film with 20 % dead frames, camera motion in 65 % of frames and 1.0 px local
motion reads as lively. A film near 50 % dead frames with only still photos reads as flat. Read
[render and checks](references/render-and-checks.md) for how to measure.

## 4. Workflow

1. **Script.** Write 12 to 18 short lines, one beat each: a hook first, the story in order, a thesis line near the end and a one-line call to action. Keep a shown form and a spoken form for each line. Read [voice and word timing](references/voice-and-word-timing.md).
2. **Voice and word times.** Make the voice, then run forced alignment on the known text to get every shown word's start and end. Listen for wrong readings and check suspicious durations.
3. **Source and fact-check.** Gather photos, footage, pages, logos and one small real clip with their licences, and check every claim against two sources. Read [sourcing and rights](references/sourcing-and-rights.md).
4. **Plan the beats.** One scene per line. Give each a world, a device and its one physical action, and pick 4 to 6 transition kinds. Fill the [film plan](assets/film-plan.md).
5. **Build** the page: one scene per line on one paused timeline, words scheduled from their onsets, devices scheduled from word times. Read [devices](references/devices.md) and [look and type](references/look-and-type.md).
6. **Check stills** at every beat and look for clipped text, words over busy textures, a visible crop edge on a cut-out, anything visible before its entrance and a highlighter on the wrong word.
7. **Sound.** Place cues on picture times and mix. Read [sound](references/sound.md).
8. **Render, measure and fix.** Render, make contact sheets (grids of frames) of the result at 5 fps, transcribe the final to prove no spoken word is hidden, measure motion against the targets, fix and render again.
9. **Deliver** the MP4, a three-line note (length, what is real, sources), `SOURCES.md` built from the plan's material table, and `captions.srt` built from `words.json` for the platform's own captions.

## 5. Long form

For 16:9, keep the same worlds and devices. Put cards on one third and words on the other. Open the
hook and each chapter at short pace, a world every 2 to 3 seconds, then let the body hold a world for
4 to 6 seconds with more arrivals inside it. Over a talking head, cut the speaker out as video and
stand them in front of a paper world with the chapter heading behind the head for about 25 to 35 %
of the runtime.

## 6. Example

A user wants a 45-second short on how a well-known toy company began as a carpentry shop. A good
plan:

- Hook on black: a flash, the founder's name slides in with a colour split, and "Nobody tells you how it started" builds word by word.
- A paper world: the founder's photo, with a checked licence, rises out of a card with the surname behind the head, and the year rolls on an odometer from 1916 to 1932.
- A captured encyclopedia page tilted 8 degrees, with the highlighter sweeping "wooden toys" on the word "toys".
- A terracotta world: wooden blocks fly in, spin and park in front of the word "BRICK".
- A black world for the thesis line, then bloom to white and a paper call to action.

Every date and name is checked against two sources, and every image has a licence in `SOURCES.md`.

A failing plan uses one grey world for 45 seconds, still photos, captions in one font at the bottom
and crossfades between scenes. The motion check shows over 45 % dead frames. Fix it with colour
worlds, a moving cut-out, one object action per scene and motivated transitions.

## 7. Hard rules

- Real material on every beat, with its licence or the user's right to use it logged.
- Never fake a real person's signature, document, quote or endorsement. Write a name as a pen label instead of a fake signature.
- Hedge what is unconfirmed. When sources disagree, write a line that is true either way.
- Grade photos before the build. The render does not grade.
- Animate wrappers, never an element that already has a CSS transform, and make every reveal safe to seek, so any frame drawn on its own is correct.
- Publish nothing.

## 8. Failures and recovery

| Failure | Next action |
| --- | --- |
| No usable photo of a person | Use the subject's official media only when the user accepts the rights position, or show a silhouette with a name label |
| The user cannot confirm footage rights | Use a still with a checked licence, or a silhouette |
| A page is behind a paywall or bot wall | Use an archived copy or the primary PDF, or drop the page device for that line |
| Only one source supports a claim | Hedge the line or cut it |
| Text-to-speech reads an acronym as two sentences | Write acronyms plain, such as `AI`, never `A.I.`, regenerate and recheck durations |
| Alignment returns a word with no time or a wrong time | Spell it out in the spoken form, realign that line and listen |
| No GPU for alignment | Load and run the WhisperX alignment model with `device="cpu"`. It is slower, not worse |
| A word appears clearly before its sound | Rebuild from the aligned times, never from estimates |
| An element jumps when scrubbing | It was animated with a relative tween or on a transformed element. Use absolute `fromTo` tweens on a wrapper |
| The `hyperframes check` command reports errors | Fix them before taking stills |
| A render stops partway | Render again to a new file name. Never overwrite an approved render |
| The render tool is missing | Deliver the page, assets and plan, and name the render step that did not run |
| Motion targets fail | Add camera drift, moving cut-outs and one object action per weak scene, then measure again |

Out of scope: editing live-action footage, React video projects (use `remotion`) and 2D cartoon
story shorts in a 3D world (use `animated-shorts`).

## 9. Descriptive-content rule

This package teaches the method in writing. It bundles no kit, fonts, textures, sound files or
scripts. Build the helpers in the user's project. When the user clearly asks for a reusable helper,
such as a motion meter or a mixer, write it in Python and run it with uv.
