# Workflow: making an asset by hand

Version 1, 30 November 2026. In the first stages every step is manual. Claude Code writes the plans, prompts and logs; the owner runs the AI tool and approves; scripts come later only for steps that prove repetitive.

## 1. Before any job

- The product, athlete and environment being used have an approved reference pack (`truth/`). A job that needs a missing reference is not ready.
- The campaign brief is approved (`campaigns/<campaign>/brief.md`).
- There is a budget cap in `docs/DECISIONS.md` with money left.

## 2. Write the job

One file per shot in `campaigns/<campaign>/jobs/`, named by job ID, for example `LG01-C01-S01.md`. Job IDs: campaign, concept, shot. Version numbers go on the files they produce.

Each job file has: what the shot is for, the reference files to attach, the prompt, the settings, the number of candidates, the cost cap, and a results table.

### Prompt template

Fill every `{{ }}` from the truth files and the brief. Never fill one with an invented fact.

```text
Create premium editorial sports photography for PLAYON.
Subject: {{athlete_description}}. Match the attached athlete references exactly.
Action: {{action}}. Use authentic technique and natural anatomy.
Product: {{product_description}}. Match the attached product references, including
shape, materials, seams, proportions and colour. Add no new features.
Environment: {{environment_description}}. Match the attached setting references.
Light: {{lighting}}. Camera: {{camera}}. Composition: {{composition}}. Mood: {{mood}}.
Style: documentary sports editorial, fine film grain, natural directional light,
slightly muted colour, real textures. Not a posed advert, not a postcard sunset,
not a fashion shoot, not a clinical or wellness look.
Output: {{aspect_ratio}}, a clean image with {{negative_space}} for text added later.
Do not add any text, letters, numbers, logos or brand marks.
Do not change the person's identity or the product's shape. Add no other products.
No medical setting, no injury, no testimonial feel.
```

## 3. Run it (manual hand-off)

1. Open the chosen tool in the browser, signed in with a personal account.
2. Attach the reference images listed in the job, not just their names.
3. Paste the prompt. Set the aspect ratio. Note the model name and any settings the tool shows.
4. Generate the number of candidates in the job, no more. Do not re-run past the cap.
5. Download every result, including the poor ones.

## 4. Save and log

1. Save each file to `media/raw/` as `playon_<campaign>_<concept>_<asset-id>_raw_v001.<ext>`. Never rename or overwrite it afterwards.
2. Add a row to `log/assets.csv` for each file, status `generated`.
3. Add a row to `log/costs.csv`: the tool, what was paid or the share of a subscription, marked `estimated` or `actual`.

## 5. Check

1. Claude Code reviews the candidates against the job and the references and suggests scores and reason codes. This is advisory.
2. The owner looks at the actual files at full size and decides the scores.
3. Record the score in `log/assets.csv`. Status becomes `qa_passed` or `qa_failed`. A failed asset gets a reason code and one clear fix for the next attempt.
4. Repairs (for example fixing a hand) are saved as a new file with the original as its parent.

## 6. Approve

Only the owner approves. Write the date and "owner" in the log and set status `owner_approved`. Copy (never move) the file to `media/approved/`.

## 7. Finish and export

1. Add logo, words, price, CTA and disclosure in an editor, from the real files. Keep the clean master.
2. Make the crops each placement needs, checking safe zones.
3. Save to `media/exports/<channel>/` and log the export row with its parent, placement, alt text and disclosure.
4. Uploading to Shopify or an ad account is a separate step the owner does by hand.

## 8. Learn

After a test runs, export the platform results as CSV into `campaigns/<campaign>/results/` (no customer emails or names). Claude Code writes `campaigns/<campaign>/learnings.md`: what won (the concept, not just one asset), what was weak, what is uncertain because the numbers are small, and the next test.

## 9. Recipes by asset type

Who does what: **C** = Claude Code, **O** = owner, **T** = the AI tool.

| Asset | Made from | Steps | Ends up |
| --- | --- | --- | --- |
| Athlete pack (once per athlete) | Profile in `truth/athletes/` | C writes casting prompts. O runs T: portrait candidates. O picks one face. T makes the other views using that face as reference. C checks consistency. O approves. Pack frozen as v001 | `media/approved/references/ATH-xx/` |
| Environment pack (once per place) | Description in `truth/environments/` | Same as the athlete pack | `media/approved/references/ENV-xx/` |
| Product design (once per product) | Fixed facts in `truth/products.json` | C writes design directions and prompts. O runs T. C places the real logo in post. O picks one. Standard views made from it. Frozen as `<product>-concept-v001`. See `truth/prime-kit-design.md` | `media/approved/references/<product>/` |
| Product packshot | The frozen product concept (later, real samples) | C writes the shot. O runs T with the concept views attached. Checked for exact match. Labelled concept until samples match | Ecommerce views |
| Lifestyle still | Job file with athlete, place and product references | C writes the job. O runs T (2 or 3 candidates). C and O score. Repairs (hands, product) by edit, or by placing the real product photo in. O approves the clean master | Text-free master in `media/approved/` |
| Social static ad | Approved master | Crop to 4:5 and 9:16 with safe zones. Add approved words in Inter, logo PNG, CTA, disclosure, accent variant. C checks claims and contrast. O approves | `media/exports/paid-social/` or `organic/` |
| Short video clip | Approved still | C writes motion instructions. O runs image-to-video in T, 3 to 6 seconds. Check frame by frame for drift. O approves | Clip in `media/approved/` |
| Film or reel | Approved clips | O edits in CapCut or Resolve from C's edit plan. Captions, licensed music, end card with logo and CTA. One version per placement | `media/exports/` |
| Website image | Approved master | Crop for desktop and phone slot, about 2400 px wide, WebP. C writes alt text. O uploads in the theme editor | Shopify Files and the theme slot |
| Learning | Platform results CSV | C writes `learnings.md`. O decides the next brief | Next campaign brief |

## 10. When a reference changes

If a product reference or fact changes (for example the real sample differs from the concept), every approved asset that used it is marked for re-review in the log before it is used again.
