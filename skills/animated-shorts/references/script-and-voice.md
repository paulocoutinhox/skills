# Script and voice

Read this when you choose the story, write the script, record or generate the voice and prepare the
word times.

## Choose the story

A good story has one absurd-sounding true fact with stakes, a physical cause and effect that can be
drawn, and one everyday comparison that explains it. History, science, money and faith stories work
well. Good examples: soldiers who break a bridge by marching in step, a ruler who saves a country by
storing a fifth of every harvest.

Write the facts first, at the top of `SCRIPT.md`:

- Each fact with its source: a page, an article, a museum object number or a verse.
- Keep a sacred or traditional text apart from independent history, and frame it in the narration as "the story says" or "Genesis says". Never present a coincidence as proof.
- A "not used" list for weak, late or doubtful sources.
- A risk list: paraphrases to check, claims never to make, framing that must stay respectful, and words the voice may mispronounce.

A joke must be a real fact. "Luckily, the river was only two feet deep" works because the depth is in
the sources.

## Beat formula

Write about 3.7 words per second, so 200 to 260 words for 55 to 70 seconds. Sentences average about
13 words, in plain spoken English with contractions, present tense for the story and no jargon
unless the next clause explains it.

| Beat | Job | Length |
| --- | --- | --- |
| Hook | The paradox as a fact in the first sentence, with no setup, 10 to 16 words | 3 to 4 s |
| Setting | Year, place, pride, one named everyman or concrete detail | 4 to 5 s |
| Escalation | Three or four beats, each a little bigger, with doubters, short in-character lines and one exaggeration joke | 15 to 25 s |
| Mystery | One question or "Wait..." | optional |
| Snap | The moment it breaks | 2 to 4 s |
| Deadpan double | "Luckily... / Unluckily..." with the same fact twice | 4 to 5 s |
| Pivot | "You see," then one mechanism through an everyday comparison | 8 to 12 s |
| Consequence | The rule or change it caused | 4 to 6 s |
| Callback twist | A short ironic last line that flips the hook. The video ends on its last word | 4 to 7 s |

Two voices work: story mode in the third person with a named everyman, and "Imagine you're..." in
the second person. Pick one for the whole short.

Never describe what the viewer already sees. Each line gets a literal picture with a prop that
carries the joke. Next to each line, write the visual idea and the sound idea in the script table.

## Worked example

A short about the Broughton Suspension Bridge in Salford, 1831, could run like this:

> Seventy-four soldiers broke an iron bridge without touching a single bolt.
> ...
> Luckily, the river below was only two feet deep.
> Unluckily, the river below was only two feet deep.
> You see, every bridge sways best at one speed.
> Ever pushed a kid on a swing? Small pushes at just the right moment send it higher and higher.
> ...
> Which is why the best marching soldiers on Earth now cross bridges like lost tourists.

The hook states the whole fact. The deadpan double repeats one real fact with two meanings. The
swing explains resonance without a word of physics. The last line flips the marching image.

A failing draft opens with "In 1831, in a town in England, a new bridge was built". It spends four
seconds on setup and the viewer scrolls away before the fact arrives.

Keep script versions with the measured length and the reason each line changed, and keep two or
three alternative hooks for the user to choose from. Get approval before voice work.

## Voice

- Use one narrator with a fast, steady tone: 3.5 to 4.1 words per second, with almost no pauses.
- Use a recorded voice, a voice file the user supplies, or a text-to-speech voice whose terms allow this use. Set the text-to-speech rate about 25 % faster when generating. Never time-stretch the finished file.
- Do not clone a real person's voice without that person's permission.
- Make `words.json` with the start and end of every word, from the text-to-speech tool's word marks or from speech-to-text with word times.
- Listen and fix wrong word times by hand. Every later frame depends on them.
- Measure the real length. If it runs over 70 seconds, cut a line, then regenerate. Do not speed up the finished audio.

## Second language

For a second language, keep the picture and remap shot times to the new voice's word times through the
word-index cues. Add a montage where the new hook runs longer. Burn captions only when the user
asks, from the word times, in blocks of 1 to 3 words.
