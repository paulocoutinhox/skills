# Sources and limits

Checked: **2026-12-04**. Scope: vertical story shorts with flat 2D cartoon cards in a painted 3D
world, rendered with three.js inside Remotion on a local machine.

## How the technique was gathered

The procedure, targets and values come from a finished 67 second short about the 1831 Broughton
Suspension Bridge collapse, from a second finished short about Joseph in Egypt, and from frame
measurements of a set of published cartoon shorts in the same general style. The measurements cover
motion, depth, textures, characters, lighting, outlines and grade. Where early measurements and the
values of the finished short disagree, the finished values are used, because they are the ones that
were reviewed on screen. This package bundles no project code, sound programs, helper scripts or
third-party frames.

| Subject | Where to find it |
| --- | --- |
| Pipeline, user rules, failures and recovery | Entrypoint |
| Rendering setup and common render problems | [Look match and QA](look-match-and-qa.md) |
| Readability traps | [World, light and colour](world-light-and-colour.md) and [characters](characters.md) |
| Script formula and worked scripts | [Script and voice](script-and-voice.md) |
| Story timeline, camera keys, kicks, motion measurements | [Camera and motion](camera-and-motion.md) |
| Light presets, shading, sky, fog, water, textures, buildings, grade | [World, light and colour](world-light-and-colour.md) |
| Character drawing, card lighting, walks, blinks, effects | [Characters](characters.md) |
| Ink pass, lens blur, bloom, tone mapping, post order | [Ink, depth and post](ink-depth-and-post.md) |
| Event table, synthesized effects, music, ducking, mix | [Sound](sound.md) |
| Stills, merges, side-by-side sheets, frame QA | [Look match and QA](look-match-and-qa.md) |

## Technical sources

| Source | What it supports here |
| --- | --- |
| [Remotion: three.js](https://www.remotion.dev/docs/three) and [ThreeCanvas](https://www.remotion.dev/docs/three-canvas) | The `ThreeCanvas` component needs `width` and `height`, animation comes from `useCurrentFrame()`, not `useFrame()`, and a `Sequence` inside the canvas needs `layout="none"` |
| [Remotion: GL options](https://www.remotion.dev/docs/gl-options) | Use `angle` for three.js on a desktop, `swangle` without a GPU, and hosted CI has no GPU |
| [Remotion: render CLI](https://www.remotion.dev/docs/cli/render) | `--scale`, `--concurrency`, `--gl`, `--crf` and `--overwrite` |
| The npm registry on the check date | Versions `remotion` and `@remotion/three` 4.0.548, `three` 0.187.0, `@react-three/fiber` 9.8.2, `@react-three/postprocessing` 3.2.2, `postprocessing` 6.39.6 |
| [ITU-R BS.1770](https://www.itu.int/rec/R-REC-BS.1770) and the ffmpeg `ebur128` filter | Integrated loudness, loudness range and true peak measurement |

The finished shorts were built on Remotion 4.0.290, three 0.175, React Three Fiber 9.1.2,
`@react-three/postprocessing` 3.0.4 and `postprocessing` 6.37.2. Shader chunk names such as
`lights_fragment_begin` and `EffectComposer` merging behaviour can change between three.js and
`postprocessing` releases. Check them against the installed versions before you patch shaders.

## Limits

- The look numbers were measured from one set of reference shorts. They describe one style. They are not rules for every cartoon short.
- Render speed, disk use and file sizes were measured on one desktop machine and change with the GPU, the drive and `public/` size.
- The loudness level that platforms apply changes over time. The -14 to -15 LUFS range is a common choice, not a platform rule.
