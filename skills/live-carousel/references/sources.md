# Sources and limits

Checked: **2026-12-04**. Scope: Instagram carousels whose slides are short looping videos built as
HTML pages with a GSAP timeline, scored in code and rendered locally with HyperFrames.

## Basis

The three rules, the slide grammar, the loop and continuity rules, the score and the pitfalls are
this method's defaults, measured on a finished six-slide live carousel. They are not platform rules.
This package bundles no theme, fonts, GSAP copy, scripts or example media.

| Subject | Where to find it |
| --- | --- |
| Rules, slide grammar, loop, workflow, deliverables | Entrypoint |
| Page frame, theme, type, helpers, ball, photo mode, slide timelines | [Motion and layout](motion-and-layout.md) |
| Grid, song, effects, seamless audio loop, levels | [Sound](sound.md) |

## Technical sources

| Source | What it supports here |
| --- | --- |
| [HyperFrames repository](https://github.com/heygen-com/hyperframes) and [CLI documentation](https://hyperframes.heygen.com/packages/cli) | Page contract, `window.__timelines`, `snapshot --at`, `render --fps -q` and `remove-background`. The npm registry showed version 0.10.15, Node 22.19 or newer, Apache-2.0 |
| [GSAP standard licence](https://gsap.com/standard-license/) | Free commercial use, with the restriction on no-code visual animation builders |
| [Instagram content publishing](https://developers.facebook.com/docs/instagram-platform/content-publishing/) | Carousels of up to 20 images, videos or a mix, `media_type=CAROUSEL` with video children, a professional account, and carousel items cropped to the first item's ratio |
| [Instagram creators blog on text tools](https://creators.instagram.com/blog/new-text-tools-to-help-you-personalize-your-content) | The app raised the carousel limit to 20 photos and videos |
| [Meta newsroom on music in carousels](https://about.fb.com/news/2023/08/music-and-collabs-on-instagram/) | Music can be added to photo carousels in the app |

## Limits

- The 4-second slide, 120 bpm grid and default theme are this method's defaults, not platform rules.
- Before a time-critical post, check in the Instagram app the current video length per item and the alt text and label settings.
