# Blocked Sign-up Scorer

Some developer platforms only accept work emails. When a developer signs up with GitHub and their GitHub email is personal (Gmail, Yahoo), they get blocked and leave, and the company never learns who they were. A few of them could be engineers at exactly the companies the product is built for.

This workflow takes those blocked sign-ups, looks up their public GitHub profile, scores their fit with AI, and sends the high-fit ones to sales with a personal first line.

Video walkthrough: https://www.loom.com/share/5b13d05612984b5d83338b8a2965812a

![Workflow](workflow.png)

## How it works
1. **Input:** a blocked sign-up (name + GitHub username). In this demo, a Google Sheet filled by hand. In production, the sign-up block would send this through a webhook.
2. **Enrich:** the GitHub public API returns company, bio, location, repos and followers.
3. **Score:** an LLM (Gemini Flash Lite) scores fit from 1 to 10 against the ICP: AI and engineering teams at SaaS, fintech and financial-services companies. It returns a segment, a one-line reason and a personal first line.
4. **Route:** a score of 7+ goes to Sales Follow-up. Everything else goes to Nurture, set as the fallback route so no profile is lost.

Built in Make.com: Google Sheets → HTTP → Sleep → Gemini → Router → Google Sheets.

## Results (10 public profiles)
| Segment | Count | Example |
|---|---|---|
| Sales follow-up (7+) | 3 | LLM engineer at an insurance company, engineer at a payments startup |
| Nurture | 7 | Big-tech engineer (5), AI builders with no company listed (4-6), students (2) |

## What went wrong, and the fixes
- **High score with no company.** A strong AI developer with no company listed scored 9. Fix: if the company is unknown, the score can't go above 6.
- **Three profiles went missing.** The LLM put double quotes inside text values, which broke the JSON, so the score never reached the router. Fix: a no-double-quotes rule, plus a fallback route.
- **Scores in the middle shift between runs.** One profile scored 7, then 5. Scores of 5-7 should go to a quick human check instead of trusting one number.

## Files
- `prompt.md`: the scoring prompt
- `blueprint.json`: the Make scenario. Import it into Make, connect your own Google Sheets and Gemini accounts, and replace `YOUR_SPREADSHEET_ID` with your sheet.

Profile names are left out of this repo on purpose. The demo used public GitHub data only, and no one was contacted.
