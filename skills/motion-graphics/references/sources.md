# Sources and limits

Checked: **2026-12-04**. Scope: narrated editorial motion-graphics stories in 9:16 and 16:9, built as
HTML pages with a GSAP timeline and rendered locally with HyperFrames.

## Basis

The devices, numbers and targets were measured frame by frame on four published editorial
motion-graphics shorts and on an approved 49-second story film made with this method. They are this
style's defaults, not platform rules. This package bundles no code, fonts, textures, sound files or
third-party frames.

| Subject | Where to find it |
| --- | --- |
| Style rules, workflow, motion targets, hard rules | Entrypoint |
| Words, schedule, worlds, arrivals, objects, camera, transitions, details, patterns | [Devices](devices.md) |
| Colour, type tiers, extrusion, layout, photo looks | [Look and type](look-and-type.md) |
| Script format, voice, alignment | [Voice and word timing](voice-and-word-timing.md) |
| Licences, cut-outs, page capture, fact-checking | [Sourcing and rights](sourcing-and-rights.md) |
| Cues, bed, mix | [Sound](sound.md) |
| Page contract, seek-safe rules, render, motion metrics | [Render and checks](render-and-checks.md) |

## Technical sources

| Source | What it supports here |
| --- | --- |
| [HyperFrames repository](https://github.com/heygen-com/hyperframes) and [CLI documentation](https://hyperframes.heygen.com/packages/cli) | Page contract, `window.__timelines`, `check`, `snapshot`, `render` quality presets and `remove-background`. The npm registry showed version 0.10.15 with Node 22.19 or newer and the Apache-2.0 licence |
| [GSAP standard licence](https://gsap.com/standard-license/) | Free commercial use, with the restriction on no-code visual animation builders |
| [Kokoro-82M model card](https://huggingface.co/hexgrad/Kokoro-82M) | Apache-2.0, language codes including `p` for Brazilian Portuguese, the warning that non-English quality may be thin |
| [WhisperX](https://github.com/m-bain/whisperX) | Functions `load_align_model` and `align` on known segments, CPU mode, BSD-2-Clause |
| [The torchaudio forced alignment tutorial](https://docs.pytorch.org/audio/stable/tutorials/forced_alignment_for_multilingual_data_tutorial.html) | The APIs `MMS_FA` and `forced_align`, marked deprecated in 2.8 and planned for removal in 2.9, so this package does not use them |
| [The edge-tts repository](https://github.com/rany2/edge-tts) | An independent client of a browser read-aloud service with no published terms for this use |
| [Wikimedia Commons API](https://commons.wikimedia.org/w/api.php) | Search and image metadata with licences |

## Limits

- The look values describe one editorial style learned from the four measured shorts. They are starting points, not rules for every motion-graphics film.
- The motion targets come from the measured shorts and the approved film. They catch a static edit. They do not prove an edit is good.
- Rights to photos, footage, pages and logos depend on the material and the user's country. This skill logs them and flags questions. It does not give legal advice.
- HyperFrames is young and changes fast. Check `npx hyperframes --help` for the installed version before relying on a flag.
