# Look match and QA

Read this for look checks during production, for a pass that makes the short match a measured
style, for the final render and for frame-by-frame QA.

## Rendering setup

- Register the short as its own composition, 1080x1920 at 30 fps, and render the final with `--scale 1.3333` for 1440x2560.
- The three.js scene needs the ANGLE renderer: pass `--gl=angle` on a desktop with a GPU, or `--gl=angle-egl` on Linux with a GPU. A machine without a GPU needs `swangle`, which is slow. Hosted CI runners have no GPU.
- The `ThreeCanvas` component from `@remotion/three` needs `width` and `height` from `useVideoConfig()`. Drive every animation from `useCurrentFrame()`, never from React Three Fiber's `useFrame()` clock. Put `layout="none"` on a `Sequence` inside the canvas.
- Every Remotion bundle copies `public/` to the temp folder and does not delete it. With a large `public/` this fills a system disk fast. Set `TMPDIR` on macOS and Linux, or `TEMP` and `TMP` on Windows, to a folder on a large drive before rendering. When the project is finished and nothing is rendering, ask the user before you delete old `remotion-webpack-bundle-*` and browser profile folders there.
- In JavaScript strings, write Windows paths with forward slashes. A backslash before `r` becomes a carriage return.
- Keep scratch TypeScript files out of the type check, for example by naming them `.txt` inside `out/`.

## Stills during production

Bundle once with `npx remotion bundle`, then render a list of frames from that bundle as JPEG at
quality 88 and half size, such as `npx remotion still build StoryShort out/s/0120.jpg --frame=120 --scale=0.5 --jpeg-quality=88 --timeout=180000 --gl=angle`.
The timeout is in milliseconds. Log browser errors. Pick at least one settled frame from every
shot, both sides of each crossfade, the flash, each impact and the last frame.

React Three Fiber keeps the device pixel ratio at 1 or more, so a still rendered at scale 0.5 is
still drawn in a full-size buffer. This is why every pixel value must scale with the drawing buffer height.

Look at the stills against the house targets before you render a video. Fix the worst problem
first.

## Look-match loop

Use this loop when the user wants the short to match a style they may study.

1. **Measure the reference.** For each area, write numbers, not adjectives, in a report: motion, depth, textures, characters, lighting, outlines and grade. Mask burned-in captions before measuring, and do not mistake caption outlines for scene ink. Measure the same things on your own stills and state the gap. Each report ends with a recipe for your own files and the top five changes by visual impact.
2. **Split the work by file owner.** Give each area its own copy of the project folder and one owner. Owners edit only their own files. The areas are:
   - Camera and timeline
   - Sky, light, shading and grade
   - Textures and buildings
   - Characters and card lighting
   - Ink, lens blur and post
3. **Share contracts.** Values that one area reads from another, such as the `NOINK` layer, the depth-of-field table, foreground props or light presets, live in exported constants. A change to a contract is announced to every owner that reads it.
4. **Merge.** Back up the main folder, copy only the owned files, run the type check, then copy main back into every working copy before the next round.
5. **Review.** Build side-by-side sheets with your frames on top and reference frames below, all at the same height. A fresh reviewer scores each area out of 10 and lists numbered fixes with frame numbers. Send each fix to its owner.
6. **Repeat** until the scores stop rising or the user is satisfied.

Parallel helpers and a separate reviewer are optional. Without them, run the same areas one after
another and review your own sheets with fresh eyes.

Keep reference videos and frames private. Do not copy their characters, props or shots.

## Final render and mux

```bash
npx remotion render src/index.ts StoryShort out/story/video.mp4 --codec=h264 --crf=16 --scale=1.3333 --gl=angle --muted --color-space=bt709 --overwrite=false
ffmpeg -i out/story/video.mp4 -i audio/mix.wav -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 320k -shortest -movflags +faststart out/story/final.mp4
```

Render muted, then map the video from the render and the audio from the mix. Confirm with `ffprobe`
that the size is exactly 1440x2560. If it is not, use `--scale=1.333333333`. A 67 second short at 2K renders at about 4 frames per second on a desktop GPU, about 10 to 12
minutes. Lower `--concurrency` when memory runs out. Keep film grain off: it made one 2K file
about 910 MB instead of about 250 MB.

## Frame-by-frame QA

Check the final file, every frame, before you deliver:

| Check | Rule |
| --- | --- |
| Specs | The `ffprobe` report shows the expected size, 30 fps, frame count, duration and audio stream |
| Loudness | The `ebur128` filter shows integrated loudness, range and true peak near the target |
| Silence | No unplanned silence of 0.3 s or more below -45 dB |
| Black frames | Mean brightness below 0.04 |
| White frames | Mean brightness above 0.93, except the planned flash |
| Frozen spans | Mean frame difference below 0.02 (8-bit units) for 12 frames or more |
| Pops | Frame difference above 3 x the local median over ±8 frames plus 1.0, except planned cuts, crossfades, the flash, kicks and each shot's first frame |
| Per shot | Median brightness, contrast, 2nd and 98th percentiles and saturation against the targets |

Analyse frames at a small size, such as 180x320. Make contact sheets of 2 seconds (60 frames) each
with frame numbers on them for review only. Fix what the checks find, then run them again. If the
user asks for a reusable checker, write it in Python and run it with uv.

Native FFmpeg filters cover most checks: `blackdetect` for black frames, `freezedetect=d=0.4` for
frozen spans of 12 frames, `silencedetect=n=-45dB:d=0.3` for silence, `signalstats` for brightness
per frame, and `tile` with `drawtext=text='%{n}'` for numbered contact sheets. A pop checker needs
a Python helper run with uv, written only when the user asks. Otherwise review the sheets by eye and
say that check did not run.

## Delivery evidence

Report the final path, real size, fps, duration, loudness, true peak, the QA results with any
remaining flags, and the stills and sheets you reviewed. Brightness flicker between frames should
stay well under 1 %. Say which checks ran and which did not.
