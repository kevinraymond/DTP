# Have a layered holiday

My entry for [Deck the Pixels](https://deckthepixels.devpost.com), a holiday design challenge for Nano Banana in Adobe Photoshop.

Concept: knitted Photoshop faux pas. The sweater is a beautiful, bad edit made of yarn. The card is a pop-up, because a pop-up card is made of layers.

If you scanned the patch on the sweater, this is where it was meant to bring you.

| Sweater | Holiday card |
|---|---|
| ![Ugly sweater](sweater.png) | ![Pop-up holiday card](card.png) |

## Key components

**Sweater**

- A reindeer stretched like a badly resized image, with two clone-stamped copies
- A fuzzy white halo, the mark of a bad cut-out
- A transform box with all eight handles still showing
- A marching-ants selection wandering around nothing
- A sequined lens flare
- A patch that reads `FINAL_final_v2`
- A stray arrow cursor with an hourglass
- A knitted QR code that scans

**Card**

- The transparency checkerboard as the back panel
- A layer-name tab on every paper plane: `Background` (locked), `Layer 1`, `Layer 2`, `Layer 2 copy`
- A tree that never had its transform committed
- A snowdrift with a marching-ants edge
- Me, as a felt puppet, with the same badly cut-out halo as the reindeer

## How it was made

Everything was created in Adobe Photoshop with Generative Fill using Nano Banana Pro. The only things brought in from outside were my own headshot (as a reference image) and a QR code I generated myself (as a data layer that Nano Banana then restyled as knitting).

### Sweater

1. Base: Select All on a 2048 px square canvas, Generative Fill, one long prompt written for clashing color, clutter and bad craft.
2. Cursor patch: A square selection on a plain area of the body, with its own generative layer, using a simple prompt to fill in some space.
3. Knitted QR: I placed a Level H, 29 x 29 QR code as a layer, selected a square around it, and had Nano Banana Pro restyle it as a dark red and cream intarsia patch. The restyle repainted the knit around the patch, so I trimmed it by hand with a polygonal lasso and a painted layer mask until the original sweater showed through. I re-tested the scan after each change.
4. Garish boost: A Hue/Saturation adjustment layer over everything.

### Card

1. Base: Select All, Generative Fill with two reference images (my headshot and the finished sweater). Photoshop refused reference images until I unlocked the default Background layer. My first composition was a tiered scene on a cluttered craft desk. I threw it out and re-prompted around a real pop-up mechanism, with a back panel, die-cuts on folded strips, a front strip and a stamped message.
2. Room and lights: Select Subject, invert, and regenerate only the room. The first results were shot from eye level and did not match the card's high camera angle, so I added camera-angle language and iterated a couple times until the perspective agreed.
3. Warm card: a Photo Filter adjustment layer (Warming 85, 19% density) masked to the card only, so the paper picks up the room's warmth without turning yellow.

## Layers

![Layers panels for both files](layers.png)

## Prompts

Every prompt, in full: [PROMPTS.md](PROMPTS.md)

## Notes

- I used Nano Banana Pro for every generation.
- I drafted the prompts and used AI to help refine and build out detail.
- Devpost entry: [Have a Layered Holiday](https://devpost.com/software/have-a-layered-holiday)
