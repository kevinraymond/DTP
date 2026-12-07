# Prompt log

All generations used Generative Fill in Adobe Photoshop with Nano Banana Pro.

## Sweater

### 1. Base sweater

Selection: entire canvas.

> Create a flat-lay product photo of a hideous, overcrowded hand-knit ugly holiday sweater on a plain cream backdrop. Body knitted in a tiny gray-and-white checkerboard grid, with one sleeve in a garish rainbow gradient and the other in neon lime with magenta stripes. Clashing orange collar, cuffs and hem.
>
> Center chest: a lumpy brown reindeer face stretched to twice its natural width like a badly resized image, with googly eyes pointing in different directions, one antler longer than the other, and a red pom-pom nose. It is surrounded by a thick fuzzy white halo fringe like a badly cut-out sticker, and boxed in a thin blue rectangle with eight small square handles. Beside it, two smaller identical copies of the same reindeer overlap each other at odd angles.
>
> A dashed black-and-white line of stitches is embroidered directly into the sweater fabric, wandering across the body and looping around empty space, never leaving the garment. A sequined starburst lens flare on one shoulder. A felt patch reading "FINAL_final_v2" in clumsy stitched letters, and a second mismatched patch sewn on crooked.
>
> Every inch of the body is cluttered: tangled silver tinsel, too many jingle bells, mismatched pom-poms, loose hanging threads, visibly crooked and uneven stitching. Nothing is centered, nothing matches. Amateur craft-fair quality.
>
> Bright flat overhead light, straight-down camera. No neck label, no tags, no brand marks, no logos.

Result: I kept the first generation and it shaped the rest of the design. The smeared, cloned reindeer came out amazingly well! The transform box and marching ants also looked good enough for a first try.

### 2. Cursor patch

Selection: a square on an empty area of the body.

> Add a felt applique of a white arrow cursor with a tiny hourglass, sewn on crooked with visible stitches. Keep the gray checkerboard knit around it unchanged.

Result: I tried a few iterations of this to get the knit background as close as possible. This was to just fill in some empty space.

### 3. QR knit restyle

Selection: a square around a placed QR code layer (Level H, 29 x 29 modules), including its quiet zone.

> Transform this into a hand-knit intarsia patch in dark red and cream yarn, sewn onto the sweater with crooked stitches. Keep every square in exactly the same position and size. Keep the three large corner squares solid and the cream border intact.

Result: this came out looking great, the code survived, and it still scans. The model also repainted the knit around the patch, which did not line up with the real sweater, so the edges were trimmed by hand with a layer mask.

### Non-generative work

- Layer mask on the QR restyle layer, cut with a polygonal lasso and finished with a brush
- Hue/Saturation adjustment layer ("garish boost")

## Card

### 1. Pop-up card base

Selection: entire canvas. Reference image 1: my headshot. Reference image 2: the finished sweater.

> Create a photo of an open handmade pop-up greeting card, viewed straight on from the front and slightly above, filling the frame, resting on a plain light wood table. Clean die-cut cardstock construction.
>
> The upright back panel is covered in a gray-and-white checkerboard pattern, with a small paper tab on its top edge handwritten "Background" beside a tiny drawn padlock. In front of it, dark green die-cut cardstock pine trees stand at different depths on folded paper strips. One tree is boxed by a thin blue paper frame with eight small square handles. Two trees carry small paper tabs handwritten "Layer 1" and "Layer 2 copy".
>
> Center, on its own folded strips: the person from reference image 1 as a felt puppet with googly eyes behind round glasses, a short beard and a big smile, wearing the exact sweater from reference image 2, surrounded by a thick fuzzy white fringe like a badly cut-out sticker.
>
> Across the front, a low scalloped white cardstock snowdrift strip hides the supports. Its edge is stitched in alternating black and white dashes.
>
> On the flat base panel, small ink-stamped lettering reads "Have a layered holiday". Soft daylight, gentle shadows between the paper layers. No logos, no brand marks, no other objects on the table.

Result: my likeness and the sweater both carried over on the first generation of this prompt. An earlier composition (a tiered scene on a cluttered craft desk) was rejected before this one.

Note: I seleected the entire canvas in a new image but I wasn't able to use reference images until the default Background layer was unlocked.

### 2. Room and bokeh

Selection: Select Subject, then inverted, so only the room and table were regenerated.

> Change only the blurred room behind the card: late afternoon, with warm out-of-focus string lights glowing softly in the background. Keep the table and the lighting on the card unchanged, seen from the same high camera angle looking down at the table, so the room shows mostly floor and low furniture, very out of focus.

Result: this took a few attempts. The first versions were shot from eye level and did not match the card's perspective. The camera-angle sentence was added to fix that.

### Non-generative work

- Photo Filter adjustment layer (Warming 85, 19% density), masked to the card only
