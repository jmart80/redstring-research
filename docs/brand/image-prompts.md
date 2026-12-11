# Image prompts

Five images, written as prompts for Gemini. Generate the logo first. Then attach the logo you chose as a reference image on the other four prompts so the thread color and pin style match across the set.

| Image | Save as | Size | Used in |
|---|---|---|---|
| Logo mark | `docs/brand/logo.png` | 1024 x 1024 | Dashboard icon, Slack app icon, Report cover |
| README hero | `docs/brand/hero.jpg` | 2576 x 1104 | Top of the README |
| Social preview | `docs/brand/social-preview.jpg` | 1280 x 640 | Repo settings, Social preview |
| How it works | `docs/brand/how-it-works.jpg` | 2576 x 1449 | README, above the stage diagram |
| Cover art | `templates/report/cover-art.jpg` | 1780 x 2304 | The Report's Cover Sheet |

## The look

Every prompt below repeats these rules so each one can be pasted on its own.

- A warm off-white paper background, hex F5F1E8, with a faint paper grain.
- Near-black ink, hex 15171C, for pins, lines, and lettering.
- One accent color only: a red thread, hex D7263D.
- Flat editorial illustration. Clean vector shapes, even line weights, generous empty space.
- No photographs, no 3D rendering, no gradients, no drop shadows beyond a soft contact shadow under a pin.
- No people, no faces, no magnifying glasses, no detective hats, no cork texture, no clutter.

## Logo mark

```
Design a minimal logo mark on a square canvas, 1:1 aspect ratio.

Background: a flat warm off-white, hex F5F1E8, with no texture.

The mark: three small round pushpins seen from directly above, drawn as solid
near-black circles, hex 15171C. They sit at the corners of a loose, slightly
irregular triangle. A single continuous red thread, hex D7263D, runs from the
first pin to the second to the third, wrapping once around each pin, and leaves
the third pin with a short loose tail. The thread has an even weight and slightly
soft, hand-strung curves between pins, so it reads as real string and not as
straight ruler lines.

Composition: the mark is centered and fills about 60 percent of the canvas, with
clear empty margin on all sides. It must stay recognizable when shrunk to a
32 pixel icon, so keep it to these few bold shapes.

Style: flat vector logo, crisp edges, two colors plus the background. No text, no
letters, no border, no gradient, no shadow, no extra decoration.
```

If you want a second option to compare, add this line to the end of the prompt: `Variation: arrange the thread and pins so the overall shape suggests a capital letter R.`

## README hero

```
Create a wide banner illustration, 3:1 aspect ratio, 2400 by 800 pixels.

Background: warm off-white paper, hex F5F1E8, with a very faint paper grain.

Left third: the words "Redstring Research" set in a clean, confident geometric
sans-serif typeface, near-black, hex 15171C, on one line, vertically centered.
Spell it exactly as written: Redstring Research. There is no other text anywhere
in the image.

Right two-thirds: six small round near-black pushpins are spaced across the upper
part of the banner at slightly uneven heights. From each pin a thin red thread,
hex D7263D, runs down and to the right. All six threads converge on a single
seventh pin that holds a plain white sheet of paper near the lower right. The
sheet is blank except for a few faint gray lines suggesting text. The threads have
gentle natural sag and cross each other once or twice.

Style: flat editorial vector illustration, even line weights, lots of empty space,
calm and precise. Only three colors: the off-white background, near-black, and the
red thread. A soft contact shadow under the sheet is fine.

Do not include: people, faces, magnifying glasses, hats, cork board texture,
photographs, 3D effects, gradients, logos of any company, or any text other than
"Redstring Research".
```

## Social preview

```
Create a social sharing card, 2:1 aspect ratio, 1280 by 640 pixels.

Background: warm off-white paper, hex F5F1E8, with a very faint paper grain.

Text, left-aligned in the left half, vertically centered, with a wide margin from
every edge:
Line one, large and bold, near-black, hex 15171C: "Redstring Research"
Line two, smaller and regular weight, same color: "Multi-model deep research with source verification"
Use a clean geometric sans-serif typeface. Spell both lines exactly as written.
There is no other text anywhere in the image.

Right half: six small near-black pushpins arranged in a loose arc. A thin red
thread, hex D7263D, runs from each pin to one central pin holding a small blank
white sheet of paper. The threads have a gentle natural sag.

Keep every important element at least 80 pixels away from all four edges, because
the card is sometimes cropped.

Style: flat editorial vector illustration, even line weights, three colors only.

Do not include: people, faces, magnifying glasses, cork texture, photographs, 3D
effects, gradients, company logos, or any other text.
```

Keep this one under 1 MB.

## How it works

```
Create a wide explanatory illustration with no text, 16:9 aspect ratio, 1920 by
1080 pixels. It reads left to right in four groups, connected by one continuous
red thread, hex D7263D.

Background: warm off-white paper, hex F5F1E8, with a very faint paper grain.

Group one, far left: six small near-black pushpins, hex 15171C, in a vertical
column, each holding a small white note card with faint gray lines on it.

Group two: the red threads from the six cards gather into a tidy grid of about
twelve smaller cards. Two of the small cards overlap exactly, showing duplicates
being merged into one.

Group three: the thread passes through the grid to a second copy of it where most
cards have a small solid near-black check mark in the corner, one card has a small
hollow circle, and one card is crossed out with a single red line and set slightly
apart from the rest.

Group four, far right: the thread ends at one pin holding a single taller white
sheet, a finished report, with faint gray lines and a small red thread loop at its
top corner.

Style: flat editorial vector illustration, even line weights, generous spacing
between the four groups, three colors only.

Do not include: any words, letters, numbers, labels, arrows with text, people,
faces, magnifying glasses, cork texture, photographs, 3D effects, or gradients.
```

## Cover art

```
Create abstract cover artwork for a printed report, portrait orientation, 8.5 by
11 inch proportions, 2550 by 3300 pixels.

Background: warm off-white paper, hex F5F1E8, with a very faint paper grain,
covering the whole page.

The upper two-thirds of the page is completely empty. A title will be printed
there later, so leave it clean.

In the lower third only: a sparse constellation of nine small round near-black
pushpins, hex 15171C, spread across the width of the page at varied heights. One
thin red thread, hex D7263D, travels from pin to pin in a single unbroken path,
wrapping once around each, with gentle natural sag between them. The thread enters
from the left edge of the page and exits off the right edge.

Style: flat, quiet, precise. Even line weights. Three colors only. It should look
like the endpaper of a well-made book.

Do not include: any text, letters, numbers, logos, people, faces, magnifying
glasses, cork texture, photographs, 3D effects, gradients, or borders.
```

## Checking the results

- Read every letter of "Redstring Research" in the hero and the social preview. Regenerate if anything is misspelled or a letter is malformed.
- The red should be the same red in all five. If one drifts toward orange or pink, regenerate it with the logo attached as a reference.
- Shrink the logo to 32 pixels and confirm you can still see three pins and a thread.
- If Gemini returns a different aspect ratio than you asked for, crop to the size in the table.
