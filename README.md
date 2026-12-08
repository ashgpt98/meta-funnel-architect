# Meta Funnel Architect: from 120 UGC videos to a launch-ready Meta structure

**The brief:** a D2C skincare brand was launching a ₹799 PDRN serum on Meta for women aged 18–45 in India. It had more than 120 creator (UGC) videos and no plan for which video should run where.

**What I did, using AI at every step:**

1. **Reviewed every video with AI.** A Claude skill I wrote ([`video-funnel-mapper`](https://github.com/ashgpt98/ai-marketing-skills/tree/main/skills/video-funnel-mapper)) pulls contact sheets and transcripts with FFmpeg and Whisper. It scores each video for TOFU, MOFU and BOFU, tags the age segment it suits, and flags Meta-policy and ASCI claim issues.
2. **Shortlisted 15 videos** across 3 stages, picking five *different concepts* per stage rather than five variations of one idea.
3. **Designed the account structure** for Meta's Andromeda delivery system: broad targeting, few large ad sets and a creative sandbox. CBO runs on prospecting and ABO on retargeting.
4. **Wrote a 3-week launch and scaling plan** with clear rules for when to pause, promote and scale.

👉 Open `index.html` (or the GitHub Pages link) for the full visual plan.

## What's in the repo

| File | What it is |
|---|---|
| `index.html` | The campaign structure as an interactive one-pager, with an SVG funnel diagram |
| `funnel-mapping-template.csv` | The column set the AI review fills in for every video |
| `README.md` | This case study |

## Key decisions and why

- **Creative is the targeting.** With Andromeda, interest stacking hurts delivery. Diverse creatives find their own audiences.
- **A sandbox ad set** with a minimum spend means new concepts always get tested, without one early winner taking all the budget.
- **A single warm ad set** at launch. Splitting small pools starves the algorithm of data.
- **Compliance built into the process:** claim lines such as "repairs your skin" or "spots gone in 7 days" were flagged and rewritten before launch.

> All brand, creator and performance data has been removed. Video IDs are kept to show how the review sheet connects to the plan.

**Skills shown:** performance marketing · Meta Ads (Advantage+, CBO/ABO, Andromeda) · funnel strategy · AI-assisted creative analysis · ad compliance
