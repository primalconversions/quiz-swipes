# Quiz Swipe File

Full-page clones of 5 quiz pages for reference when writing new quiz pages for clients.

**Live site:** https://primalconversions.github.io/quiz-swipes/

## How to use

Each folder under `swipes/` contains:
- `index.html` — self-contained page (HTML + CSS + images embedded via `monolith`). Click the **view** link below to see it rendered via GitHub Pages, or feed the raw file to an AI for analysis.
- `source.txt` — the original URL.

Paste the raw `index.html` content (or a link to it) into a Claude conversation when drafting a new quiz — the AI can reference hook structure, pacing, proof elements, CTAs, and visual layout.

## Regenerating / adding new swipes

```bash
brew install monolith
# Add URLs to urls.txt, then:
python3 clone.py
python3 build_readme.py
```

## Live swipes (5)

Click **view** to open the rendered page, **raw** to download the file, or **source** to open the original URL.

- `get-metaboosting__fb-quiz-ds` (13.4 MB) — [view](https://primalconversions.github.io/quiz-swipes/swipes/get-metaboosting__fb-quiz-ds/index.html) · [raw](https://raw.githubusercontent.com/primalconversions/quiz-swipes/main/swipes/get-metaboosting__fb-quiz-ds/index.html) · [source](https://get.metaboosting.com/fb/quiz-ds/)
- `colonbroom__premium` (5.3 MB) — [view](https://primalconversions.github.io/quiz-swipes/swipes/colonbroom__premium/index.html) · [raw](https://raw.githubusercontent.com/primalconversions/quiz-swipes/main/swipes/colonbroom__premium/index.html) · [source](https://colonbroom.com/premium)
- `walking-yoga__start` (5.7 MB) — [view](https://primalconversions.github.io/quiz-swipes/swipes/walking-yoga__start/index.html) · [raw](https://raw.githubusercontent.com/primalconversions/quiz-swipes/main/swipes/walking-yoga__start/index.html) · [source](https://walking.yoga/start?qz=wy1&locale=EN_US)
- `beyondalpha__pages-estrocontrol-belly-quiz-1` (8.2 MB) — [view](https://primalconversions.github.io/quiz-swipes/swipes/beyondalpha__pages-estrocontrol-belly-quiz-1/index.html) · [raw](https://raw.githubusercontent.com/primalconversions/quiz-swipes/main/swipes/beyondalpha__pages-estrocontrol-belly-quiz-1/index.html) · [source](https://beyondalpha.co/pages/estrocontrol-belly-quiz-1)
- `plan-muscle-booster__onboarding` (2.9 MB) — [view](https://primalconversions.github.io/quiz-swipes/swipes/plan-muscle-booster__onboarding/index.html) · [raw](https://raw.githubusercontent.com/primalconversions/quiz-swipes/main/swipes/plan-muscle-booster__onboarding/index.html) · [source](https://plan.muscle-booster.io/onboarding?branch-name=wmncls&gender=female&link-id=go42drg&skip-general=true&utm_source=%7B%7Bsite_source_name%7D%7D&utm_medium=cpc&utm_campaign=%7B%7Bcampaign.name%7D%7D&ad_id=%7B%7Bad.id%7D%7D&utm_content=%7B%7Bplacement%7D%7D&utm_concept=calisthenics%2Ctpc)
