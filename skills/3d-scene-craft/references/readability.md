# Readability

This reference covers how a demo, sample or test scene explains its idea. A scene that looks good but does not show its idea is weak, and the review rejects it the same way it rejects a defect.

## One idea per scene

Write the idea as one sentence in the brief, then cut everything that does not serve it. A scene about morph targets shows a face that changes expression. It does not also show a physics test, a day cycle and a menu. Supporting objects stay simple and quiet, so the subject owns the attention.

When a feature has several parts, such as the three kinds of joints of a physics engine, show them side by side with the same camera, the same light and one label each, or make one scene per part.

## The three-second test

A viewer gives a new scene about three seconds before deciding what it is about. Write down what they must notice in that time and design for it.

- The subject is the brightest, most contrasted or most saturated element, or the only one that moves.
- The camera already frames the subject. The viewer never searches.
- A title or a short caption names the idea in a few words, such as "Additive clip: wave over walk".
- The first state change happens within the first seconds, so a still first frame never reads as broken.

Test it on one capture: show it to yourself after looking away, or describe it in one sentence without reading the brief. When the sentence does not match the brief, the scene is weak.

## Labels and legends

Words and marks tell the viewer what the shapes mean.

- Put a label next to each thing that has a name or a value, with a thin leader line to it when the label cannot sit right beside it. Keep labels short: a name and, when useful, one value with its unit, such as "Cable 8.0 m".
- Draw labels in screen space so they keep their size and face the camera, and keep them inside the safe area.
- Keep text at a readable size on the smallest target: about 12 to 14 points or more on a phone. Keep the contrast of text against its background at 4.5 to 1 or more, the level that the Web Content Accessibility Guidelines require for normal text, by using a solid or blurred plate behind the text.
- Add a legend for every color code, every icon and every line style. A legend sits in a fixed corner, apart from the subject, with the same symbols the scene uses.
- Never rely on color alone. Pair each color with a label, a shape or a pattern.
- Avoid labels that overlap each other or the subject. When there are many, label the important few and let the others appear on focus or on hover.

## Visible state changes

A test or a demo usually shows that something changes: a node gets a tag, a query finds results, a body falls asleep, a light turns on. The change must be visible in the frame.

- Show the state with the object itself: a color change, an outline, a glow, a scale pulse or an icon above it. Show the value as a label that updates.
- Show results where they happen. A query that finds nodes highlights those nodes and dims the rest, and a counter says how many.
- Show the cause and the effect in the same frame. A button press, a trigger volume or a timer that causes the change must be visible when it fires.
- Keep the change long enough to see. A flash of one frame is invisible. Hold a new state for at least half a second before it changes again.

## Before and after splits

When the idea is a difference, show both sides at once.

- A split screen or two copies side by side, with the same camera angle, the same light and labels "Before" and "After", or "Off" and "On".
- A slider that wipes between the two versions, or a toggle that switches on a fixed schedule, with a label that names the active side.
- Identical framing on both sides. A difference in camera or exposure makes the viewer compare the wrong thing.

A test that proves a fix, such as a shadow without acne or a joint that no longer stretches, shows the problem and the solution next to each other.

## Color coding

Use one meaning per color across the whole project or test suite, such as accent for the subject, green for passed or active, amber for waiting and red for failed. Keep the code in the legend of every scene that uses it. Keep backgrounds and supporting objects in neutral or base hues, so coded colors stay readable.

## Motion that reads

Motion draws the eye. Use it for the subject and for state changes, and keep the rest still. The timing rules live in [animation and rigging](animation-and-rigging.md).

## Readability checklist

- [ ] The brief names one idea, and the scene shows only that idea and what supports it.
- [ ] One capture lets a viewer say the three-second message.
- [ ] Every named thing has a label, every code has a legend, and no meaning depends on color alone.
- [ ] Text is large enough on the smallest target and has a contrast of 4.5 to 1 or more.
- [ ] Every state change is visible, lasts long enough and shows its cause.
- [ ] Differences are shown side by side with the same camera and light.
