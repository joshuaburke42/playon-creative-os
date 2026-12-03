# ST-R5: the set-up before the game (swing trainer, round 5)

Version 1, 3 December 2026. Status: **ready for the owner to run.** Replaces the round 5 prompts in `truth/swing-trainer-design.md`, which were written before the design was frozen and still described a wrist cord, a top ring and a plain overgrip.

| Field | Value |
| --- | --- |
| Job ID | ST-R5 |
| Product | PLAYON swing trainer, `swing-trainer-concept-v001` (frozen 2 December 2026) |
| Purpose | First in-use shots of the trainer on a padel court. Website and the angle A ads (Rehearse every shot) later, once approved |
| Shots | U1 Anchor, U2 Step back, U3 Grip, U4 Ready |
| Ratio | 4:5 |
| Tool | Google AI Studio, newest image model (`docs/TOOLS.md`) |
| Attempts | One generation per shot; regenerate at most twice; edit at most once, for one change |
| Attach | `media/approved/references/swing-trainer/swing-trainer-concept-v001_V1_hero_clean.png` and `swing-trainer-concept-v001_V3_strap_clean.png`, nothing else. U4 may also take the owner's own pose photo |
| Cost cap | AED 500 pilot cap (`docs/TOOLS.md`). Cost of AI Studio on the owner's account is still unknown (`log/costs.csv`): confirm it is free, or agree a budget, before running |
| Disclosure on export | Product concept shown. Final design may vary. [OWNER TO CONFIRM WORDING] |

## Why these four shots

The set-up moment is real, easy to read and needs no complex technique, which is what AI image tools do well. The crop is hands, product and body, never a face. One simple action per shot also loops well as a 3 to 6 second clip later.

The shot type was inspired by a competitor's home page clip. That clip is a guide to the **type** of shot only: never attached to any tool, never recreated frame for frame. Ours differs: a padel court (black welded mesh on square black posts, glass walls, blue turf), never chain-link or tennis; colour, never black and white; our own product.

## Rules for every shot

- **Product:** exactly the frozen concept. Attach only the **clean** hero and strap copies, never the ones with the wordmark, so the tool never redraws the logo. The strap label is generated blank; Claude places the real woven wordmark afterwards where the label shows.
- **No wrist cord.** Dropped by the owner on 2 December 2026 (`docs/DECISIONS.md`).
- **The player is fictional.** Not ATH-01, not a real person, never shown as a customer, coach or ambassador. No face in any shot. No age stated anywhere.
- **Concept only.** The trainer on a fence stays a concept until [CONFIRM CLUBS ALLOW FENCE CLIPS] is answered.
- **No movement taught.** These are set-up shots, not instruction. U4 is a still ready position, checked by a padel coach before it is published.
- **Nothing generated as text:** no letters, logos, signs or advertising boards.
- **Same post, same height** in all four shots: the strap goes round a fence post at about waist height, so U1 and U4 agree.

## How to run it

1. Open Google AI Studio, newest image model, aspect ratio **4:5** if the setting is there.
2. Open **one new chat** for all four shots, so the player, court and light stay the same.
3. First message: attach the two clean reference files listed above and nothing else. Paste the set-up text below. Wait for "Ready".
4. Send U1, U2, U3 and U4 one at a time. For U4, also attach your own pose photo if you have one (you or a friend, side-on, in the position described).
5. If a shot is wrong, regenerate it from its prompt. Do not edit an image more than once.
6. Download each image at full size and save it to Downloads (Claude will move it) or to `media/raw/swing-trainer-design/`, named:
   - `playon_st-design_U1_anchor.png`
   - `playon_st-design_U2_step-back.png`
   - `playon_st-design_U3_grip.png`
   - `playon_st-design_U4_ready.png`
7. Note the model name shown on screen, and whether anything was charged. Tell Claude when the files are there. Claude files, logs and scores them, and checks the product against the frozen views.

## Set-up text (first message, with the two clean files attached)

```text
The two attached images show the exact product: an original padel swing
trainer, approved and frozen. Match it precisely in every image:
- the handle: a smooth perforated black overgrip wrap, the grip swelling
  gently into the butt over its last third like a padel racket, a slim
  chamfered matte red-orange butt cap, and a thin matte black band where the
  tube enters the top of the handle;
- one single long slim smooth matte black tube with exactly two ends, one in
  the top band of the handle and one in the strap's ferrule;
- a long flat black webbing strap with a blank woven label, and an oval black
  snap hook with a spring gate.
No wrist cord. No other colour on the product. The handle is slightly narrower
than the strap is wide.
In this chat we will make four photographs of one player setting it up at the
side of a padel court before a game. Same player, same court, same fence post
and same evening light in every image.
Court: black welded mesh panels on square black posts, glass walls, blue
artificial turf, floodlights on at dusk. A padel court, not chain-link and not
tennis.
Player: a fit adult male recreational padel player in a plain dark training
tee, plain dark shorts, plain dark socks and plain dark padel shoes. No logos
anywhere. Never show his face.
Style: documentary and editorial, low camera angles, fine film grain, slightly
muted colour, the mesh fence used as texture, the red-orange butt cap the one
spark of colour. Colour, not black and white.
No letters, words, logos, signs or advertising boards anywhere, including on
the strap label. Reply "Ready" and wait.
```

## U1: anchor

```text
U1. A close, low-angle photograph from the side. He crouches beside a square
black fence post, his hands looping the flat black strap round the post at
about waist height and closing the oval snap hook onto the strap. Hands and
forearms in sharp focus, the blank woven label visible on the strap. The slim
black tube runs from the strap's ferrule down onto the turf towards the camera.
Glass wall and floodlights softly out of focus behind. 4:5.
```

## U2: step back

```text
U2. A photograph at turf level. His feet step backwards away from the fence
post across the blue turf. The slim black tube runs from the strap on the post
at waist height and is just coming taut, rising out of frame to the handle in
his hand. Focus on the tube and his front foot, shallow depth of field.
Cropped at the knees. 4:5.
```

## U3: grip

```text
U3. A close-up of his right hand and wrist. He closes his hand round the
perforated handle exactly as he would hold a padel racket, the slim red-orange
butt cap just below his little finger catching the floodlight, nothing on his
wrist. The tube leaves the thin black band at the top of the handle and runs
taut out of frame towards the fence. Real skin texture, relaxed grip, no
strain. 4:5.
```

## U4: ready

```text
U4. A three-quarter view from behind his hitting shoulder, cropped at the
shoulders so his face is not shown. He stands side-on to the net, the handle
held up beside and slightly in front of his head, elbow at about shoulder
height, his other arm pointing up. The strap is on the fence post behind him
at waist height, and the tube runs taut in one straight line from the post up
to the top of the handle, never across his face or body. If a pose photo is
attached, match its body position exactly and take nothing else from it.
Calm and balanced, no strain. 4:5.
```

## What Claude checks

- **Product match** against the frozen views: perforated wrap, the swell into the butt, the slim red-orange butt cap, the thin black top band, one tube with two ends, the strap with a blank label, the oval snap hook. The tool tends to drop the swell and shrink the hook (`truth/swing-trainer-design.md`); retouch where needed. Reason code `PRODUCT_GEOMETRY`.
- **No wrist cord**, no extra rings or colours, nothing from the "Do not copy" list in `truth/competitors.md`.
- **Padel, not tennis:** welded mesh on square posts, glass walls, blue turf. Reason code `SPORT_TECHNIQUE` if wrong.
- **Physics:** the tube is taut where it should be and runs from the post to the top of the handle, never through his body.
- **No face, no generated text or logos** (`GENERATED_TEXT`, `LOGO_ERROR`), real hands with five fingers (`ANATOMY`).
- Scored on the QA scorecard in `docs/PLAYBOOK.md` section 9. A score is advisory; only the owner approves.

## Results

| Asset ID | Tool and model | File | Score | Reason codes | Status |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
