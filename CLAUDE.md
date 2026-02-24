# Anthropology of Vaad Horim Leyada

## What
A research minisite analyzing silencing methods in a school parent council WhatsApp group, through the philosophical lens of Herbert Marcuse's "Repressive Tolerance" (1965).

## Source Material
- `source_chat.txt` — Original WhatsApp export (3,313 lines, Sep 2025 - Feb 2026)
- `structured_analysis.json` — Parsed silencing instances (61 instances across 10 categories)

## Architecture
- Single-page static HTML site (Hebrew, RTL)
- Self-contained CSS/JS, no dependencies
- Dark theme, consistent with other project sites
- GitHub Pages deployment

## Key Design Decisions
- **No real names** — speakers are labeled "הורה א'", "יו"ר המועצה", "מנהל", etc.
- **All Hebrew** — site content entirely in Hebrew
- **Marcuse framework** — each silencing method is analyzed through "Repressive Tolerance" lens
- **Direct quotes** — all citations are exact from the WhatsApp source

## 10 Silencing Categories
1. Tribal exclusion ("go to another school")
2. Politeness breach (ad hominem attacks)
3. Name-calling / labeling ("troll", "crusader", "poison")
4. Meeting deferral ("we'll discuss at the meeting")
5. Meeting silencing (blocked from speaking at the meeting itself)
6. Protocol elimination (erased from official summaries)
7. Ignoring (questions left unanswered)
8. Administrative silencing (WhatsApp group locked)
9. Crowd silencing (pile-on by multiple people)
10. Delegitimization (denying the right to raise the topic)

## Deploy
- Method: GitHub Pages
- Repo: aosshalem-dev/antropology-vaad-horim
- URL: https://aosshalem-dev.github.io/antropology-vaad-horim/

## Session History
### 2026-02-24 — Initial build
- Extracted WhatsApp chat from email attachment (zip)
- Parsed into structured JSON with 61 silencing instances across 10 categories
- Built single-page Hebrew site with Marcuse framework
- Included user's latest message about gender dysphoria disclosure as case study
