# Sourcing and rights

Read this when you gather photos, footage, pages, logos and documents, and when you check facts.

## Log every source

Log every file in the material table of the [film plan](../assets/film-plan.md) with its origin URL,
author, licence and the line that uses it, and build `SOURCES.md` in the project from that table. Show
the sources table and any rights questions to the user before the final render. Credit images that
require it on the end card or in the description.

Use only material that is public domain, under an open licence that allows this use, owned by the
user, or that the user decides they may use. Quoting a real page or showing a news photo can depend on
fair use or a quotation exception in the user's country. That is the user's legal decision. Flag it,
do not assume it.

## Where to find material

| Need | Where | How |
| --- | --- | --- |
| Photos of a person | Wikimedia Commons, with the licence from the file's metadata. Government and event photos are often public domain or CC BY | Query `action=query&generator=search&gsrnamespace=6&gsrsearch=<name>&prop=imageinfo&iiprop=url\|size\|extmetadata&iiurlwidth=2600&format=json` with a descriptive User-Agent, as Wikimedia asks. Read `LicenseShortName`, `Artist`, `AttributionRequired` and `LicenseUrl`. Use the original when it is smaller than 2600 px and never upscale past 1.5x |
| People with no free photo | The subject's own official video, only when the user accepts the rights position | Download at 1080p, make a contact sheet at one frame every 15 s, find each person by their name caption, grab one clean frame |
| Moving people | Real footage of interviews, keynotes or the subject's own films, under the same rights rule | Cut out as video, see below |
| Real pages and papers | The live page | Capture it with a headless browser and save the box of each phrase you will highlight |
| Logos | Official press kits or Wikimedia Commons SVG files | Keep their colours and proportions, never imply endorsement |
| Documents for puns | Public-domain scans from archives such as the Library of Congress or NASA | Grade with the warm look |
| One small real clip | The same footage source | 3 to 4 seconds, graded black-and-white, in a small window on black |
| Music | The user's own licensed track | No track means voice and effects only |
| Effects | Code-made sounds or a licensed library | Soft only |

## Cut-outs

1. Crop one person per image first.
2. Remove the background, for example with `npx hyperframes remove-background in.jpg -o out.png --quality balanced`.
3. Crop away tables and objects at the bottom, and fade the bottom 10 to 12 % of the alpha (the transparency channel) so the body rises out of a card with no hard line.
4. Crop to the visible area and keep the height at about 1600 to 1700 px.
5. Make a contact sheet of every cut-out and look at it for halos, missing hair and leftover background.

## Moving cut-outs

1. Cut one person at full height from the footage and scale to about 1000 px tall at 30 fps.
2. Remove the background on the colour video first, because matting, the work of separating a person from the background, works better on colour. For example `npx hyperframes remove-background person.mp4 -o person-cut.webm`, which writes VP9 with alpha.
3. Then grade it: saturation 0, contrast about 1.16, gamma about 0.96.
4. When you encode WebM with alpha yourself, use `ffmpeg -i cut.mov -c:v libvpx-vp9 -pix_fmt yuva420p -auto-alt-ref 0 -b:v 0 -crf 30 -g 30 -an out.webm`.
5. FFmpeg's built-in VP9 decoder drops alpha, so put `-c:v libvpx-vp9` before `-i` when you inspect the result.
6. When the scene is longer than the clip, play it forward then backward: `-filter_complex "[0:v]reverse[r];[0:v][r]concat=n=2:v=1"`.
7. In the page, fade the bottom of the cut-out with a mask from about 70 % to 90 % of its height.

## Page capture

- Use a 1280x1600 view at device scale 2 and let the page settle for a few seconds.
- Hide cookie and consent banners with CSS.
- Scroll to the phrase when needed.
- Find each phrase in the page text and save its boxes in image pixels, so the highlighter lands on the exact words.
- In the film, rotate the page plane about the focus word. Put a blurred copy under a sharp copy masked by an ellipse for shallow focus, and add a vignette.

## Fact-checking

Check every claim against two sources: a general reference and a primary source, such as the
company's own page, the paper or a major outlet. When sources disagree, for example on the number of
co-founders, write a line that is true either way, such as "a handful of colleagues followed them".
Hedge what is unconfirmed, such as "many believe it was named after...". Never invent a quote. Show a
real quote only with its source.
