# Job: design the Prime Kit (PK-DESIGN)

Version 2, 30 November 2026. Status: **ready to run in ChatGPT.** First job of Stage 2.

## Why this job exists

Every product image copies one fixed reference. With no samples, we design that reference ourselves (route A in `docs/DECISIONS.md`). The approved design is frozen as `prime-kit-concept-v001`. It becomes the reference for all Prime Kit imagery and, later, the brief for suppliers.

Until real samples match it, every image made from it carries: *Product concept shown. Final design may vary.*

## What is fixed (from `truth/products.json`)

- Exactly four items: a fabric mini-loop, a light long-loop band, a drawstring pouch, a routine card.
- Premium, practical, plain. Monochrome brand: black `#0A0A0A`, white, stone `#E4E1DB`, stone light `#F4F2EE`, graphite `#5C5C5C`.
- No logos, text or QR codes generated. The logo is placed afterwards from the real file to test position and size.
- Background is stone light `#F4F2EE`, the same as the website's product cards, so the images can be used there too.

## Working proportions (concept, not specification)

| Item | Working proportions |
| --- | --- |
| Fabric mini-loop | Flat loop about 8 cm wide, about 33 cm long laid flat; woven fabric with a fine texture |
| Long-loop band | Continuous loop about 2 m long, about 1.5 cm wide, matte rubber |
| Pouch | About 20 x 25 cm, soft drawstring, holds both bands and the card |
| Routine card | About 10 x 15 cm, rounded corners, matte |

Typical sizes for this kind of product, used only to keep the images consistent. Real dimensions come from the supplier later.

## Three directions

| Direction | Mini-loop | Long band | Pouch | Card | Feel |
| --- | --- | --- | --- | --- | --- |
| D1 All black | Black | Black | Black cotton twill | White | Serious, technical |
| D2 Stone and black | Stone | Black | Stone cotton twill | Black | Warm, calm, tone on tone, closest to the website |
| D3 Graphite with a spark | Graphite | Graphite | Stone cotton twill, kit ember `#D9552F` cord toggle | White | Monochrome with one small accent |

## How to run it in ChatGPT

1. Open a **new chat** for each direction (so one direction does not influence the next).
2. Paste that direction's prompt below, exactly as written. Send.
3. When the image appears, download it at full size. Then ask for one more: type `Generate a second version with the same instructions.` and download that too.
4. Save the files into `media/raw/prime-kit-design/` in the Creative OS folder, named:
   `playon_pk-design_D1_a.png`, `playon_pk-design_D1_b.png`, and so on for D2 and D3.
5. Tell Claude when the six files are there. Claude reviews them, logs them, places the real wordmark on the best ones, and brings you a shortlist.

Six images in total. No other prompts, edits or regenerations for now, so we can compare the directions fairly.

### Prompt D1: all black

```text
Create a premium overhead studio product photograph for a sports brand.
Exactly four items, nothing else:
1. A flat fabric resistance mini-loop band, about 8 cm wide and 33 cm long laid
   flat, woven fabric with a fine texture, in black.
2. A light latex long-loop resistance band, about 1.5 cm wide, coiled neatly,
   matte finish, in black.
3. A soft drawstring pouch about 20 x 25 cm in black cotton twill, with a
   matching black cord, slightly open.
4. A blank rectangular card about 10 x 15 cm with rounded corners, matte, in
   white, with nothing printed on it.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos, QR codes or labels anywhere. No other objects.
```

### Prompt D2: stone and black

```text
Create a premium overhead studio product photograph for a sports brand.
Exactly four items, nothing else:
1. A flat fabric resistance mini-loop band, about 8 cm wide and 33 cm long laid
   flat, woven fabric with a fine texture, in warm stone beige (#E4E1DB).
2. A light latex long-loop resistance band, about 1.5 cm wide, coiled neatly,
   matte finish, in black.
3. A soft drawstring pouch about 20 x 25 cm in warm stone beige cotton twill
   (#E4E1DB), with a matching stone cord, slightly open.
4. A blank rectangular card about 10 x 15 cm with rounded corners, matte, in
   black, with nothing printed on it.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE), slightly lighter than the stone
items so they read as tone on tone.
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos, QR codes or labels anywhere. No other objects.
```

### Prompt D3: graphite with a spark

```text
Create a premium overhead studio product photograph for a sports brand.
Exactly four items, nothing else:
1. A flat fabric resistance mini-loop band, about 8 cm wide and 33 cm long laid
   flat, woven fabric with a fine texture, in dark graphite grey (#5C5C5C).
2. A light latex long-loop resistance band, about 1.5 cm wide, coiled neatly,
   matte finish, in dark graphite grey (#5C5C5C).
3. A soft drawstring pouch about 20 x 25 cm in warm stone beige cotton twill
   (#E4E1DB), with a stone cord ending in one small burnt orange (#D9552F) cord
   toggle, slightly open.
4. A blank rectangular card about 10 x 15 cm with rounded corners, matte, in
   white, with nothing printed on it.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos, QR codes or labels anywhere. No other objects.
```

## After the owner picks a direction

1. Make the standard views of the chosen design, using the chosen image as the reference: each item on its own (front, three-quarter), a material close-up of the mini-loop, the pouch closed, and the kit beside a padel racket for scale.
2. Owner approves the set. It is saved to `media/approved/references/prime-kit/` and frozen as `prime-kit-concept-v001`.
3. `truth/products.json` is updated with the chosen colours and materials, status `proposed` (a design choice, not a confirmed product fact).

## Results

| Asset ID | Tool and model | Direction | File | Notes | Status |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
