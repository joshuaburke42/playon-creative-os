# PLAYON creative playbook

Version 1, 30 November 2026. The standard every asset is made and judged against. Brand facts are in `truth/brand.json`; product facts in `truth/products.json`.

## 1. The idea

PLAYON is about readiness and staying in the game. The emotional benefit is more time doing what you love. The kit is a practical tool; the routine is a ritual.

- **Lead with:** the quiet moment before play, the joy of playing, the calm ritual afterwards, the kit in a real bag on a real day.
- **Never lead with:** pain, ageing, injury, rehabilitation, before and after, medical authority.
- **Tone:** serious, confident, plain. Short sentences. No jokes.

## 2. Art direction

**In one line:** a serious amateur sport brand photographed like an editorial, with products shown as calmly as a premium skincare brand shows a bottle. Set by the owner's moodboard review, 30 November 2026 (`truth/moodboard.md`).

**People and action (the Rapha, Tracksmith, Satisfy feel):**
- Real adults who play seriously. Effort and focus, never strain or drama.
- Documentary and editorial, not posed advertising. Moments caught slightly off-centre.
- Texture: fine film grain, real skin, fabric weave, chalky court surfaces, scuffed glass.
- Natural light with direction and shadow: low side light, floodlights, overcast. Colour slightly muted.
- The court as a graphic setting: glass panels, lines, mesh and structure used in the composition.

**Products (the Aesop and On feel):**
- One calm object or a tidy group on a warm neutral surface, with space around it.
- Soft directional light, honest materials, no shine or gloss.
- Clean and confident, never clinical.

**Avoid:**
- The recovery-gadget look: clinical white, blue-tech light, anatomy diagrams, therapy settings.
- Leisure and club lifestyle: lounging, cocktails, sunlit social scenes.
- Fashion shoots that happen to be on a court: styling over sport, posing with a racket.
- Stock-photo clichés: postcard sunsets, lens flare, saturated golden hour, high fives, neon gyms.
- Fantasy physiques, glossy plastic skin, fake sweat, inconsistent shadows, crowded frames, generated text or logos.

**The interface stays monochrome.** Black, white, stone and graphite carry layouts. Photography carries the mood. An accent colour appears only in social and video (section 3).

**Shot library to build up over time:** product in use; close-up hands with the kit; kit reveal from the bag; courtside preparation; wide action; post-session ritual.

## 3. Colour in social and video

The base is monochrome: Black `#0A0A0A`, White `#FFFFFF`, Stone `#E4E1DB`, Stone light `#F4F2EE`, Graphite `#5C5C5C`.

Two accents are approved for testing in social and video only. Neither is used on the website, apart from the existing sale badge setting.

| Accent | Hex | Note |
| --- | --- | --- |
| Ember (theme) | `#F04E23` | Brighter, more energetic. The theme's reserved social colour |
| Kit ember | `#D9552F` | Softer, warmer. The "ember" used in the Logo Kit files, and the site's hero placeholder colour |

The ember logo files are in kit ember (`#D9552F`). When testing the theme Ember, use a white or black logo on it, never the kit ember logo, so two oranges never sit together.

**How we test them:** the accent is one variable. Compare the same image, the same words and the same audience with only the accent changed, so the result means something. Accent use is small: an end card, a thin rule, a CTA pill, a single word. Never a full-colour wash over a photo. Check contrast: white text on either accent at small sizes is close to the 4.5 to 1 limit, so use black text on the accent or keep white text large.

## 4. Type and logo in post

- Headlines: Inter Light (300), capitals, tight line height. Body and small labels: Inter 400 to 600.
- The PLAYON wordmark and the single P come only from the owner's Logo Kit. Never typed in a font, never generated.
- Add logo, words, price and CTA after generation in an editor, using the real files. Keep a clean master with no text.
- Never place the logo twice in a frame.

## 5. Words on assets

Only words from `../playon-theme/docs/website-copy.md` or lines the owner approves in `docs/DECISIONS.md`.

**Ready-to-use lines from the approved copy:**

- Play on.
- Six minutes to ready. *(only once the coach confirms the routines take about six minutes)*
- Be first on court.
- Choose your focus.
- Everything fits in your bag.
- Ready for the next one.
- Prepare well. Play more.
- Join the list *(waitlist CTA)*
- Launching in Dubai in early 2027. Join the list for first access.

**Prices** may be shown as on the site (for example "Prime Kit, AED 189") with a waitlist CTA. Never imply it can be bought today.

## 6. Honesty rules

**Concept disclosure.** Until a product is sample-verified, any image showing it carries this line, close to the image, legible at the placement's size:

> Product concept shown. Final design may vary.

(Wording from the owner's brief. Adding it to the website is a separate copy change for the theme.)

- Fictional athletes are never named as customers, coaches or ambassadors, and never speak a testimonial.
- No fake reviews, user-generated-looking content, star ratings, stock counts, countdown urgency or "as seen in".
- No named real venues or clubs unless there is a written agreement. Fictional settings are generic.
- Label AI-generated content wherever a platform requires it. Check Meta and TikTok rules and UAE advertising rules before the first paid ad (open decision in `docs/DECISIONS.md`).
- Coach review is required for any instructional movement, and recommended for sport technique in campaign scenes.

## 7. UAE and cultural checklist

- Sportswear and settings plausible for Dubai: modern indoor and outdoor padel courts, contemporary studios, evening heat and light.
- Modest, sport-appropriate clothing. No swimwear or partial undress. No alcohol.
- Gestures, hand use and body positions suitable for a broad UAE audience.
- Do not infer or state nationality from appearance.
- Arabic text in ads is written by a native speaker, never machine translated, and laid out right to left with its own safe zones.

## 8. Accessibility

- Every exported image gets alt text describing what is shown, not marketing copy.
- Every video has captions (burned in, plus an SRT file) and works with the sound off.
- On-screen text meets 4.5 to 1 contrast against what is behind it.

## 9. QA scorecard

Rate each dimension 0 to 5. Score = sum of (weight x rating / 5). Pass = 85 or more, with product accuracy, realism and sporting accuracy each at least 4 where they apply, and no hard fails. If a dimension genuinely does not apply, mark N/A with a reason and scale the others up to 100. Never mark a poor score N/A.

| Dimension | Weight | What to look at |
| --- | ---: | --- |
| Product accuracy | 25 | Shape, material, size in the scene, logo, exact kit contents, match to the approved references |
| Realism (still or motion) | 20 | Anatomy, hands, skin, shadows, optics, motion, no flicker or artefacts |
| Premium brand look | 15 | Editorial, restrained, cohesive with the rest of the library |
| Athlete consistency | 10 | Same face, build, hair, clothing as the reference pack |
| Sporting accuracy | 10 | Correct equipment, court, technique and safe movement |
| Message and channel fit | 10 | Hook, readability at placement size, clear CTA, disclosure present |
| Technical finish | 10 | Resolution, safe zones, crop, colour, captions, encoding |
| **Total** | **100** | |

A score from an AI tool is advisory only. A pass needs a person to have looked at the actual file.

**Hard fails (no score can override):** wrong product or unapproved claim; missing concept disclosure; fake testimony or endorsement; unauthorised likeness or voice; unclear rights; unsafe or wrong instructional movement; broken anatomy, logo or obvious product drift in video; misleading price or stock; no owner approval.

**Reason codes for revisions:** `PRODUCT_GEOMETRY`, `PRODUCT_CONTENTS`, `IDENTITY_DRIFT`, `ANATOMY`, `SPORT_TECHNIQUE`, `LOGO_ERROR`, `GENERATED_TEXT`, `CLAIM_RISK`, `RIGHTS_UNKNOWN`, `PRELAUNCH_DISCLOSURE`, `CROP_TEXT`, `FLICKER`, `OFF_BRAND`.

## 10. Output sizes

Working sizes, confirmed against each platform at export time.

| Ratio | Size | Typical use |
| --- | --- | --- |
| 9:16 | 1080 x 1920 | Stories, Reels, TikTok |
| 4:5 | 1080 x 1350 | Feed |
| 1:1 | 1080 x 1080 | Feed, catalogue |
| 16:9 | 1920 x 1080 | YouTube, desktop |
| Website | About 2400 px wide, WebP or JPEG | Shopify image slots |

Video: MP4 (H.264) with captions. Keep high-quality originals and text-free masters separately from exports.
