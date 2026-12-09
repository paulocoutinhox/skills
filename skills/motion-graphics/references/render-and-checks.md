# Render and checks

Read this when you build the page, take stills, render, and measure the result.

## Tools

- Node.js 22.19 or newer and FFmpeg.
- HyperFrames (`npx hyperframes`, Apache-2.0), which renders an HTML page with seekable animation in headless Chrome and encodes it with FFmpeg. It refuses Node versions older than 22.19 and stops with `ffmpeg_not_found` when FFmpeg is missing.
- Check the flags of the installed version with `npx hyperframes <command> --help` before relying on one.
- GSAP for the timeline. Its standard licence is free for commercial use, but it does not allow use in no-code visual animation builders that compete with Webflow. A code-built film is a normal use.

## Page contract

- The project folder holds `index.html` and an `assets/` folder. Write asset paths as `assets/...`, with no leading slash.
- The root element has `data-composition-id`, `data-start="0"`, `data-width`, `data-height` and `data-duration`. The root's `data-duration` sets the film length: anything past it is cut, and a film that ends early holds its last frame.
- Build one GSAP timeline with `paused: true` and register it as `window.__timelines["<composition-id>"] = tl`, using the same id as the root.
- Timed media uses `class="clip"` with `data-start`, `data-duration` and `data-track-index`. Stacking order comes from `z-index`, not the track index.
- An `<audio>` clip needs an `id` and takes `data-volume`, or it is left out of the mix.
- A `<video>` clip is muted unless it has `data-has-audio="true"`. Time the `<video>` itself and animate its wrapper.
- Never tween `display`, `visibility` or `autoAlpha` on a `.clip`. Animate a child or a wrapper instead.
- Load every font with `@font-face` from a file in `assets/fonts/` and wait for it before the first frame.

A minimal page:

```html
<style>.scene { visibility: hidden; }</style>
<div id="root" data-composition-id="story" data-start="0" data-width="1080" data-height="1920" data-duration="45">
  <div class="scene" id="s1"><div class="cam"><span class="w" data-w="0">Nobody</span></div></div>
  <audio id="vo" class="clip" src="assets/audio/vo.wav" data-start="0" data-duration="45" data-track-index="1" data-volume="1"></audio>
</div>
<script src="assets/gsap.min.js"></script>
<script>
const tl = gsap.timeline({ paused: true });
tl.set("#s1", { visibility: "visible" }, 0);
tl.fromTo("#s1 [data-w='0']", { opacity: 0, filter: "blur(10px)" }, { opacity: 1, filter: "blur(0px)", duration: 0.16, ease: "power2.out" }, 0.08);
window.__timelines = window.__timelines || {};
window.__timelines["story"] = tl;
</script>
```

## Seek-safe rules

The renderer jumps to any time and draws one frame. Every frame must be correct on its own.

- Put every tween at an absolute time. Use `fromTo` with explicit start values, never a relative `to` that depends on the frame before.
- No `requestAnimationFrame` loops, timers, CSS animations, `Math.random()`, `Date.now()`, network fetches or `repeat: -1` at render time. Use a fixed seed or a formula for every random-looking layout, and a finite repeat count.
- Switch scene divs, which are not clips, with two timeline `set` calls: visible at the start and hidden at the end. Start each scene about 0.14 s before its line and end it 0.04 s after the next scene starts, so the next one covers the join. Raise the stacking order with scene order.
- Exits use `immediateRender: false`. Otherwise their visible start values apply as soon as the tween is created, overwrite the entrance's start values and show the element before its entrance.
- Animate a wrapper, never an element that already has a CSS transform such as a static tilt. A GSAP transform tween rewrites the whole transform and loses the tilt.

## Stills during the build

Run `npx hyperframes check --json` and fix every error. It runs the linter, then a browser pass for
runtime errors, layout, contrast and audio. Then take stills at every beat with
`npx hyperframes snapshot . --at 1.2,3.4,5.9 -o work/snaps` and look at each one for:

- Text clipped at the frame edge
- Words over a busy texture
- The crop edge of a cut-out showing
- Something visible before its entrance
- A highlighter or pen mark on the wrong word
- Key words under the platform buttons: in 9:16, keep them out of the right 160 px and the top 200 px

## Render and add the sound

The page stays silent, or holds the voice only for previews. The final sound comes from the mix,
added after the render. The FFmpeg command below joins the rendered picture and the mix into one
file (muxing) without encoding the picture again.

```bash
npx hyperframes render . -o renders/v1.mp4 --fps 30 -q delivery
ffmpeg -i renders/v1.mp4 -i work/mix.wav -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 256k -shortest -movflags +faststart renders/final.mp4
```

A 50-second short renders in about a minute on a desktop. Keep earlier approved renders and write new
ones to new names.

## Measure the motion

Measure the render with OpenCV's dense optical flow, which estimates how every pixel moves from one
frame to the next:

1. Shrink each frame to 180x320 grey, or 320x180 for 16:9, and report distances scaled to a 1080 px short side.
2. Compute flow between neighbouring frames with `cv2.calcOpticalFlowFarneback(prev, next, None, 0.5, 3, 15, 3, 5, 1.2, 0)`.
3. Sample the flow on a 6 px grid with an 8 px margin.
4. Fit the camera with `cv2.estimateAffinePartial2D(points, points + flow, method=cv2.RANSAC)`. RANSAC ignores the moving parts and fits the movement most of the frame shares. From `[[a, -b, tx], [b, a, ty]]`, the scale is `hypot(a, b)` and the rotation is `atan2(b, a)`. Measure pan as the movement of the frame centre, because `tx` and `ty` include zoom.
5. Local motion is the mean flow left after removing the camera's flow, in px per frame at 30 fps. Zoom and pan are per second.
6. Skip cuts and flashes: frames whose mean grey difference is above 28 on a 0 to 255 scale.
7. A frame is **dead** when zoom is under 0.6 % per second, pan under 12 px per second and local motion under 0.6 px. The **camera moves** when zoom is at least 0.6 % per second, pan at least 12 px per second or rotation at least 0.3 degrees per second.

Report dead %, camera-moving %, median pan, median and 90th-percentile local motion, the longest dead
run and the cut count. Compare with the targets in the entrypoint. A heat map of the flow per frame
shows where the motion is. If the user asks for a reusable meter, write it in Python and run it with
uv.

## Final checks

- Contact sheets (grids of frames) of the render at 5 fps.
- A transcript of the final audio compared with the script.
- An `ffprobe` check of size, frame rate, duration and audio stream.
- Integrated loudness and true peak.
- Watch it once at full speed with sound and once muted.
