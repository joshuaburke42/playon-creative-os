# Job: design the Prime Kit (PK-DESIGN)

Version 1, 30 November 2026. Status: **ready to run once the image tools are approved.** First job of Stage 2, and the first half of the tool bake-off.

## Why this job exists

Every product image copies one fixed reference. With no samples, we design that reference ourselves (route A in `docs/DECISIONS.md`). The approved design is frozen as `prime-kit-concept-v001`. It becomes the reference for all Prime Kit imagery and, later, the brief for suppliers.

Until real samples match it, every image made from it carries: *Product concept shown. Final design may vary.*

## What is fixed (from `truth/products.json`)

- Exactly four items: a fabric mini-loop, a light long-loop band, a drawstring pouch, a routine card.
- Premium, practical, plain. Monochrome brand: black `#0A0A0A`, white, stone `#E4E1DB`, graphite `#5C5C5C`.
- No logos, text or QR codes generated. The logo is placed afterwards from the real file to test position and size.

## What we are deciding (concept proportions, not specifications)

| Item | Working proportions for the concept | Decide |
| --- | --- | --- |
| Fabric mini-loop | Flat loop about 8 cm wide, about 33 cm long laid flat; woven fabric with a subtle grip texture inside | Colour, weave texture, edge finish |
| Long-loop band | Continuous loop about 2 m long, about 1.5 cm wide, matte rubber | Colour, matte or satin finish |
| Pouch | About 20 x 25 cm, soft drawstring, holds both bands and the card | Material (cotton twill, nylon, recycled polyester), colour, cord and toggle |
| Routine card | About 10 x 15 cm, rounded corners, matte wipe-clean finish | Colour; card artwork is designed later |
| Logo | Placed in post | Where it sits on each item (woven label, print, emboss) and size |

These sizes are typical for this kind of product and only keep the images consistent. Real dimensions come from the supplier and replace them.

## Three directions to generate

| Direction | Mini-loop | Long band | Pouch | Card | Feel |
| --- | --- | --- | --- | --- | --- |
| D1 All black | Black | Black | Black cotton twill | White | Serious, technical |
| D2 Stone and black | Stone | Black | Stone cotton twill | Black | Warm, calm, closest to the website |
| D3 Graphite with a spark | Graphite | Graphite | Stone cotton twill, kit ember `#D9552F` cord toggle | White | Monochrome with one small accent |

## Prompt (run once per direction, in each of the two tools)

```text
Create a premium overhead studio product photograph for a sports brand.
Exactly four items, nothing else:
1. A flat fabric resistance mini-loop band, about 8 cm wide, woven fabric with a
   fine texture, in {{miniloop_colour}}.
2. A light latex long-loop resistance band, about 1.5 cm wide, coiled neatly,
   matte finish, in {{band_colour}}.
3. A soft drawstring pouch about 20 x 25 cm in {{pouch_material_and_colour}},
   {{cord_detail}}, slightly open.
4. A blank rectangular card about 10 x 15 cm with rounded corners, matte, in
   {{card_colour}}, with nothing printed on it.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm stone-coloured paper (#E4E1DB).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos, QR codes or labels anywhere. No other objects.
```

## Steps

1. Run D1, D2 and D3 in tool A and tool B: two candidates each, 12 images in all. Log each one.
2. Claude places the real wordmark on the best few in post, to show logo position and size.
3. The owner picks one direction and the best image of it.
4. Make the standard views of the chosen design, using the chosen image as the reference: each item on its own (front, three-quarter), a material close-up of the mini-loop, the pouch closed, and the kit beside a padel racket for scale.
5. Owner approves the set. It is saved to `media/approved/references/prime-kit/` and frozen as `prime-kit-concept-v001`. `truth/products.json` is updated with the chosen colours and materials, status `proposed` (a design choice, not a confirmed product fact).

## Results

| Asset ID | Tool and model | Direction | File | Notes | Status |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
