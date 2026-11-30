# Job: design the PLAYON swing trainer (ST-DESIGN)

Version 3, 30 November 2026. Status: **round 3 (the trainer in context) ready to run in ChatGPT.** First job of Stage 2 for the Court Ready range. Replaces the Prime Kit design job (`truth/prime-kit-design.md`). Earlier versions, with the round 1 and round 2 prompts, are in git history (commits `c0164e2` and `9507150`).

## Why this job exists

The swing trainer is the hero of the range and the pilot product (`docs/DECISIONS.md`). Every image of it copies one fixed reference. With no samples, we design that reference ourselves (route A). The approved design is frozen as `swing-trainer-concept-v001`. It becomes the reference for all trainer imagery and, later, the brief for a manufacturer.

Until real samples match it, every image made from it carries: *Product concept shown. Final design may vary.* [OWNER TO CONFIRM WORDING]

From round 3 the trainer is designed in context on a padel court, with hands and forearms but no faces and no full strokes (owner, 30 November 2026). The hero shot of a player mid-bandeja comes later, once the design is frozen, the fence clip question is answered and a coach can check the technique.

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

## Round 2 result (30 November 2026)

Six images of the handle on its own (H1 Black overgrip, H2 Stone overgrip, H3 Moulded graphite, two each), logged as `STD-H1-a` to `STD-H3-b`. The prompts are in git history (commit `9507150`). **None chosen.**

- **What worked:** all six read as a padel grip at a glance. The bevelled eight-sided section, the butt cap with the wrist cord, and the gathered sleeve that reads as elastic are now fixed. H2_a's faceted throat collar was the best collar.
- **What the owner said:** boring, unlikely to be noticed, and "just a padel handle with no context". The racket beside it was not needed.
- **What Claude learned:** two problems, not one. (1) **No context:** the trainer only makes sense attached to something, under tension, in a hand. (2) **No identity:** without the background it is a padel grip on a bungee. It needs one signature detail that makes it a PLAYON product. The Force Grip's own images (`truth/competitors.md`) explain the product in one glance by showing it clipped, gripped and swung; we learn from that way of showing a product, but copy nothing on the do-not-copy list and none of their words.

The plain reference views still come later (round 4), made from whichever design wins in context.

## Round 3: the trainer in context, three signature details

**What the owner approved, 30 November 2026:** design the trainer in context on a padel court. Hands and forearms may be shown; no faces, no full strokes. No racket for comparison.

**Fixed for all three:** the round 2 handle shape (bevelled eight-sided padel grip about 13 cm long, butt cap with a flat black wrist cord, throat collar carrying the swivel), a woven fabric-sleeved elastic tube with a slightly gathered sleeve, matte materials, no text or logos.

| Direction | Signature detail | Handle | Tube shown |
| --- | --- | --- | --- |
| S1 Ember collar | The throat collar and swivel are kit ember `#D9552F`: the one spark of colour on an all-black trainer | Black overgrip, black butt cap | Black sleeve |
| S2 Sculpted throat | A larger, sculpted faceted throat collar (from H2_a), so the top of the handle has a shape of its own | Stone overgrip, black butt cap and collar | Kit ember sleeve |
| S3 The colour is the line | A plain all-black handle; the long ember sleeved tube is the hero, a bold line across every frame | Black overgrip, black butt cap and collar | Kit ember sleeve, long and taut |

**The three shots, the same in every direction,** so the directions can be compared fairly:

1. **Fence:** the padded fence clip on the court's mesh fence, glass wall behind, the tube running taut out of frame.
2. **Hand:** a close-up of a hand holding the handle like a padel racket, the wrist cord round the wrist, the tube pulling away towards the fence.
3. **Courtside:** the whole trainer hanging from the fence clip at the side of the court, a plain unbranded padel bag on the bench below.

All shots are concepts. The fence clip in use is a concept until [CONFIRM CLUBS ALLOW FENCE CLIPS] is answered. Hands are a casting stand-in, not ATH-01 and not a real person, and are never presented as a customer or coach.

### How to run it in ChatGPT

1. Open a **new chat** for each direction (S1, S2, S3). Each chat makes three images, one per shot, so you can also see whether ChatGPT keeps the design the same from shot to shot.
2. First message: attach `media/raw/swing-trainer-design/playon_st-design_H2_a.png` and paste the direction's set-up text below. Wait for "Ready".
3. Then send Shot 1, Shot 2 and Shot 3 (below), one at a time. Download each image at full size.
4. One image per shot. Only regenerate if a shot is clearly wrong (wrong product, text in the image, a face, a broken hand). At most two tries.
5. Save them into `media/raw/swing-trainer-design/` named `playon_st-design_S1_fence.png`, `playon_st-design_S1_hand.png`, `playon_st-design_S1_courtside.png`, and the same for S2 and S3. Nine images in total.
6. Tell Claude when they are there.

Cost: nothing extra, on the existing ChatGPT Plus plan.

### Set-up S1: ember collar

```text
In this chat we are designing one original product: a padel stroke trainer.
The attached image shows the handle shape only: a bevelled eight-sided padel
grip about 13 cm long with a butt cap, a wrist cord and a throat collar. Ignore
the racket and the colours in the attachment.
Design for this chat, to match exactly in every image:
- Handle: that bevelled shape, wrapped in a matte black overgrip with neat
  diagonal overlaps. Matte black butt cap. A short flat black wrist cord loop
  coming out of the butt cap.
- Signature detail: the throat collar at the top of the handle and the small
  swivel joint it carries are burnt orange (#D9552F), matte. This is the only
  colour on the trainer.
- Tube: an elastic resistance tube about 1.2 m long inside a black woven fabric
  sleeve, slightly gathered so it reads as stretchy, with small matte black
  clips at each end.
- Fence clip: a padded black fabric strap that wraps a fence bar, with a matte
  black metal ring for the tube clip.
Every image: no text, letters, numbers, logos or labels anywhere, no faces.
Reply "Ready" and wait.
```

### Set-up S2: sculpted throat

```text
In this chat we are designing one original product: a padel stroke trainer.
The attached image shows the handle shape only: a bevelled eight-sided padel
grip about 13 cm long with a butt cap, a wrist cord and a faceted throat
collar. Ignore the racket in the attachment.
Design for this chat, to match exactly in every image:
- Handle: that bevelled shape, wrapped in a warm stone beige (#E4E1DB)
  overgrip with neat diagonal overlaps. Matte black butt cap. A short flat
  black wrist cord loop coming out of the butt cap.
- Signature detail: a sculpted, faceted matte black throat collar at the top
  of the handle, larger and more distinctive than in the attachment, tapering
  in clean flat facets to a small matte black swivel joint.
- Tube: an elastic resistance tube about 1.2 m long inside a burnt orange
  (#D9552F) woven fabric sleeve, slightly gathered so it reads as stretchy,
  with small matte black clips at each end.
- Fence clip: a padded black fabric strap that wraps a fence bar, with a matte
  black metal ring for the tube clip.
Every image: no text, letters, numbers, logos or labels anywhere, no faces.
Reply "Ready" and wait.
```

### Set-up S3: the colour is the line

```text
In this chat we are designing one original product: a padel stroke trainer.
The attached image shows the handle shape only: a bevelled eight-sided padel
grip about 13 cm long with a butt cap, a wrist cord and a throat collar. Ignore
the racket and the colours in the attachment.
Design for this chat, to match exactly in every image:
- Handle: that bevelled shape, wrapped in a matte black overgrip with neat
  diagonal overlaps. Matte black butt cap and throat collar, a small matte
  black swivel joint. A short flat black wrist cord loop coming out of the
  butt cap. Completely plain.
- Signature detail: the tube. An elastic resistance tube about 1.2 m long
  inside a burnt orange (#D9552F) woven fabric sleeve, slightly gathered so it
  reads as stretchy, with small matte black clips at each end. In every image
  it forms one bold, clean line across the frame.
- Fence clip: a padded black fabric strap that wraps a fence bar, with a matte
  black metal ring for the tube clip.
Every image: no text, letters, numbers, logos or labels anywhere, no faces.
Reply "Ready" and wait.
```

### Shot 1: fence

```text
Shot 1, fence. A close-up editorial photograph on an outdoor padel court in
the evening. The padded fence clip is wrapped around a bar of the court's black
welded mesh fence, the tube clipped to its ring and running taut out of frame
to the right, the trainer exactly as designed. Behind, out of focus, a glass
wall of the court and warm floodlights. Low side light, fine film grain,
slightly muted colour, shallow depth of field. Documentary feel, not posed
advertising. No people. No text, signs, logos or advertising boards. 4:5.
```

### Shot 2: hand

```text
Shot 2, hand. A close-up editorial photograph on the same padel court. An
adult player's right hand and forearm hold the trainer's handle exactly as you
would hold a padel racket, the wrist cord looped round the wrist. The tube runs
taut away from the hand towards the fence, out of focus behind. Crop to the
hand and forearm only: no face, no body. Plain black training top sleeve at
the edge of frame, no logos. Real skin texture, relaxed grip, no strain. Low
side light from the floodlights, fine film grain, slightly muted colour. No
text, signs, logos or advertising boards. 4:5.
```

### Shot 3: courtside

```text
Shot 3, courtside. An editorial photograph at the side of the same padel court in
the evening. The trainer hangs from the padded fence clip on the black mesh
fence, the handle resting just above a courtside bench. On the bench, a plain
black unbranded padel bag. The court surface and a glass wall beyond, softly
out of focus, floodlights on. The trainer is the clear subject, in sharp focus.
Calm, quiet, before the game. Low side light, fine film grain, slightly muted
colour. No people. No text, signs, logos or advertising boards. 4:5.
```

### What Claude checks in each result

- **The stop test:** would it make you stop scrolling? Does it look like a product you want, not a spare part?
- **The job test:** can you tell at a glance what it does and where it goes?
- **Identity:** is the signature detail visible and the same in all three shots?
- **Padel:** a padel grip in a padel hold, a padel court (glass and mesh), not tennis or gym.
- **Competitor check:** nothing from the do-not-copy list in `truth/competitors.md`. No bare D-shaped clip, no hexagon texture, no markings.
- **Honesty:** no text, logos or faces; hands look real and relaxed, not straining; nothing implies a real club.

## Round 4: standard views and freeze

Hero three-quarter; handle close-up with the wrist cord; swivel and clip detail; the three tubes; fence clip on mesh; door anchor; scale beside a plain padel racket. Claude tests the logo position on the handle from the real file. The owner approves the set. It is saved to `media/approved/references/swing-trainer/` and frozen as `swing-trainer-concept-v001`. The owner's choices are recorded in `docs/DECISIONS.md` and the `design` field for the swing trainer in `truth/products.json` (status `proposed`: a design choice, not a confirmed fact).

## Then the rest of the kit

Once the trainer is frozen, the same steps run for the case, the court towel, the double ball and the routine card, with the graphite mini loop and white card carried over from the Prime Kit D3 design. That gives the Court Ready Kit flat lay by moment.
