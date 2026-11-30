# Decision log

Newest at the top of each table. Status is one of: **Confirmed** (owner said yes), **Proposed** (recommended, awaiting yes), **Open** (needs an answer).

## Confirmed

| Date | Decision | Detail |
| --- | --- | --- |
| 30 Nov 2026 | Launch range | Everything on the site launches: Prime Kit (AED 189), Release Set (AED 149), Reset Wrap (AED 129), The Full Set (AED 399), The PLAYON Tee (AED 129). The Full Set is sold. Product facts still unconfirmed are listed in `truth/products.json` |
| 30 Nov 2026 | Accent colours | Use the brand colours in combination and test which works best. Ember `#F04E23` and burnt orange `#D9552F` are both test accents for social and video. Monochrome base. See `docs/PLAYBOOK.md` section 3 |
| 30 Nov 2026 | Separate workspace | Creative OS lives in its own folder, `playon-creative-os`, next to the theme, with its own private repository on the owner's personal GitHub (repository not created yet) |
| 30 Nov 2026 | Pilot product and sport | Prime Kit, padel. Chosen by Claude at the owner's request: fewest parts to get exactly right, sold on every focus page, matches the existing padel hero. The Full Set follows from the same references |
| 30 Nov 2026 | First campaign | The Long Game, core line "Play on." |
| 30 Nov 2026 | Build order | Documents and truth files first, then prove quality by hand, then automate. No paid tools, integrations or dashboard until a stage is approved |
| 30 Nov 2026 | Scripts | If scripts are needed later, use Node with built-in modules only (already installed). No Python or packages unless approved |

## Proposed

| Decision | Recommendation |
| --- | --- |
| Pilot campaign concepts | Three: The moment before, Your kit your routine, After the last point. See `campaigns/long-game-01/brief.md` |
| First athlete | ATH-01, padel player. One pack only until the pilot passes |
| Product references | Real supplier photos or samples photographed on a plain background are the reference. AI-made product views only as labelled concepts until samples are verified |
| Pilot budget cap | In the region of AED 400 to 600 for one month, one image tool and one video tool, monthly and cancellable |

## Open

| Decision | Needed for | Notes |
| --- | --- | --- |
| Creative budget cap (AED) | Stage 2 | Separate from the AED 10,000 stock budget. No paid run until this is set |
| Logo Kit on this laptop | Stage 2 | Not found on this laptop. SVG versions if the designer can supply them |
| Supplier photos, specs and usage permission, or samples | Stage 2 | The single best quality investment |
| Origin and licence of the home hero photo | Stage 2 | `playon-hero-padel-court.webp` in Shopify Files. Decides whether it can be a style reference or used in ads |
| Backup location for `media/` | Stage 2 | A personal cloud folder |
| Moodboard images | Stage 2 | Any images the owner likes, with where they came from |
| Image and video tools for the bake-off | Stage 2 | Candidates in `docs/BUILD-BRIEF.md` section 3. Re-check features, prices and commercial terms at the time |
| Coach name, qualification, routines and review | Stage 3 | Needed for any movement and for "six minutes" |
| AI labelling and ad accounts | Stage 3 | Platform and UAE rules to check; personal business accounts only |
| Full Set tee offer | Stage 3 | [CONFIRM OFFER] on the site. No asset mentions the free tee until confirmed |
| Private GitHub repository | End of Stage 1 | Ask before creating |
