# Job: design the Prime Kit (PK-DESIGN)

Version 2, 30 November 2026. Status: **replaced, kept as a record. Do not run.** The Prime Kit left the range on 30 November 2026 (`docs/DECISIONS.md`, Court Ready range). The graphite mini loop and white matte card from D3 carry over to the Court Ready Kit; the pouch, toggle and long band do not. The new first job is `truth/swing-trainer-design.md`. Round 2 below was never run.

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

## Round 1 result (30 November 2026)

Six images made in ChatGPT Images 2.6, logged in `log/assets.csv` as `PKD-D1-a` to `PKD-D3-b`. **The owner chose D3.** Master image: `PKD-D3-a` (`media/raw/prime-kit-design/playon_pk-design_D3_a.png`).

**Logo rule:** the wordmark sits centred horizontally and vertically on each item: white on the graphite mini-loop, black on the pouch body, black on the card. See `media/working/prime-kit-design/playon_pk-design_D3_a_logo-test_v003.png`. Logos are always placed afterwards from `truth/logos`, never generated.

Fixes for round 2: make the long band read as a long 2 m loop (it looked short); keep one cord with one toggle on the pouch.

## Round 2: standard views of D3

These seven views, once approved, are frozen as `prime-kit-concept-v001` and attached to every later image that shows the Prime Kit.

### How to run it in ChatGPT

1. Open **one new chat** for all seven views, so ChatGPT keeps the design in mind.
2. First message: attach `playon_pk-design_D3_a.png` (the clean master, without logos) and paste:

   ```text
   This image is the approved design for a product kit. In this chat I will ask
   for several product photographs of it. Every time, match this design exactly:
   the same colours, materials, weave, cord, single orange toggle and proportions.
   Never add text, letters, logos or labels. Reply "Ready" and wait.
   ```

3. Then send each view prompt below, one at a time. Download each result at full size.
4. Only regenerate a view if it is clearly wrong (wrong item, wrong colour, extra objects). At most two tries per view.
5. Save as `playon_pk-views_V1.png` to `V7` in `media/raw/prime-kit-views/` (Claude creates the folder), and tell Claude. Claude reviews them, places the centred logos and brings the set for approval.

Same quality setting as round 1.

### V1: hero (main shop image)

```text
View 1. A premium three-quarter studio product photograph of the whole kit,
camera at about 45 degrees. The pouch stands upright, slightly open, with the
graphite mini-loop and the coiled long band resting in front of it and the white
card leaning against it. Seamless matte warm off-white background (#F4F2EE).
Soft directional daylight from the left, gentle natural shadows. Calm, restrained,
generous space around the group. 1:1. No text, logos or labels.
```

### V2: mini-loop, flat

```text
View 2. The graphite fabric mini-loop on its own, lying flat, shot from directly
overhead, centred, filling about two thirds of the frame width. Same background
and light. Show the woven texture and the edges clearly. 1:1. No text or logos.
```

### V3: mini-loop, standing loop

```text
View 3. The graphite fabric mini-loop on its own, standing on its edge as an open
loop, three-quarter view at table height, so its width, thickness and loop shape
are clear. Same background and light. 1:1. No text or logos.
```

### V4: mini-loop, material close-up

```text
View 4. A close-up macro photograph of the graphite mini-loop's woven fabric and
its finished edge, filling the frame, raking side light to show the weave and the
fine grip texture. 1:1. No text or logos.
```

### V5: long band

```text
View 5. The graphite latex long-loop band on its own, shot from directly overhead,
laid out in two long, loose, relaxed loops so it clearly reads as one continuous
band about 2 metres long and 1.5 cm wide. Matte finish. Same background and light.
1:1. No text or logos.
```

### V6: pouch, closed

```text
View 6. The stone cotton twill pouch on its own, closed and drawn tight, standing
upright, front view at table height. One stone cord with the single burnt orange
toggle clearly visible. The front panel is smooth and plain, with clear space in
the centre. Same background and light. 1:1. No text or logos.
```

### V7: scale

```text
View 7. The whole kit laid out flat as in the approved design, shot from directly
overhead, beside a plain unbranded padel racket (solid face with holes, no
strings, no text) for scale. Same background and light. 1:1. No text or logos.
```

### After round 2

1. Claude places the logo, centred, on every view where the item faces the camera (V1, V2, V3, V6, V7), from the real file.
2. The owner approves the set. Clean and logo versions are saved to `media/approved/references/prime-kit/` and frozen as `prime-kit-concept-v001`.
3. `truth/products.json` design status stays `proposed`: a design choice, not a confirmed product fact.

Full results are in `log/assets.csv`.
