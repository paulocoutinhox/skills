---
name: animated-shorts
description: Plan, build and render 55 to 70 second vertical animated story shorts with flat 2D cartoon characters inside a painted 3D toon world, drawn with three.js in Remotion. Use for history, science, money or faith stories told as fast, dynamic cartoon shorts with one narrator, ink outlines, depth of field, gliding cameras, word-timed action, synthesized sound effects and an original score, or to make an existing 3D short match a measured visual style.
license: MIT
---

# Animated Shorts

Make a vertical story short that feels alive in every frame: one surprising true story, one fast
narrator, flat cartoon characters standing in a colourful 3D world, a camera that never stops
moving, and sound that hits on the words. Everything is drawn from code with three.js inside
Remotion and rendered on the user's machine.

This skill owns the story formula, the shot plan, the look of the world and the characters, the
camera grammar, the sound plan and the quality loop for this kind of short. The `remotion` skill
from `paulocoutinhox/skills`
([SKILL.md](https://github.com/paulocoutinhox/skills/blob/main/skills/remotion/SKILL.md)) owns
general Remotion setup, project layout, fonts, captions and cloud rendering. Use it when it is
installed and the task needs those details. The `social-post` and `social-thumbnail` skills own the
publishing copy and the cover. This skill does not publish anything.

Read [sources and limits](references/sources.md) for where each technique and number comes from.

## 1. Agree on the short

Read the project folder, `package.json`, the Remotion entrypoint, `src/Root.tsx` and any earlier
shorts before you ask anything. Then settle these inputs:

| Input | Decision |
| --- | --- |
| Story | One true event with a visible cause and effect, or a text the user names, such as a Bible passage |
| Facts | Sources for every claim and every joke, written above the script |
| Language | Narration language, and whether a second language version is needed |
| Voice | Recorded voice, a text-to-speech voice the user may use, or a voice file the user supplies |
| Look | The house style in this skill, or a reference the user is allowed to study |
| Output | 1080x1920 at 30 fps as the working size, and the final size, such as 1440x2560 |
| Text on screen | None by default, or burned-in word captions when the user asks |
| Mix | Loudness target and the music/effects balance the user prefers |
| Machine | GPU, free disk space and a large drive for render temp files |

Use these defaults when the user has not chosen: 55 to 70 seconds, about 3.7 spoken words per
second, one steady narrator, English, no captions, and a final export of 1440x2560 with
`--scale 1.3333`. Mix to -15 LUFS with a true peak of at most -1 dBTP. LUFS is the standard unit of
average loudness, and dBTP is the highest peak level after the sound is turned back into a wave.
Ask before you go on when the story facts, the voice rights or the language are missing, because
each one changes the script and every timing after it. Do the world and character work that does
not depend on them while you wait.

The finished short talks about its story, never about how it was made. Narration, on-screen text
and file metadata never mention Remotion, code, prompts, agents or AI unless the user asks. A
platform's required synthetic-media disclosure goes in that platform's own setting, not in the
video.

## 2. Respect the reference boundary

A look reference is study material. Measure it into numbers and rules, then build your own story,
characters, props, shots and voice. Never trace, copy or recreate a channel's scripts, characters,
mascots or signature shots, and never say its name in the narration or the description. Never
upload, publish or send the reference videos or frames. Use only references the user owns or may
study. When the user asks for a copy of a specific show, offer an original short in the same
general technique instead.

## 3. Prepare the project

Use the user's Remotion project, or create one with the `remotion` skill or the official
`create-video` command. Add `three`, `@react-three/fiber`, `@remotion/three` and
`@react-three/postprocessing` on versions that match the installed `remotion`. Keep every
`@remotion/*` package on the exact same version as `remotion`. Register the short as its own
composition, such as `StoryShort`, at 1080x1920 and 30 fps, with its source in its own folder, such
as `src/videos/story/`.

- Draw the scene inside `ThreeCanvas` with `width` and `height` from `useVideoConfig()`.
- Drive every value from `useCurrentFrame()`. Never read time from React Three Fiber's `useFrame()` state or delta, `Math.random()` or wall-clock time. Render-only callbacks, such as the effect composer's, are fine. Use Remotion's `random(seed)` for seeded randomness.
- Render with `--gl=angle` on a desktop with a GPU, or `--gl=angle-egl` on Linux with a GPU. A machine without a GPU needs `swangle` and is slow. Standard hosted CI runners have no GPU, so plan local renders.
- Point the render temp folder at a large drive before the first still. Each bundle copies `public/`.

When an earlier short exists in the project, copy its folder to start the new one. The look lives in
the light, paint, ink, lens and character files. The story lives in the timeline, the layout and the
cast roles.

## 4. Pipeline

Work in this order. Each stage has a file or folder that later stages read, so save it before you
move on.

1. **Topic and facts.** Pick one surprising true story with a physical cause and effect that can be
   shown, plus one everyday comparison that explains it, such as a child on a swing. Write the facts
   and their sources at the top of `SCRIPT.md`. A joke must also be a real fact.
2. **Script.** Write 200 to 260 words with the beat formula in
   [script and voice](references/script-and-voice.md). Get the user's approval of the script
   before voice work, because every later timing hangs on the words.
3. **Voice and word times.** Record or generate `voice.wav`, then make `words.json` with the start
   and end of every word. Check the word times by ear and fix them by hand. From here on, every cut,
   reaction and sound is timed to `words.json`. The file is a list such as `[{ "word": "Seventy-four", "start": 0.12, "end": 0.55 }]` in
   seconds, with frame = `Math.round(start * 30)`.
4. **Shot plan.** Turn the script into a shot table in one timeline file, such as `story.ts`, with
   shots, crossfades, the flash, camera keys, impact shakes, depth of field per beat and foreground
   props. Read [camera and motion](references/camera-and-motion.md).
5. **World.** Build the place, light presets, sky, fog, painted textures and props. Read
   [world, light and colour](references/world-light-and-colour.md).
6. **Characters.** Draw the cast as flat 2D cards with their own ink, lit by the scene light, with
   blinks, walks and effect sprites. Read [characters](references/characters.md).
7. **Ink, lens and grade.** Add the outline pass, lens blur, bloom, tone mapping and grade in a
   fixed order. Read [ink, depth and post](references/ink-depth-and-post.md).
8. **Lock the picture times.** Freeze shot boundaries and event frames. Any later timing change
   means you rebuild the sound.
9. **Sound.** Build an event table from the locked frames, synthesize the effects, write an
   original score, duck it under the voice and mix to the target. Read
   [sound](references/sound.md).
10. **Look checks.** Render stills at half size from every shot, compare them with the targets and
    fix the worst problems first. Read [look match and QA](references/look-match-and-qa.md).
11. **Final render and QA.** Render the final size, mux the mix in, then check every frame and the
    loudness. Fix and check again.
12. **Deliver.** Hand over the video, the mix, the stems, the script with sources and short
    production notes.

Use the [short brief template](assets/short-brief.md) to keep the facts, script table, locked
frames and checks together.

## 5. What makes it dynamic

A short feels dead when the camera holds still, when actions land after the words, or when the
picture repeats what the voice says. Apply these rules to every shot:

- **The camera never freezes.** Every hold creeps toward the subject: the distance to the look point
  shrinks by 0.1 to 0.3 % per frame, and by 0.4 to 0.6 % on a punch word. Short still moments
  under 12 frames are allowed. A hold of 12 frames or more without motion reads as a frozen video.
- **Moves are glides, big jumps are cuts.** Move with a smootherstep curve, an S-curve that starts
  and ends at rest, over 18 to 40 frames. Its top speed is typically 14 to 16 px per frame at 720p,
  never above 25. Cut on a big change of place or size. Change place or time of day with a 6 to 8
  frame crossfade.
- **Action lands on the word.** Every visual reaction starts 0 to 3 frames before its word in
  `words.json`. A gag that lands late feels slow, however good it looks.
- **Impacts kick.** A hit, snap or fall gets a shake that flips sign every frame and fades out over
  7 frames. Do not use a floating hand-held drift.
- **Lean in on drama.** Use camera rolls of about ±2 to 2.3 degrees (4 to 4.6 degrees from side to
  side), low lens heights and a foreground prop in about one shot out of three.
- **Show, do not repeat.** Each sentence gets a literal picture with a prop that carries the joke.
  The narration never describes what the viewer already sees.
- **Characters breathe.** Blinks every 0.5 to 2.3 seconds, a walk bob of 1.5 % (stroll) to 2.5 %
  (march) of body height, leans of 1 to 7 degrees, planted feet and effect sprites, small flat
  drawings such as bursts, notes, splashes and speed lines on impact.
- **Something changes every 1.5 to 3 seconds:** A cut, a camera key, a reaction, an effect sprite or
  a light shift. Check the shot table for gaps over 3 s.
- **Frame 0 is the hook picture.** No fade in from black and no title card.
- **The last shot loops.** Frame it so it cuts cleanly back into frame 0 when the platform loops.
- **Cards squash and stretch:** 1.08 tall and 0.93 wide for 2 frames before a jump, 0.9 tall and
  1.08 wide for 3 frames on landing, with the feet fixed.
- **Match cuts:** Cut on matching motion or shape at least once per short, such as a swinging seat
  to a swaying deck.
- **Numbers live in the world:** Show key numbers as props such as signs, chalk or stamps, inked and
  lit, rather than as overlay text.
- **Lead room:** Give a walking or falling subject about 60 % of the frame ahead of it, and move the
  look point ahead of the motion by 0.3 s.
- **Light follows the story.** Change the light at turning points, for example day for the action,
  golden hour for the explanation, and back to day for the twist.
- **Sound hits on frame.** Every effect starts on its event frame, and the music ducks under the
  voice so it never fights the words.

## 6. House look in short

These are the values that worked for this style. Treat them as starting points and change them
only after you measure a reason.

| Area | Target |
| --- | --- |
| World ink | Near-black `#030303` to `#0b0a0c`, about 5 px near and 3.3 px far at 1080x1920, on silhouettes, depth jumps and sharp creases only |
| Character ink | Dark plum `#201628` to `#2f1d28`, thicker on the shadow side, drawn into the card |
| Day colour | Median brightness about 0.57, no crushed blacks, saturated lit colours, sky from about `#3e7fd2` at the top to a lighter horizon |
| Golden hour | Low sun behind the subject, peach horizon, violet-blue shade, never brown shade |
| Shade | Two tones, cool tint only in the shade, fog equal to the horizon colour |
| Depth | Lens blur on close and medium shots, focus on the eyes, wide and aerial shots sharp |
| Characters | Bean heads, about 3.5 head heights, stick limbs, ink-dot hands, no blush, lit by the scene |
| Post | Ink, then lens blur, then bloom on bright emissive parts only, then neutral tone mapping, then grade |

Scale every pixel-sized value by the drawing buffer height / 1920, read from the renderer with
`gl.getDrawingBufferSize`, never from `useVideoConfig().height` or the still's file size. A 0.5 still
renders a 1920-high buffer, and the 1.3333 final renders a 2560-high one.

Keep faces, the prop that carries the joke and any captions out of the bottom fifth and the right
edge, where platform buttons sit. Check the current platform overlay.

## 7. Example

A user asks for a short about soldiers who broke a bridge by marching in step. A good run:

- The file `SCRIPT.md` opens with the facts: the place, the date, the number of soldiers, the drop, the
  injuries and the rule it created, each with a source.
- The hook says the whole absurd fact in one line in the first second. The explanation compares the
  bridge to a child on a swing. The last line flips the opening.
- The shot plan has about 15 shots for 67 seconds, and no shot runs over 6 seconds without a new
  camera key. Day light runs through the collapse, golden hour carries the swing explanation, and
  day returns for the ending.
- The sound table puts the bolt snap on the frame of the word "snaps", and the marching steps on the
  story's march rhythm.
- Stills at half size show ink on the world, blur behind close-ups and lit characters. The final QA
  finds no frozen spans, no black or white frames and a loudness near the target.

A failing run: the narrator says "the bridge starts bouncing" while the picture already shows a big
bounce, the camera holds still for a second on the explanation, and the snap sound lands half a
second after the break. Fix the line, add a creeping push-in and rebuild the sound from the locked
frames.

## 8. Failures and recovery

| Failure | Next action |
| --- | --- |
| Facts or voice rights missing | Ask, and build the world and cast meanwhile, without final timing |
| Word times drift from the voice | Fix `words.json` by ear before any shot timing |
| Camera ends inside a house or behind a wall | Remove or hide anything that blocks the line from the lens to its target |
| Ink missing under blur | Run ink as its own pass before the lens blur |
| Stills and final look different | Scale every pixel value with the drawing buffer height |
| Render dies with no space left | Point the render temp folder to a large drive and clean old bundle folders after asking |
| Wrong or missing audio in the final file | Render muted, then map the video from the render and the audio from the mix |
| The render stops partway | Render the missing range with `--frames=a-b` to a new file and join the parts with FFmpeg's concat demuxer, or render the whole file again. Never report the partial file |
| FFmpeg is missing | Install it, or stop before the mix and QA and report it |
| No text-to-speech or word-timing tool | Ask for a voice file and word times, or mark the words by ear |
| Node or Remotion is missing | Set up Remotion with the `remotion` skill first |
| Picture timing changed after the mix | Rebuild the event table and the mix |

Out of scope: landscape videos, shorts longer than 90 seconds, photoreal or generated video. Route
them to the `remotion` skill or decline. Do not stretch this style to fit them.

Never report a still, a draft render or a planned mix as the finished short. Keep earlier approved
renders, and write new renders to new filenames.

## 9. Deliver with evidence

Return the final MP4 path, its real size, fps, duration and loudness, the mix and stems, the
composition ID, the commands that rebuild it, `SCRIPT.md` with sources, sample stills and the QA
results. State what was really rendered and checked, and name any open problem, such as a voice
that still needs rights or a shot the checks flagged.

## 10. Descriptive-content rule

This package teaches the technique in writing. It bundles no project code, scripts, parsers or
generated data. Build the project's own source files in the user's Remotion project. When the user
clearly asks for a separate helper, such as a frame checker, write it in Python and run it with uv.
The sound program is part of the short's own source, so keep it in the user's project and run it
with uv as well. Update the facts stored in this package only when the user asks.
