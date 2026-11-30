# Decision log

Newest at the top of each table. Status is one of: **Confirmed** (owner said yes), **Proposed** (recommended, awaiting yes), **Open** (needs an answer).

## Confirmed

| Date | Decision | Detail |
| --- | --- | --- |
| 30 Nov 2026 | Prime Kit design | **D3, graphite with a spark.** Graphite mini-loop and long band, stone cotton twill pouch with one kit ember toggle, white card. Master image `PKD-D3-a`. Logo rule: the wordmark sits **centred horizontally and vertically** on each item (band, pouch body, card), white on graphite, black on stone and white. Logo test `PKD-D3-a-logo-v003` |
| 30 Nov 2026 | Image tool | **ChatGPT Images 2.6** on the owner's existing personal ChatGPT Plus. No extra spend. No two-tool bake-off for now: Google AI Pro (Nano Banana and Veo) is added for one month only if ChatGPT cannot pass the scorecard on product or face consistency. Video tool chosen when the pilot reaches motion tests (Veo or Kling). Comparison in `docs/TOOLS.md` |
| 30 Nov 2026 | Product references: route A | The Prime Kit's look is **designed with AI** in Creative OS. The owner chooses from concept options; the chosen design is frozen as the reference every product image copies. All product imagery is labelled as a concept until real samples match it. The approved design becomes the brief for suppliers. No suppliers or samples needed for the pilot |
| 30 Nov 2026 | Supplier shortlist parked | `truth/suppliers.md` is kept for the stock decision, not used for the pilot. Stand-in samples dropped |
| 30 Nov 2026 | Pilot creative budget | **AED 500 cap** for the Stage 2 pilot month. Breakdown below. Separate from the AED 10,000 stock budget. Samples are not paid from this |
| 30 Nov 2026 | Backup location | Owner's personal OneDrive, `OneDrive\PLAYON\Creative OS media\`. Command in `README.md` |
| 30 Nov 2026 | Logo Kit | Added to `truth/logos/`. Original zip backed up. Kit ember measures `#D9552F`. Tagline lockup not approved. See `truth/logos/README.md` |
| 30 Nov 2026 | Home hero photo | Made in ChatGPT from a simple prompt. Owner's view: the standard must be higher. It is the **bar to beat**, not a style reference, and is replaced once a better hero passes QA |
| 30 Nov 2026 | Private GitHub repository | `joshuaburke42/playon-creative-os`, personal account |
| 30 Nov 2026 | Launch range | Everything on the site launches: Prime Kit (AED 189), Release Set (AED 149), Reset Wrap (AED 129), The Full Set (AED 399), The PLAYON Tee (AED 129). The Full Set is sold. Product facts still unconfirmed are listed in `truth/products.json` |
| 30 Nov 2026 | Accent colours | Use the brand colours in combination and test which works best. Theme Ember `#F04E23` and kit ember `#D9552F` are both test accents for social and video. Monochrome base. See `docs/PLAYBOOK.md` section 3 |
| 30 Nov 2026 | Separate workspace | Creative OS lives in its own folder, `playon-creative-os`, next to the theme |
| 30 Nov 2026 | Pilot product and sport | Prime Kit, padel. Chosen by Claude at the owner's request: fewest parts to get exactly right, sold on every focus page, matches the existing padel hero. The Full Set follows from the same references |
| 30 Nov 2026 | First campaign | The Long Game, core line "Play on." |
| 30 Nov 2026 | Build order | Documents and truth files first, then prove quality by hand, then automate. No paid tools, integrations or dashboard until a stage is approved |
| 30 Nov 2026 | Scripts | If scripts are needed later, use Node with built-in modules only (already installed). No Python or packages unless approved |

### Pilot budget: AED 500

Prices are estimates from memory, converted at 3.6725 AED to the US dollar. Each is checked on the provider's own page before any sign-up, and each sign-up is asked for separately. Every plan is monthly and cancelled before it renews unless the owner says otherwise.

| Line | Estimate (AED) | What it buys |
| --- | ---: | --- |
| Image tool A, one month | 75 | First bake-off contender (around USD 20 a month) |
| Image tool B, one month | 75 | Second bake-off contender (around USD 20 a month; some plans of this size also include short video) |
| Video tool, one month | 130 | Image-to-video tests from approved stills (entry plans around USD 10 to 35) |
| Extra generation credits | 100 | Only if a monthly allowance runs out mid-pilot |
| Product photography basics | 60 | White and stone foam boards, a clamp and a phone tripod, for photographing samples |
| Contingency | 60 | Price changes, 5 percent VAT on digital services, card currency fees |
| **Total** | **500** | |

Free, so not in the budget: editing (CapCut or DaVinci Resolve), compositing (Photopea or GIMP), backup (existing OneDrive), fonts (Inter is open source). Voice and music are not needed for the pilot; on-screen words only.

## Proposed

| Decision | Recommendation |
| --- | --- |
| Pilot campaign concepts | Three: The moment before, Your kit your routine, After the last point. See `campaigns/long-game-01/brief.md` |
| First athlete | ATH-01, padel player. One pack only until the pilot passes |

## Open

| Decision | Needed for | Notes |
| --- | --- | --- |
| Prime Kit standard views | Stage 2 | Owner runs the view prompts in `truth/prime-kit-design.md`, then approves the set to freeze `prime-kit-concept-v001` |
| Moodboard review | Stage 2 | 12 links in `truth/moodboard.md` to mark Yes, No or Part |
| Image and video tools for the bake-off | Stage 2 | Candidates in `docs/BUILD-BRIEF.md` section 3. Re-check features, prices and commercial terms at the time |
| Tagline lockup "BUILT TO PLAY LONGER" | Before any use | Not in the copy; close to a performance claim |
| Horizontal and stacked lockups | Before any use | Owner's instruction was wordmark and single P only |
| Coach name, qualification, routines and review | Stage 3 | Needed for any movement and for "six minutes" |
| AI labelling and ad accounts | Stage 3 | Platform and UAE rules to check; personal business accounts only |
| Full Set tee offer | Stage 3 | [CONFIRM OFFER] on the site. No asset mentions the free tee until confirmed |
