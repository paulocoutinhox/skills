---
name: live-carousel
description: Plan, animate, score and render Instagram live carousels, where every slide is a short looping 4:5 video with code-made motion design, one continuous synthesized song on a fixed beat grid and seamless loops. Use for animated carousels, carousels with motion graphics, Instagram posts that move, or promoting a video, product, result or lesson as a swipeable series of looping slides, in pure-motion mode or with the user's cut-out photo.
license: MIT
---

# Live Carousel

Make an Instagram carousel that moves. Each slide is a 4-second looping video at 1080x1350. Words,
cards, counters and one travelling object land on the beat of one song that continues from slide to
slide. Everything is drawn with HTML, CSS and a paused GSAP timeline, rendered locally with
HyperFrames, and scored with music and effects made in code. No video or music model is needed.

This skill owns the slide plan, the beat grid, the motion rules, the loop rules, the code-made score
and the posting folder. The `social-post` skill from `paulocoutinhox/skills`
([SKILL.md](https://github.com/paulocoutinhox/skills/blob/main/skills/social-post/SKILL.md)) owns the
full caption, hashtags and alt text when the user wants them polished. This skill prepares files. It
never posts.

Read [sources and limits](references/sources.md) for where each rule comes from.

## 1. Agree on the carousel

Read the user's topic, facts, photos and any earlier carousel project first. Then settle:

| Input | Decision |
| --- | --- |
| Goal | What the reader should do after the last slide: watch a video, try a product, save, follow |
| Facts | Only the user's real numbers, tests, prices, hardware and results, each with where it came from |
| Mode | Pure motion with type and a travelling ball, or photo mode with the user's cut-out picture |
| Language | The language of the slides and caption |
| Look | The default dark tech theme, or the user's brand colours and fonts |
| Slides | 5 to 7 slides by default, one idea each. Instagram allows up to 20 items |
| Sound | Code-made score at 120 bpm (beats per minute) by default, energy per slide, and whether the user wants a calmer style |

Never invent a number, a test result or a quote. Credit a third party's work on the slide or in the
caption. When a fact is missing, ask, and build the slides that do not depend on it meanwhile.

Show the plan before you build: the theme, each slide's one idea and role, the key words, the number
or proof, and the call to action. Build after the user approves it.

The slides and caption talk about the topic, never about how they were made. They never mention AI,
agents, tools or prompts unless the topic itself is one of them.

## 2. The three rules

These rules separate a premium carousel from a cheap one:

1. **Easing.** Easing is how speed changes during a move. Nothing moves at constant speed. Enter
   with `expo.out`, fall with `power2.in`, pop with `back.out`. Use `none` only for things that must run at constant speed, such as a time ruler.
2. **Weight.** The ball falls with acceleration and squashes from its contact point,
   `transformOrigin: "50% 100%"`: scale 1.35 x 0.68, then 0.9 x 1.12, then back to 1 over about
   0.3 s. A key word punches on its beat: it scales up by about 8 % and back.
3. **Rhythm.** At 120 bpm one beat is 0.5 s and one bar is 2 s. Every event starts on a beat or half
   beat, and every slide lasts a whole number of bars. Otherwise the sound jumps when Instagram loops
   the slide.

## 3. Slide grammar

A slide is 2 bars, 8 beats, 4 seconds, and holds one idea. Typical roles are hook, proof, step,
number, detail and call to action.

| Beat | What happens |
| --- | --- |
| 0 to 0.5 | The main element starts entering and lands |
| 0.5 to 5 | Supporting words, cards and proof arrive, each starting on a beat or half beat |
| 6 | The swipe cue ("swipe →" in the slide language) pops in the bottom corner, except on the last slide |
| 7.5 to 7.875 | The ball leaves on the right and is fully off screen by 3.94 s |
| 7.5 to 7.9 | Everything else leaves in 0.2 s from beat 7.5 (3.75 s), so it is gone at 3.95 s, before the last frame at 3.967 s (frame 119 at 30 fps), and the loop restarts clean |

- A counter counts to its value within 2 beats, then holds still for at least 1 second so it can be read.
- Words rise word by word out of a mask. The first word starts on a beat or half beat, and the rest follow about 0.15 to 0.5 beats apart.
- Many people swipe with the sound off, so every slide must read without sound. The first slide must also work as a still. Put the hook in big type in the first half second.
- Keep every slide at 4:5. Instagram crops carousel items to the first item's shape.
- Frame 0 of slide 1 is often what people see before playback. The loop rule keeps frame 0 empty, so start the hook at beat 0, have it readable by 0.5 s (beat 1) and check a still at 0.5 s as the cover.
- Keep content between y 150 and y 1180 with 64 px side margins. The top bar sits at y 52 and the time ruler at y 1210 to 1280.
- Keep the ball and background drift away from text while it is being read.

Read [motion and layout](references/motion-and-layout.md) for the page frame, type tiers, helpers,
the travelling ball, photo mode and worked slide timelines.

## 4. Loop and continuity

A live carousel feels like one film cut into slides.

- **Loop rule:** The frame at the end must match the frame at the start. Everything is invisible at frame 0, enters from beat 0 and has left before the last frame. Background drifts run full cycles that close exactly at the slide length.
- **Ball:** In pure-motion mode, an orange ball leaves on the right at the end of one slide and enters on the left at the start of the next.
- **Ruler:** A time ruler under the slide shows the whole carousel's time running under a fixed cursor, with MM:SS labels, so slide 3 shows 00:08 to 00:12. Its ticks repeat every 2 s, so only its labels change when the slide loops.
- **Song:** One song runs across all slides in the joined preview. Each slide's audio is its own bars of that song. The ring-out (the fading tail) of only its own notes folds back onto its start, so each slide loops without a click. Make each slide's bars sound complete on their own, because the feed plays each slide by itself.
- **Top bar:** The same title and an "N/total" counter on every slide.

## 5. Tools

- Node.js 22.19 or newer, FFmpeg with `ffprobe`, and HyperFrames, a tool that renders HTML pages to video, through `npx hyperframes` (Apache-2.0).
- GSAP, a JavaScript animation library, for the timelines. Its standard licence is free for commercial use. It does not allow use inside no-code visual animation builders that compete with Webflow, which a coded carousel is not.
- Python with numpy and scipy, run with uv, for the score.
- Free fonts with an open licence, loaded from local files.

## 6. Workflow

1. **Plan** the slides and get approval.
2. **Set up** a project folder `carousel-<slug>/` with `carousel.json`, `slides/sN.html` with only each slide's own content and script, `assets/` for photos and cut-outs, and a shared `kit/` folder with the theme CSS, fonts and helper script. Install GSAP with npm in the project and copy `gsap.min.js` into the kit.
3. **Score** the song and effects per slide from `carousel.json`. Read [sound](references/sound.md).
4. **Assemble** each slide into its own HyperFrames page, `build/sN/index.html`, with the background, top bar, ruler, ball, audio clip and the slide content, in the order and with the root attributes given in [motion and layout](references/motion-and-layout.md). Each page gets its slide number, the total and its ruler start (slide index x slide length). Run `npx hyperframes check build/sN --json` and fix every error.
5. **Check** 4 stills per slide at 12, 35, 60 and 85 % of its length, for a 4-second slide `npx hyperframes snapshot build/s1 --at 0.48,1.4,2.4,3.4 -o work/snaps/s1`. Also take stills of the first and last frames, `--at 0,3.967`, and compare them. Only the ruler labels and one frame of ruler and drift motion may differ. Look for overlapping text, clipped words, the ball over a number, and a counter that is still moving. Fix and check again.
6. **Render** each slide with `npx hyperframes render build/s1 -o renders/slide-1.mp4 --fps 30 -q looks`, about a minute per slide. Copy `renders/slide-N.mp4` into the posting folder as `post/part-NN-of-TT.mp4`, then join them for the preview with `ffmpeg -f concat -safe 0 -i work/list.txt -c:v copy -c:a aac -b:a 192k carousel-full.mp4`. Encoding the audio again avoids clicks at the joins.
7. **Verify** every file and deliver.

Fill the [carousel plan](assets/carousel-plan.md) for the approval step. A `carousel.json` holds the shared settings and one entry per slide:

```json
{ "title": "Free local coding agent", "topbar": "LOCAL AI · $0", "bpm": 120, "style": "tech", "slides": [{ "file": "slides/s1.html", "bars": 2, "energy": 3, "ball": true, "sfx": [[0, "hit"], [1.5, "pop"], [7.5, "swoosh"]] }] }
```

## 7. Deliverables

- The files `post/part-01-of-06.mp4` to `post/part-06-of-06.mp4`, in posting order, named `part-NN-of-TT.mp4` for any count.
- `post/caption.md`: A hook line, three short lines, a call to action and 3 to 5 relevant hashtags, written for the audience in natural language.
- Alt text for each slide, describing what it shows. Add it in the app if it offers alt text for video items. Otherwise put a short description of the slides at the end of the caption.
- The file `carousel-full.mp4`, all slides joined, for review only.
- A preview page that shows the slides in a phone frame with arrows, like swiping.

To post, the user opens a new Instagram post, selects the videos in order and posts them as one
carousel. Posting through the Instagram API needs a professional account, an app with publishing
permission and the user's explicit request. Music added in the app replaces or mixes with the score,
so tell the user before they add any.

The `social-post` skill can polish the caption. Hand it the goal, the real facts, the language and
the slide list, and take back the caption, hashtags and alt text.

## 8. Example

A user wants to promote a video about running a coding agent on their own PC, with real test times.
A good plan has 6 slides:

1. The hook: "PAID." struck through and replaced by "FREE."
2. The three parts of the setup.
3. The command typed in a terminal.
4. The measured build time counting up to 1:54 next to two other real times as bars.
5. The honest limit: "big projects still favour the paid model".
6. The call to watch the full video.

Every number comes from the user's notes.

A failing plan puts three ideas on one slide, invents a "10x faster" claim, makes slide 4 last 5
seconds and lets the counter stop on the last beat. Split the slide, remove the claim, return to 2
bars and finish the counter 2 beats before the exit.

## 9. Failures and recovery

| Failure | Next action |
| --- | --- |
| A fact or number is missing | Ask, and build the other slides meanwhile |
| The sound clicks or jumps on loop | Make the slide a whole number of bars and fold only its own notes' ring-out onto the start |
| A word rests below its place and covers the next line | A `yPercent` in the start state was not reset to 0 in the end state |
| The accent on a tall condensed word is cut | Give the gradient text extra top padding and pull it up with a negative margin |
| A video inside a card is empty in stills | Use a still frame in the card |
| The ball jumps between slides | Match the exit point of one slide with the entry point of the next |
| Render tool not available | Deliver the slide pages and score, and name the render step that did not run |
| A render stops partway | Check `renders/` with `ffprobe` and render again only the missing or broken slides |
| Background removal fails on a photo | Ask for a cleaner photo, or make that slide pure motion |
| The user wants API posting without a professional account or permission | Hand over the posting folder to post by hand |

Out of scope: a single Reel (use `remotion`), a still-image carousel or cover (use
`social-thumbnail`) and paid ads.

## 10. Verify before delivery

Check every slide file with `ffprobe`: 120 video frames for a 4-second slide (`nb_frames`, or bar
count x 60), 30 fps, 1080x1350, H.264 video and an AAC audio stream lasting 4.000 to 4.03 s, because
AAC adds a short encoder delay. Measure loudness near -14 LUFS with true peak at most -1 dBTP, for
example `ffmpeg -i post/part-01-of-06.mp4 -af ebur128=peak=true -f null -`. LUFS measures
perceived loudness, and true peak (dBTP) is the highest level after playback conversion. Watch the
preview with sound and muted, swipe through it, and let each slide loop at least twice. Report the real file list, durations, loudness and anything still open.

## 11. Descriptive-content rule

This package teaches the method in writing. It bundles no kit, fonts, GSAP copy or scripts. Build
the theme, helpers and the score program in the user's project as part of the work. When the user
clearly asks for a reusable assembly or scoring tool, write it in Python and run it with uv.
