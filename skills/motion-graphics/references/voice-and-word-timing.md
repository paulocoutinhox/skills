# Voice and word timing

Read this when you write the script, make the voice and align the words.

## Script

Write 12 to 18 short lines, one beat each, at about 2.5 spoken words per second:

- A hook first, such as "Nobody tells you how this company was born."
- The story in order, with real names, dates and numbers.
- A thesis line near the end, such as "Sometimes, walking away is the start."
- A one-line call to action.

Keep two forms of each line in a `script.json`:

```json
{ "voice": "am_michael", "speed": 1.08, "gap": 0.18, "lead": 0.12, "lines": [["Founded in 2021", "Founded in twenty_twenty-one"], ["Nikola Tesla arrived", "Nikola Tess-lah arrived"]] }
```

- Each line is a `[shown, spoken]` pair. The shown form appears on screen. The spoken form is what the voice reads.
- Replace each `_` with a space before you send the spoken form to the voice or the aligner.
- An underscore joins spoken words that make one shown word, so both forms have the same number of space-separated words. A shown word then maps to its spoken group by position.
- Spell numbers and hard names in the spoken form only.
- Write acronyms plain, such as `AI`, `GPT-3` or `NASA`. Never write `A.I.`: many voices read the dots as sentence ends and leave a half-second hole.

## Voice

| Source | How |
| --- | --- |
| Local text-to-speech | Kokoro-82M, Apache-2.0, run locally. English voices such as `am_michael` at speed about 1.08. Brazilian Portuguese uses language code `p` with voices such as `pf_dora` or `pm_alex`, and its quality is thinner than English, so test it by ear |
| The user's recording | Cut the flubs, then normalise the voice to -16 LUFS, true peak -1.5 dBTP, 48 kHz stereo, before the mix brings the whole film to -15 LUFS |
| A cloud voice | Only when its terms allow this use. A free unofficial client of a browser read-aloud service has no published terms for this use, so treat it as a draft voice unless the user accepts that |

Put a 0.12 s lead silence before the first line, 0.18 s between lines and 0.12 s more after a full
stop. Trim each line at a low threshold, keeping about 10 ms before and 50 ms after. Never speed up
the finished voice. Cut a line instead.

## Forced alignment

Align the known spoken text to the voice. Do not guess word times from a transcript of a different
take.

- **WhisperX:** Skip its transcription. Build one segment per line, `{"start": s, "end": e, "text": spoken}`, from the line windows you placed in the voice file. Load the model with `whisperx.load_align_model(language_code=lang, device=device)` and call `whisperx.align(segments, model_a, metadata, audio, device)`. Portuguese uses a wav2vec2 Portuguese model. Words with characters the model does not know, such as digits, come back without a start, so spell them out.
- **Forced alignment in torchaudio** (`MMS_FA` and `forced_align`): do not use it. Its tutorial marks these APIs as deprecated in 2.8 and planned for removal in 2.9. Use WhisperX instead.
- **Voice word marks:** Some text-to-speech tools return word boundaries. Use them when present, and check them by ear.

Align one line at a time inside a window padded by 0.08 s. Normalise the text the way the model
expects: keep only its own set of letters, spell numbers out, turn hyphens into spaces and drop other
characters. A shown word takes its start from its first spoken part and its end from its last. A
shown word with nothing spoken, such as a symbol, starts at the previous word's end and lasts 0.15 s.

Save `words.json` as a list of `{i, text, line, start, end}` in shown-word order. Every scene and
device reads from it.

## Checks

- Listen to the whole voice once.
- Look for suspicious durations: an acronym longer than about 0.4 s, or a gap over 0.3 s after it, usually means a misreading.
- After the final render, transcribe the final audio and compare it with the script so no spoken word is missing or hidden.
