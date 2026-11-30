# Job: design the PLAYON swing trainer (ST-DESIGN)

Version 1, 30 November 2026. Status: **ready to run in ChatGPT.** First job of Stage 2 for the Court Ready range. Replaces the Prime Kit design job (`truth/prime-kit-design.md`).

## Why this job exists

The swing trainer is the hero of the range and the pilot product (`docs/DECISIONS.md`). Every image of it copies one fixed reference. With no samples, we design that reference ourselves (route A). The approved design is frozen as `swing-trainer-concept-v001`. It becomes the reference for all trainer imagery and, later, the brief for a manufacturer.

Until real samples match it, every image made from it carries: *Product concept shown. Final design may vary.* [OWNER TO CONFIRM WORDING]

This job is product only. No people, no court, no movement. The hero shot of a player on the fence comes later, once the design is frozen and the fence clip question is answered.

## What is fixed (from `truth/products.json` products-v002)

- **Handle:** shorter than a gym handle and shaped like a padel grip, with a wrist cord like a padel racket.
- **Swivel joint:** between the handle and the tube, so the tube does not twist through overheads.
- **Three tubes:** light, medium and heavy, colour-coded. They clip on and off. Each has a fabric sleeve.
- **Padded fence clip** and a **door anchor.**
- Monochrome brand: black `#0A0A0A`, white, stone `#E4E1DB`, stone light `#F4F2EE`, graphite `#5C5C5C`. One accent is allowed: kit ember `#D9552F`.
- It must sit with the rest of the kit: graphite mini loop, white card, matte black case.
- No logos, text, numbers or QR codes generated. The logo position on the handle is decided after the owner picks a direction, and placed from the real file.
- **Original design.** Not a copy of any existing swing trainer's handle, shape, name or photos. Claude checks every result for this.

## Working proportions (concept, not specification)

| Part | Working proportions |
| --- | --- |
| Handle | About 13 cm long and as thick as a padel grip, slightly flattened oval section, a flared end cap like a racket butt |
| Wrist cord | A short loop of flat cord from the end cap, like a padel racket's |
| Swivel joint | A small matte metal swivel at the top of the handle, where a racket's throat would start, with a clip for the tube |
| Tubes | Each about 1.2 m long, covered along their length by a woven fabric sleeve, a clip at each end |
| Fence clip | A padded strap or clamp about 10 cm wide that wraps a fence bar, with a ring for the tube clip |
| Door anchor | A flat fabric strap with a foam stopper at one end and a ring at the other |

Typical sizes for this kind of product, used only to keep the images consistent. [HANDLE DIMENSIONS] and [TUBE RESISTANCE LEVELS] come from the manufacturer later.

## Three directions

The main question is how the three tubes are colour-coded while the brand stays monochrome.

| Direction | Handle and grip | Swivel and clips | Tube sleeves (light, medium, heavy) | Fence clip and anchor | Feel |
| --- | --- | --- | --- | --- | --- |
| T1 Tonal | Black handle, black textured grip | Matte black metal | Stone, graphite, black | Black | Quiet and serious. Matches the case. Coding is subtle |
| T2 One spark | Black handle, black textured grip | Matte black metal | Stone, kit ember `#D9552F`, black | Black | The medium tube is the one you use most, so it carries the accent. Clearest coding |
| T3 Racket grip | Graphite handle wrapped in a white overgrip-style wrap | Brushed dark steel | Light grey, graphite, black | Graphite | Closest to a real racket in the hand. Ties to the overgrips in the refill |

## How to run it in ChatGPT

1. Open a **new chat** for each direction, so one direction does not influence the next.
2. Paste that direction's prompt below, exactly as written. Send.
3. When the image appears, download it at full size. Then type `Generate a second version with the same instructions.` and download that too.
4. Save the files into `media/raw/swing-trainer-design/` in the Creative OS folder, named:
   `playon_st-design_T1_a.png`, `playon_st-design_T1_b.png`, and so on for T2 and T3.
5. Tell Claude when the six files are there. Claude reviews them against this page, logs them, checks they do not copy an existing product, and brings you a shortlist.

Six images in total, on the same quality setting as the Prime Kit round. No other prompts, edits or regenerations for now, so we can compare the directions fairly. Cost: nothing extra, on the existing ChatGPT Plus plan.

### Prompt T1: tonal

```text
Create a premium overhead studio product photograph of an original padel stroke
trainer set for a sports brand. Exactly these items, nothing else:
1. A handle about 13 cm long, shaped like a padel racket grip (slightly flattened
   oval, flared end cap like a racket butt), matte black with a fine black
   textured grip. A short flat black wrist cord loops from the end cap.
2. At the top of the handle, a small matte black metal swivel joint with a clip.
3. Three resistance tubes, each about 1.2 m long, fully covered by a woven fabric
   sleeve, a small matte black clip at each end. Sleeve colours: one warm stone
   beige (#E4E1DB), one dark graphite grey (#5C5C5C), one black. The graphite
   tube is clipped to the swivel; the other two are coiled neatly beside it.
4. A padded black fabric fence clip strap about 10 cm wide with a metal ring.
5. A flat black fabric door anchor strap with a black foam stopper at one end.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical, not
gym equipment. An original design, not a copy of any existing product.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

### Prompt T2: one spark

```text
Create a premium overhead studio product photograph of an original padel stroke
trainer set for a sports brand. Exactly these items, nothing else:
1. A handle about 13 cm long, shaped like a padel racket grip (slightly flattened
   oval, flared end cap like a racket butt), matte black with a fine black
   textured grip. A short flat black wrist cord loops from the end cap.
2. At the top of the handle, a small matte black metal swivel joint with a clip.
3. Three resistance tubes, each about 1.2 m long, fully covered by a woven fabric
   sleeve, a small matte black clip at each end. Sleeve colours: one warm stone
   beige (#E4E1DB), one burnt orange (#D9552F), one black. The burnt orange tube
   is clipped to the swivel; the other two are coiled neatly beside it.
4. A padded black fabric fence clip strap about 10 cm wide with a metal ring.
5. A flat black fabric door anchor strap with a black foam stopper at one end.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical, not
gym equipment. An original design, not a copy of any existing product.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

### Prompt T3: racket grip

```text
Create a premium overhead studio product photograph of an original padel stroke
trainer set for a sports brand. Exactly these items, nothing else:
1. A handle about 13 cm long, shaped like a padel racket grip (slightly flattened
   oval, flared end cap like a racket butt), dark graphite grey (#5C5C5C),
   wrapped in a clean white overgrip-style wrap with neat diagonal overlaps.
   A short flat graphite wrist cord loops from the end cap.
2. At the top of the handle, a small brushed dark steel swivel joint with a clip.
3. Three resistance tubes, each about 1.2 m long, fully covered by a woven fabric
   sleeve, a small dark steel clip at each end. Sleeve colours: one light grey,
   one dark graphite grey (#5C5C5C), one black. The graphite tube is clipped to
   the swivel; the other two are coiled neatly beside it.
4. A padded graphite fabric fence clip strap about 10 cm wide with a metal ring.
5. A flat graphite fabric door anchor strap with a foam stopper at one end.
Arrangement: an ordered flat lay with even spacing and correct relative sizes.
Surface: matte warm off-white paper (#F4F2EE).
Light: soft directional daylight from the top left, gentle natural shadows.
Camera: directly overhead, no perspective distortion.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss, generous space around the group. Not clinical, not
gym equipment. An original design, not a copy of any existing product.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

## What Claude checks in each result

- Exactly the five kinds of item: handle with wrist cord, swivel, three sleeved tubes, fence clip, door anchor. Nothing extra.
- The handle reads as a padel grip, not a gym D-handle or a tennis grip.
- Three tubes, each a clearly different colour, all sleeved, each with clips.
- Correct relative sizes, matte materials, no text or logos.
- No resemblance to an existing swing trainer's handle or overall look.
- Whether it sits well with the graphite mini loop and white card already chosen.

## After round 1

1. The owner picks one direction and one master image. Claude records it in `docs/DECISIONS.md` and in the `design` field for the swing trainer in `truth/products.json` (status `proposed`: a design choice, not a confirmed fact).
2. Claude tests the logo position on the handle from the real file and brings it for a yes.
3. Round 2: standard views of the chosen design, written once the master is picked. Planned views: hero three-quarter; handle close-up with the wrist cord; swivel and clip detail; the three tubes side by side; fence clip on a plain mesh panel (product only); door anchor; scale beside a plain unbranded padel racket.
4. The owner approves the set. It is saved to `media/approved/references/swing-trainer/` and frozen as `swing-trainer-concept-v001`.

## Then the rest of the kit

Once the trainer is frozen, the same steps run for the case, the court towel, the double ball and the routine card, with the graphite mini loop and white card carried over from the Prime Kit D3 design. That gives the Court Ready Kit flat lay by moment.
