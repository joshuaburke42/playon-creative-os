# Job: design the PLAYON swing trainer (ST-DESIGN)

Version 9, 2 December 2026. Status: **frozen as `swing-trainer-concept-v001` (owner approval, 2 December 2026).** Next: round 5, the set-up shots on court. P1_b and all ChatGPT images are set aside. First job of Stage 2 for the Court Ready range. Replaces the Prime Kit design job (`truth/prime-kit-design.md`). Earlier versions, with the round 1 to 3 prompts, are in git history (commits `c0164e2`, `9507150` and `dbd1f8c`).

## Why this job exists

The swing trainer is the hero of the range and the pilot product (`docs/DECISIONS.md`). Every image of it copies one fixed reference. With no samples, we design that reference ourselves (route A). The approved design is frozen as `swing-trainer-concept-v001`. It becomes the reference for all trainer imagery and, later, the brief for a manufacturer.

Until real samples match it, every image made from it carries: *Product concept shown. Final design may vary.* [OWNER TO CONFIRM WORDING]

From round 3 the trainer is designed in context on a padel court. The owner wants a player shown mid-bandeja (round 4). Stroke shots need a pose photo as the body reference, and a padel coach checks the technique before anything is published. Instructional footage is always real.

## Product type (owner, 30 November 2026)

The owner set the product type in round 4: **a slim racket-style handle, one long thin elastic tube coming out of the throat end of the handle, and a flat webbing strap anchor with a clip.** It is the same kind of product as The Force Grip. Making this type of product is fine; making it look like theirs is not (`truth/competitors.md`).

**Working design (the step 1 concept, round 4):** a padel-length handle about 15 cm, eight bevelled sides tapering towards the top, a plain matte black overgrip wrap, a flared black butt cap with a flat black wrist cord, one small kit ember `#D9552F` ring where the tube enters the handle (the only colour), one slim smooth matte black tube, a flat plain black strap with a small black snap hook.

**Still open (owner to decide, `docs/DECISIONS.md`):** one tube or three swappable resistance levels; a thin woven cover on the tube (the "cannot snap back" safety idea) or a plain tube; padel-length or longer handle; the door anchor. Each of these changes approved website copy, which still describes three sleeved tubes, a swivel and a padded fence clip.

**Always:**

- Monochrome brand: black `#0A0A0A`, white, stone `#E4E1DB`, stone light `#F4F2EE`, graphite `#5C5C5C`. One accent: kit ember `#D9552F`.
- No logos, text, numbers or QR codes generated. The P mark position is decided once the design is frozen, and placed from the real file.
- **Never attach a competitor's photo to an image tool.** Describe the product in words; use the owner's own photos and our own approved images as references.
- **Original design.** Checked against `truth/competitors.md` every round. Nothing on its "Do not copy" list may appear.
- Before stock is ordered, someone checks whether The Force Grip holds a patent or registered design on this product type. Claude can run a first search of public records; a professional check comes before paying a manufacturer.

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

The plain reference views still come later (see "Freeze" below).

## Round 3 result (30 November 2026)

Nine images in context (S1 Ember collar, S2 Sculpted throat, S3 The colour is the line; fence, hand and courtside each). The prompts are in git history (commit `dbd1f8c`). **None chosen.** The owner: "nowhere near correct. It just looks like somebody's holding a paddle handle." Get the product right first, then the backgrounds.

**What Claude learned:** the backgrounds were never the problem. The spec described a short, fat padel grip with three thick sleeved tubes and a padded cuff, so every image showed exactly that: a padel handle on a bungee. The product type itself was wrong. These nine were shared in chat only and are not on disk, so they are not logged.

## Round 4 result: product type reset (30 November 2026, run by the owner)

The owner shared a product photo of The Force Grip and said "this is literally the product". That settles the **product type**: a slim racket-style handle, one long thin tube from the throat end of the handle, and a flat strap anchor with a clip (see "Product type" above). The look must be PLAYON's own (`truth/competitors.md`).

What happened next, all run by the owner in ChatGPT:

1. **Two images made with The Force Grip's look** (hexagon pattern with green lines on the handle). Close on product type, but they carry the competitor's design. **Not usable, and never to be used as a reference** (the "unclear rights" hard fail). Lesson: an attached competitor photo overpowers any words; ChatGPT copies what it sees.
2. **Step 1, the product in words only** (prompt below, no image attached). Its result is the product reference for everything that follows.
3. **Step 2, a player mid-bandeja**, with the step 1 image attached. Result: the product was right for the first time (plain black overgrip handle, one ember ring, slim black tube, strap and snap hook, wrist cord on the wrist) and the court looked right. But the strap was on a post in front of him, so the tube ran across his face and would help the swing, not resist it; the pose read as a tennis serve; and the product was hard to see against the sky.
4. **An edit to fix it made it worse:** the tube moved behind him but hung slack beside his head, he turned square to the camera, and the handle stayed cocked back like a serve.

**What Claude learned:** AI image tools get light, places and faces right and get body mechanics and equipment physics wrong. A stroke needs stance, arm angles, the anchor point and a taut tube to be right at once; text cannot hold all of that, and repeated edits degrade the image. Two routes for any stroke shot: a **pose photo** (the owner or a friend in the correct position, attached as the body reference), or a real shoot with samples. Instructional footage must be real anyway.

### Step 1 prompt: the product on its own (no image attached)

```text
Create a premium studio product photograph of an original padel swing trainer.
Exactly three parts, nothing else:
1. A slim handle about 15 cm long, shaped like the bottom of a padel racket:
   eight bevelled sides, tapering slightly towards the top, wrapped in a plain
   matte black overgrip with neat diagonal overlaps. A flared matte black butt
   cap at the bottom with a short flat black wrist cord loop coming out of it.
   A small matte burnt orange (#D9552F) ring where the tube enters the top of
   the handle. That ring is the only colour.
2. One long, slim, smooth matte black elastic tube coming out of the top of the
   handle, laid in a big relaxed loop.
3. At the far end of the tube, a flat plain black webbing strap about 25 cm long
   with a sewn loop and a small matte black snap hook.
Surface: matte warm off-white (#F4F2EE). Soft daylight from the left. Overhead.
Plain surfaces only: no pattern, no hexagons, no lines, no green, no markings.
No text, letters, logos or labels anywhere. 1:1.
```

**Result (1 December 2026):** two good images, logged as `STD-P1-a` and `STD-P1-b`. **The owner chose P1_b** (`media/raw/swing-trainer-design/playon_st-design_P1_b.png`): the bevelled sides show near the top of the handle. It was the working product reference until the owner withdrew it later the same day (see "Fresh start" below).

## Fresh start in Google AI Studio (1 December 2026)

**What the owner decided:** P1_b is withdrawn and all ChatGPT images are set aside. The new starting point is the owner's first Google AI Studio product shot, `AIS-01`: a slim tapered handle with orange end caps, one thin black tube, a flat black strap with a clip. The owner wants it close to The Force Grip's product type, with four changes: a different handle pattern, a logo that looks woven into the strap, less bunching of the tube, and a square image.

**Claude's review of AIS-01:** a big step up in finish and realism. Two things stop it being used as it is:

1. **It is The Force Grip's design in our colours.** The hexagon pattern, the D-shaped clip and a brand name printed along the strap are all their signature (`truth/competitors.md`). The new pattern removes the biggest one.
2. **"PLAYON" on the strap is generated text,** not the real wordmark. Logos are always placed from the real artwork afterwards.

So `AIS-01` is a **working base for edits only**. It is never a reference for a finished asset while it carries the hexagons or the generated text.

### V2: three handle patterns, square, clean tube, blank woven label

**How to run it:**

1. Google AI Studio, newest image model, aspect ratio **1:1**.
2. One new chat. Attach `AIS-01` only (never a competitor photo, never a ChatGPT image). Send the set-up text, then patterns A, B and C one at a time.
3. Regenerate rather than edit a result more than once. At most two tries each.
4. Save to Downloads as `playon_st-ais_v2_A.png`, `playon_st-ais_v2_B.png`, `playon_st-ais_v2_C.png`, and note the model name.

**Set-up text (with AIS-01 attached):**

```text
The attached image is our product, an original padel swing trainer. I will ask for three new versions of it, each testing a different surface pattern on the handle. In every version keep the product's proportions and parts: the slim tapered handle with matte burnt orange caps at both ends, the single slim smooth matte black tube coming out of the top of the handle, and the flat black woven webbing strap with its clip. Change these things in every version:
1. Square 1:1 overhead studio photograph on seamless matte warm off-white, soft daylight from the left, gentle shadows, photorealistic.
2. Lay the product out cleanly: the handle on a gentle diagonal in the lower left, the tube leaving the top of the handle in one single smooth, wide arc across the frame with no loops, kinks or bunching, ending at the strap in the upper right.
3. Remove all text from the strap. In its place, a blank rectangular woven label panel, black-on-black jacquard weave, slightly raised, with nothing written on it.
4. The clip on the strap is a small matte black snap hook.
5. The handle surface shows only the new pattern I describe, nothing else.
No letters, words, logos or symbols anywhere. Reply "Ready" and wait.
```

**Pattern A, perforated:**

```text
Pattern A. The handle is wrapped in smooth matte black with small round perforations in a neat, even grid, like the face of a padel racket. Everything else as set up.
```

**Pattern B, fine ribs:**

```text
Pattern B. The handle is wrapped in matte black with fine, closely spaced horizontal raised ribs running all the way around it. Everything else as set up.
```

**Pattern C, ember edge overgrip:**

```text
Pattern C. The handle is wrapped in a plain matte black overgrip with neat diagonal overlaps, and a single hairline of burnt orange runs along the edge of each overlap, spiralling up the handle. Everything else as set up.
```

**Claude's notes on the choices:**

- **Patterns:** A echoes a padel racket face, an instant padel cue nobody else uses. B is clean and technical. C ties to the overgrips in the refill. None is a hexagon or a honeycomb.
- **The snap hook** replaces the D-shaped clip, which is on the do-not-copy list. If the owner prefers a D-shaped clip, that is the owner's call to record in `docs/DECISIONS.md`, but it keeps the product closer to theirs.
- **The woven logo:** the label is generated blank on purpose. Claude then places the real PLAYON wordmark from `truth/logos/` onto the chosen version with a woven, tonal texture, so the logo is real artwork, not generated.

### What Claude checks

- No hexagons, honeycomb or anything from the "Do not copy" list.
- No generated letters or logos anywhere.
- Square, one clean tube arc, all parts visible, the same proportions as AIS-01.
- The pattern reads clearly and still looks like a grip you would want to hold.

### After V2

1. The owner picks a pattern. Claude places the real wordmark on the label and logs everything.
2. From the chosen version: the reference views (hero, handle close-up, strap and hook, side profile, in hand), then the freeze as `swing-trainer-concept-v001`.
3. Then round 5, the set-up shots on court.

## The master and its reference views (2 December 2026)

**How the master was reached.** Pattern A (perforated wrap) was chosen. Reference views were made from it, then the handle was upgraded and the layout reworked. What worked, for future jobs:

- **Attach only images that are right.** The tool copies what it sees: an old image with a triangle ring brought the ring back every time. Leaving that image out and attaching a handle close-up plus a corrected strap close-up fixed it.
- **One targeted edit at a time.** A single change (the clip, the top cap, the caps' length) worked. Several changes in one edit, or edits stacked on edits, broke things that were right (the tube doubled, the caps turned back to plastic, the strap shrank).
- **Use comparisons the tool can see.** "Slightly narrower than the strap" worked better than measurements.
- **Show length with a coil.** Asking for a long straight tube broke it; a loose coil showed real length and kept one tube.
- **Premium cues that worked:** machined, chamfered, faceted end caps; a strain-relief collar where the tube enters; a flat, smooth wrap.

**The first master, `AIS-MASTER-V4`** (replaced the same day by `AIS-MASTER-V5-FLARE15`: all-black handle, thin black top band, slim PLAYON Ember butt cap, grip swelling about 15 percent into the butt; the swell was retouched by Claude after AI edits failed to hold the shape): `media/raw/swing-trainer-design/playon_st-ais_master-v4.jpg`. With the real woven wordmark placed by Claude: `media/working/swing-trainer/playon_st-ais_master-v4_logo-v011.png`.

- Handle: smooth perforated black overgrip wrap; short, faceted, machined matte burnt orange caps at both ends; a small black collar where the tube enters. No wrist cord.
- Tube: one long slim smooth matte black tube, laid in a loose coil, with exactly two ends.
- Strap: long flat black webbing with a woven label, a ferrule at the tube end and an oval snap hook with a spring gate at the other.

The earlier views (`AIS-TWIN-V1` to `V5`) show the old plastic caps and are remade from this master.

### Remaking the reference views

1. Google AI Studio, newest image model, aspect ratio **1:1**.
2. One new chat. Attach `PLAYON_master_clean.png` (in Downloads; the same file as `media/working/swing-trainer/playon_st-ais_master-v5_flare15.png`: the clean master **without** the logo, so the tool never redraws the wordmark) and nothing else.
3. Send the set-up text, then views V2 to V5 one at a time (V1, the hero, is the master itself). If a view drifts, regenerate it; edit at most once, for one change.
4. Save to Downloads as `master-v4_V2_handle.jpg`, `master-v4_V3_strap.jpg`, `master-v4_V4_side.jpg`, `master-v4_V5_in-hand.jpg`. Claude files, logs and checks them, and places the woven wordmark on the strap view, where the label shows.

**Set-up text (with the master attached):**

```text
The attached image is the approved design of our padel swing trainer. I will ask for four studio photographs of it. In every image keep the product exactly as in the attached image: the smooth perforated black overgrip wrap; the grip swelling gently into the butt over its last third, like a padel racket; the slim, chamfered matte red-orange butt cap; the thin matte black band where the tube enters the top of the handle; one single long slim smooth matte black tube with exactly two ends (one in the top band, one in the strap's ferrule); the long flat black webbing strap with its blank woven label; the oval black snap hook with a spring gate. No wrist cord. Same proportions: the handle is slightly narrower than the strap is wide. Background in every image: seamless matte warm off-white, soft directional daylight from the left, gentle shadows, photorealistic, premium sports equipment photography. No letters, words, logos or symbols anywhere. Reply "Ready" and wait.
```

**V1, hero:** the master with the woven wordmark, `media/working/swing-trainer/playon_st-ais_master-v5_flare15_logo.png`. Already approved by the owner; not regenerated. It is the hero image wherever the whole product is shown.

**V2, handle close-up:**

```text
View 2, handle close-up. The handle alone filling most of the frame, three-quarter view: the swell into the slim chamfered red-orange butt cap, the perforated wrap, the thin black top band and the first few centimetres of tube entering it. Raking side light to show the texture. 1:1.
```

**V3, strap close-up:**

```text
View 3, strap close-up. The end of the tube going into the ferrule, the long flat strap with its blank woven label and stitching, and the oval snap hook, seen from above. 1:1.
```

**V4, side profile:**

```text
View 4, side profile. The handle alone lying flat, photographed exactly side-on with no perspective, from the red-orange butt cap on the left to the thin black top band and first few centimetres of tube on the right, so its length, the caps and the proportions are clear. 1:1.
```

**V5, in hand:**

```text
View 5, in hand. A relaxed adult hand holds the handle as you would hold a padel racket, the red-orange butt cap just below the little finger, the tube running out of frame from the top. Hand and wrist only, plain dark sleeve at the edge of frame, no logos. Same background and light. Real skin, no strain. 1:1.
```

### What Claude checks

- Every view matches the master: caps, collar, wrap, tube, strap, label and hook.
- The same product in all five, with the same proportions.
- Nothing from the "Do not copy" list in `truth/competitors.md`; no generated letters or logos.
- V5: a padel hold, a real relaxed hand.

### After the views

1. Claude files and logs them, and places the woven wordmark on the label in V3.
2. The owner approves the set. It is saved to `media/approved/references/swing-trainer/` and frozen as `swing-trainer-concept-v001`.
3. Round 5 (set-up shots) then uses the hero and strap views as references. Its U3 shot is rewritten without the wrist cord.


## Frozen: swing-trainer-concept-v001 (2 December 2026)

Approved by the owner. Files in `media/approved/references/swing-trainer/`:

| View | File | Notes |
| --- | --- | --- |
| V1 hero | `swing-trainer-concept-v001_V1_hero.png` (clean copy `_V1_hero_clean.png`) | Master v6 with the woven wordmark; snap hook enlarged about 35 percent |
| V2 handle | `swing-trainer-concept-v001_V2_handle.png` | Swell added by retouch |
| V3 strap | `swing-trainer-concept-v001_V3_strap.png` (clean copy `_V3_strap_clean.png`) | Larger snap hook, woven wordmark |
| V4 side | `swing-trainer-concept-v001_V4_side.png` | Swell added by retouch |
| V5 in hand | `swing-trainer-concept-v001_V5_in-hand.jpg` | As generated |

**Rules from here:** attach the **clean** copies (hero, strap) to image tools, never the ones with the wordmark. The image tool drops the subtle swell and the larger hook, so check every new image for both and retouch where needed. The wordmark is always placed afterwards by Claude.

## Round 5: the set-up before the game

**Why this shot set:** the owner found a short looping clip of a player crouching to clip an anchor to a fence. It appears to be the animation at the top of The Force Grip's home page, so it is a guide to the **type** of shot only: never attached to ChatGPT, never recreated frame for frame. What it teaches: the set-up moment is real, readable and needs no complex technique, which is what AI does well; the crop is hands, product and body, no face; the feel is documentary, low and textured; and one simple action loops well as a short clip.

**How ours differs:** a padel court (black welded mesh on square posts, glass walls, blue turf), never chain-link or tennis. Colour, never black and white (their look): evening floodlight, slightly muted, the ember ring the one spark. Our product, from the step 1 image.

| Shot | Moment | Who is in it |
| --- | --- | --- |
| U1 Anchor | Hands loop the strap round a fence post and close the snap hook | Hands and forearms |
| U2 Step back | Feet step back on the turf as the tube comes taut | Feet and lower legs |
| U3 Grip | The hand closes round the handle in a padel grip, the Ember butt cap below the little finger | Hand and wrist |
| U4 Ready | Side-on, handle up, tube taut back to the post behind him | Body cropped at the shoulders, no face |

U1 to U3 are what AI does well. U4 is the nearest to the bandeja and the most likely to need a pose photo; attach one if you have it. Each still could later become a 3 to 6 second clip.

All shots are concepts. The trainer on the fence is a concept until [CONFIRM CLUBS ALLOW FENCE CLIPS] is answered. The player is fictional, not ATH-01 and not a real person, and is never presented as a customer or coach.

### How to run it

Run it after the reference set is frozen, in Google AI Studio (or whichever image tool is current in `docs/TOOLS.md`).


1. Open **one new chat** for all four shots, so the player, court and light stay the same.
2. First message: attach the frozen clean hero and clean strap close-up (`swing-trainer-concept-v001_V1_hero_clean.png`, `_V3_strap_clean.png`) and nothing else. Paste the set-up text below. Wait for "Ready".
3. Send U1, U2, U3 and U4 one at a time. For U4, also attach your pose photo if you have one. Download each image at full size.
4. Do not edit an image more than once. If a shot is wrong, regenerate it from its prompt instead; repeated edits make it worse.
5. Save them into `media/raw/swing-trainer-design/` (or Downloads, and Claude will move them) named `playon_st-design_U1_anchor.png`, `playon_st-design_U2_step-back.png`, `playon_st-design_U3_wrist-cord.png`, `playon_st-design_U4_ready.png`.
6. Tell Claude when they are there.

Cost: see `docs/TOOLS.md`.

### Set-up text (first message, with the step 1 image attached)

```text
The attached image is the exact product: an original padel swing trainer.
Match it precisely in every image: plain matte black overgrip handle, one
small burnt orange ring at the top of the handle, a flat black wrist cord,
one slim smooth black tube, a flat black webbing strap with a small black
snap hook. No pattern, no hexagons, no green, no text, no logos.
In this chat we will make four photographs of one player setting it up at the
side of a padel court before a game. Same player, same court and same evening
light in every image.
Court: black welded mesh panels on square black posts, glass walls, blue
artificial turf, floodlights on at dusk. A padel court, not chain-link and not
tennis.
Player: a fit adult male recreational padel player in a plain dark training
tee, plain dark shorts, plain dark socks and plain dark padel shoes. No logos
anywhere. Never show his face.
Style: documentary and editorial, low camera angles, fine film grain, slightly
muted colour, the mesh fence used as texture. Colour, not black and white.
No text, signs, logos or advertising boards anywhere.
Reply "Ready" and wait.
```

### U1: anchor

```text
U1. A close, low-angle photograph from the side. He is bent down at the base
of a square fence post, his hands looping the flat black strap round the post
at about waist height and closing the snap hook onto the strap's loop. Hands
and forearms in sharp focus. The slim black tube trails down from the strap
onto the turf towards the camera. Glass wall and floodlights softly out of
focus behind. 4:5.
```

### U2: step back

```text
U2. A photograph at turf level. His feet step backwards away from the fence
post across the blue turf. The slim black tube rises from the strap on the
post and is just coming taut, running up out of frame to the handle in his
hand. Focus on the tube and his front foot, shallow depth of field. Cropped
at the knees. 4:5.
```

### U3: grip

```text
U3. A close-up of his right hand and wrist. He closes his hand round the
handle exactly as he would hold a padel racket, the red-orange butt cap just
below his little finger catching the floodlight. The tube runs taut out of frame towards the fence. Real skin
texture, relaxed grip, no strain. 4:5.
```

### U4: ready

```text
U4. A three-quarter view from behind his hitting shoulder, cropped at the
shoulders so his face is not shown. He stands side-on to the net, handle held
up beside and slightly in front of his head, elbow at about shoulder height,
his other arm pointing up. The strap is on a fence post behind him at about
head height, and the tube runs taut from the post to the handle, never across
his face or body. If a pose photo is attached, match its body position
exactly and take nothing else from it. Calm and balanced, no strain. 4:5.
```

### What Claude checks in each result

- **The product:** matches the step 1 image. One ember ring, plain black handle, slim tube, strap and snap hook. Nothing from the "Do not copy" list in `truth/competitors.md`.
- **The physics:** the tube runs from the strap to the handle, taut when it should be, never across the face or body.
- **Padel:** welded mesh, glass and turf; a padel grip; no tennis or chain-link.
- **The feel:** documentary, low, textured, in colour; the shot would make you stop scrolling.
- **Honesty:** no faces, no text or logos, hands real and relaxed, nothing implying a real club or person.

## Then the rest of the kit

Once the trainer is frozen, the same steps run for the case, the court towel, the double ball and the routine card, with the graphite mini loop and white card carried over from the Prime Kit D3 design. That gives the Court Ready Kit flat lay by moment.
