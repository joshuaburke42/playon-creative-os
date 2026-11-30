# Tools: comparison and recommendation

Researched 30 November 2026 by Claude Code from public pages (sources at the end). Prices in US dollars as listed, converted at 3.6725 AED. Prices and limits change often: each one is re-checked on the provider's own page at sign-up. **Nothing has been signed up for.**

## Decision, 30 November 2026

The owner already has **ChatGPT Plus**, so the pilot starts with ChatGPT Images 2.6 alone, at no extra cost. Google AI Pro is held in reserve: added for one month only if ChatGPT fails the scorecard on product or face consistency. The video tool is chosen at the motion-test step. The comparison below is kept for that decision.

## Original recommendation

| Job | Tool | Plan | Monthly cost | Why |
| --- | --- | --- | ---: | --- |
| Image tool A | **ChatGPT Images 2.6** (OpenAI) | ChatGPT Plus | USD 20, about AED 73 | Released 4 November 2026. Composes from up to 16 reference images, can save reference images for reuse, and OpenAI says it keeps characters, products and brand details consistent across edits. Strong at following detailed prompts |
| Image tool B **and** video | **Nano Banana 2.1** and **Veo** (Google) | Google AI Pro | USD 19.99, about AED 73 | One plan covers the second image tool and the video tests. Includes 1,000 Google Flow credits a month, reported as roughly 50 short Veo "Fast" clips, with image-to-video. Strong at keeping a face and a product the same across shots |
| Video fallback (only if Veo falls short) | **Kling** | Standard | USD 6.99 first month, then 8.80; about AED 26 | 660 credits, about 22 five-second 720p clips. Paid plans allow commercial use; the free plan does not |
| Not recommended now | Runway | Standard | USD 15 | Only about 10 five-second clips a month on its best model. Poor value for the pilot |
| Not recommended now | Midjourney | | | Beautiful mood images but weaker at exact product consistency, which is our hardest problem |

**Likely pilot spend: about AED 146** (the two plans for one month), or about AED 172 if the Kling fallback is needed. Well inside the AED 500 cap. The rest stays unspent unless a plan's allowance runs out.

## Things to know before signing up

- **Personal accounts only.** Sign up with personal email and a personal card, never a work account.
- **Turn off model training.** In ChatGPT: Settings, Data controls, turn off "Improve the model for everyone". In Gemini: turn off Gemini Apps Activity, or at least accept that conversations may be reviewed. This keeps PLAYON's designs out of training data.
- **Google's visible watermark can be switched off.** Since August 2026, Gemini has a setting (Settings, Media Watermark) to turn off the visible sparkle mark. An invisible SynthID mark and C2PA metadata always stay, which is fine: we disclose AI use anyway.
- **Limits are not published as image counts.** Google's limits are based on compute and refresh every five hours up to a weekly cap. ChatGPT Plus has generous but unpublished image limits. The pilot needs about 40 to 60 images per tool, which should fit.
- **Commercial use.** OpenAI's terms give the user ownership of outputs. Google says it does not claim ownership of generated content. Kling allows commercial use on paid plans only. Each is re-read at sign-up and the link recorded in `log/costs.csv`.
- **Cancel before renewal.** Set a reminder 27 days after each sign-up.

## How the bake-off uses them

1. Prime Kit design (`truth/prime-kit-design.md`): three directions, two candidates each, in both image tools.
2. ATH-01 and padel court packs: built in whichever tool did better on the product, or both if close.
3. Shots S01 to S03 in both tools with the same references. Score with the playbook scorecard.
4. Pick the main image tool. Motion tests in Veo from approved stills; Kling only if Veo's product or face drift fails QA.

## Sources

- OpenAI, "Introducing Images 2.6": openai.com/index/introducing-images-2-6/
- ChatGPT Plus price and reference image count: atlascloud.ai/blog/tips/chatgpt-go-vs-plus; saved references: eesel.ai/blog/chatgpt-images-2-6
- Google AI plans and Flow credits: one.google.com/about/google-ai-plans/; support.google.com/flow/answer/16526234
- Nano Banana plan limits: camclo3d.com/blog/nano-banana-pricing; toolcolumn.com/learn/gemini-usage-limits-by-plan
- Veo clips per 1,000 Flow credits: costgoat.com/pricing/google-flow
- Google visible watermark setting: techcrunch.com/2026/08/14/google-will-now-allow-users-to-remove-visible-watermark-from-its-ai-generations/
- Kling plans and commercial use: kling.ai/blog/kling-video-3-0-credit-cost-guide; kling.ai/app/membership/membership-plan; wireflow.ai/blog/kling-ai-pricing
- Runway plans: camclo3d.com/blog/runway-pricing; endless.app/blog/runway-pricing
