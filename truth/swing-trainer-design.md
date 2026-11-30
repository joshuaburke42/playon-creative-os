# Job: design the PLAYON swing trainer (ST-DESIGN)

Version 2, 30 November 2026. Status: **round 2 (the handle) ready to run in ChatGPT.** First job of Stage 2 for the Court Ready range. Replaces the Prime Kit design job (`truth/prime-kit-design.md`). Version 1, with the round 1 prompts, is in git history (commit `c0164e2`).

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
- No logos, text, numbers or QR codes generated. The logo position on the handle is decided after the owner picks a design, and placed from the real file.
- **Original design.** Checked against `truth/competitors.md` every round. Nothing on its "Do not copy" list may appear.

## Round 1 result (30 November 2026)

Three images, one per direction (T1 Tonal, T2 One spark, T3 Racket grip), logged as `STD-T1-a` to `STD-T3-a`. **None chosen.** The owner was not impressed, and Claude agreed:

- **Nothing said padel.** All three handles were round cylinders with a flared end. T1 read as a bike grip, T2 as a skipping rope handle. Only T3's white wrap hinted at a racket.
- **The tubes read as climbing rope:** thick, even and solid, with no sense of stretch.
- **The fence clip read as a gym ankle strap**, because there was no fence in the shot.
- **The prompt was at fault:** a flat lay of six parts at equal weight left the handle, the one thing that needed designing, about a tenth of the frame.

**Kept from round 1:** T2's colour coding (stone, kit ember, black) is the starting point for the tubes. The matte, on-palette look was right.

**Learned from The Force Grip** (`truth/competitors.md`): a real racket handle is bevelled, with eight flat sides. That is what makes a handle read as a racket grip at a glance. It is common to every racket, so it is not copying.

## Round 2: the handle on its own

The shape is now fixed. Only the finish changes between the three options.

**Shape, all three:** a padel-length grip, about 13 cm, with a **bevelled eight-sided section** like a real padel racket handle. A slightly flared **butt cap** at the bottom, with the **wrist cord coming out of the butt cap**, as on a padel racket. At the top, a short tapered **throat collar**, as if the racket had been cut off just above the grip, carrying the **swivel joint** and the clip for a tube.

| Option | Grip finish | Butt cap, collar and swivel | Feel |
| --- | --- | --- | --- |
| H1 Black overgrip | Matte black overgrip wrap, neat diagonal overlaps | Matte black | Serious. Ties to the black overgrips in the refill. Matches the case |
| H2 Stone overgrip | Stone overgrip wrap (`#E4E1DB`), neat diagonal overlaps | Matte black | Closest to a fresh racket grip. The brand's warm neutral |
| H3 Moulded graphite | No wrap. Smooth matte graphite moulded grip with crisp bevel edges | Matte black | Clean, product-design feel. Must stay plain: no texture pattern, no markings |

### Optional, and recommended: your own racket as a shape reference

Take a phone photo of your own padel racket's handle on a plain surface, side on, in good light. Attach it to the first message in each chat and add the line given below. It pulls ChatGPT towards a real padel grip and away from gym handles. It is used only for size, shape and bevels: never its logo, text or colours. Save the photo in `media/raw/swing-trainer-design/` as `playon_st-design_racket-ref.jpg` so it is on record.

### How to run it in ChatGPT

1. Open a **new chat** for each option.
2. If you have the racket photo, attach it and paste this line first, on its own at the top of the prompt:

   ```text
   The attached photo is a padel racket handle. Use it only as a reference for the size, proportions and eight-sided bevelled shape of a padel grip. Do not copy any logo, text, colour or pattern from it.
   ```

3. Paste the option's prompt below and send. Download the image at full size.
4. Type `Generate a second version with the same instructions.` and download that too. **Two images per option**, six in total.
5. Save them into `media/raw/swing-trainer-design/` named `playon_st-design_H1_a.png`, `playon_st-design_H1_b.png`, and so on for H2 and H3.
6. Tell Claude when they are there. Claude checks each one against this page and `truth/competitors.md`, logs them and brings you a shortlist.

Same quality setting as round 1. Cost: nothing extra, on the existing ChatGPT Plus plan.

### Prompt H1: black overgrip

```text
Create a premium studio product photograph of one object: an original handle
for a padel stroke trainer, designed to feel exactly like holding a padel racket.
The handle: about 13 cm long, with a bevelled eight-sided cross-section like a
real padel racket grip, wrapped in a matte black overgrip with neat diagonal
overlaps. A slightly flared matte black butt cap at the bottom, with a short
flat black wrist cord loop coming out of the butt cap, exactly as on a padel
racket. At the top, a short tapered matte black throat collar, as if a racket
had been cut off just above the grip, carrying a small matte black metal swivel
joint and clip. A woven fabric-sleeved tube in burnt orange (#D9552F) is clipped
to the swivel and runs out of frame, its sleeve slightly gathered so it reads as
stretchy elastic, not rope.
Beside it, for comparison, the handle end of a plain padel racket: solid black
frame, no text, no logos, no graphics.
Composition: three-quarter view at table height, the trainer handle in sharp
focus and filling about half the frame.
Background: seamless matte warm off-white (#F4F2EE).
Light: soft directional daylight from the left, gentle natural shadows.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss. Not gym equipment, not a bicycle grip, not a skipping
rope handle. Plain surfaces: no hexagon texture, no pattern, no markings.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

### Prompt H2: stone overgrip

```text
Create a premium studio product photograph of one object: an original handle
for a padel stroke trainer, designed to feel exactly like holding a padel racket.
The handle: about 13 cm long, with a bevelled eight-sided cross-section like a
real padel racket grip, wrapped in a warm stone beige (#E4E1DB) overgrip with
neat diagonal overlaps. A slightly flared matte black butt cap at the bottom,
with a short flat black wrist cord loop coming out of the butt cap, exactly as
on a padel racket. At the top, a short tapered matte black throat collar, as if
a racket had been cut off just above the grip, carrying a small matte black
metal swivel joint and clip. A woven fabric-sleeved tube in burnt orange
(#D9552F) is clipped to the swivel and runs out of frame, its sleeve slightly
gathered so it reads as stretchy elastic, not rope.
Beside it, for comparison, the handle end of a plain padel racket: solid black
frame, no text, no logos, no graphics.
Composition: three-quarter view at table height, the trainer handle in sharp
focus and filling about half the frame.
Background: seamless matte warm off-white (#F4F2EE).
Light: soft directional daylight from the left, gentle natural shadows.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss. Not gym equipment, not a bicycle grip, not a skipping
rope handle. Plain surfaces: no hexagon texture, no pattern, no markings.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

### Prompt H3: moulded graphite

```text
Create a premium studio product photograph of one object: an original handle
for a padel stroke trainer, designed to feel exactly like holding a padel racket.
The handle: about 13 cm long, with a bevelled eight-sided cross-section like a
real padel racket grip, moulded in smooth matte dark graphite grey (#5C5C5C)
with crisp, clean bevel edges and no wrap. A slightly flared matte black butt
cap at the bottom, with a short flat black wrist cord loop coming out of the
butt cap, exactly as on a padel racket. At the top, a short tapered matte black
throat collar, as if a racket had been cut off just above the grip, carrying a
small matte black metal swivel joint and clip. A woven fabric-sleeved tube in
burnt orange (#D9552F) is clipped to the swivel and runs out of frame, its
sleeve slightly gathered so it reads as stretchy elastic, not rope.
Beside it, for comparison, the handle end of a plain padel racket: solid black
frame, no text, no logos, no graphics.
Composition: three-quarter view at table height, the trainer handle in sharp
focus and filling about half the frame.
Background: seamless matte warm off-white (#F4F2EE).
Light: soft directional daylight from the left, gentle natural shadows.
Style: calm and restrained, like premium skincare product photography. Honest
matte materials, no gloss. Not gym equipment, not a bicycle grip, not a skipping
rope handle. Plain surfaces: no hexagon texture, no pattern, no markings.
Output: 1:1, high resolution, photorealistic materials.
No text, letters, numbers, logos or labels anywhere. No other objects.
```

### What Claude checks in each result

- **The padel test:** at a glance, does it read as a padel racket grip? If you would mistake it for a gym, bike or skipping rope handle, it fails.
- Eight bevelled sides, padel length (clearly shorter than a tennis handle), wrist cord from the butt cap, throat collar with the swivel.
- The tube reads as elastic in a sleeve, not rope.
- Nothing from the "Do not copy" list in `truth/competitors.md`: no hexagon texture, no markings, no mark on the end cap, no bare tube from the top.
- No text or logos, matte materials, on palette.

## Round 3: the whole trainer (written once a handle is chosen)

With the chosen handle as the reference image:

1. **Hero:** the complete trainer, three-quarter view, handle forward, the medium tube clipped on and laid in a long relaxed line.
2. **The three tubes:** side by side, sleeves slightly gathered, colour coding stone, kit ember, black (from round 1, T2) unless the owner changes it.
3. **Fence clip:** product only, wrapped around a short section of padel court mesh fence, so its job is obvious. Padded, not a bare clip.
4. **Door anchor:** on its own, flat.

## Round 4: standard views and freeze

Hero three-quarter; handle close-up with the wrist cord; swivel and clip detail; the three tubes; fence clip on mesh; door anchor; scale beside a plain padel racket. Claude tests the logo position on the handle from the real file. The owner approves the set. It is saved to `media/approved/references/swing-trainer/` and frozen as `swing-trainer-concept-v001`. The owner's choices are recorded in `docs/DECISIONS.md` and the `design` field for the swing trainer in `truth/products.json` (status `proposed`: a design choice, not a confirmed fact).

## Then the rest of the kit

Once the trainer is frozen, the same steps run for the case, the court towel, the double ball and the routine card, with the graphite mini loop and white card carried over from the Prime Kit D3 design. That gives the Court Ready Kit flat lay by moment.
