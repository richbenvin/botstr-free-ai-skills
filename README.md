# Botstr — Free Sample AI Skills

**Stop re-briefing your AI every day.** A *skill* is a reusable instruction package (a `SKILL.md` file plus references and templates) that teaches your AI agent how to do one job properly — the same way, every time. Write the instructions once. The agent follows them forever.

This repo contains **5 complete, working skills** from the [Botstr AI Skills Library](https://botstr.massdensity.com/), free to use. If they save you time, the full library has 300.

## The 5 free skills

| Skill | What it does |
|---|---|
| [SOP Generator](skills/sop-generator/) | Turns a rough process description into a clean, step-by-step standard operating procedure |
| [Email Writing Assistant](skills/email-writing-assistant/) | Drafts business email in your voice — requests, follow-ups, hard conversations |
| [Business Idea Validator](skills/business-idea-validator/) | Stress-tests an idea against market, cost and competition before you spend a dollar |
| [AI Automation Auditor](skills/ai-automation-auditor/) | Finds the repetitive work in your week and ranks what to automate first |
| [Personal Productivity Planner](skills/personal-productivity-planner/) | Turns a brain-dump into a prioritized day plan your agent can run |

Each skill folder contains `SKILL.md` (the instructions), a `README.md`, references with test cases, and an output template.

## How to use a skill

1. Copy the skill folder into your agent's skills directory (for Claude-based agents and other SKILL.md-compatible runtimes), **or**
2. Paste the contents of `SKILL.md` into your AI chat as standing instructions, **or**
3. Load the folder into any agent framework that supports skill/instruction files.

Then just ask for the job: *"Run the SOP generator on this process…"* — the skill handles the structure, the questions and the output format.

## The full library

| Tier | Skills | Price | Gumroad | PayHip |
|---|---|---|---|---|
| Starter Kit | 10 | Free | [Get it](https://massdensity.gumroad.com/l/botstr-starter-kit) | [Get it](https://payhip.com/b/htfol) |
| Business Toolkit | 50 | $47 | [Get it](https://massdensity.gumroad.com/l/botstr-business-toolkit) | [Get it](https://payhip.com/b/rW6ux) |
| Professional Edition | 120 | $97 | [Get it](https://massdensity.gumroad.com/l/botstr-professional) | [Get it](https://payhip.com/b/YdheI) |
| AI Skills OS | 300 | $197 | [Get it](https://massdensity.gumroad.com/l/botstr-complete-os) | [Get it](https://payhip.com/b/NkdEi) |

Full showcase: **[botstr.massdensity.com](https://botstr.massdensity.com/)**

## A note on safety

Every Botstr skill is plain, readable text — no code that phones home, no hidden instructions. Read any `SKILL.md` before you run it; that's the point of the format. (Why this matters: researchers recently found hundreds of malicious agent skills in public registries. Inspectable instructions are the defense.)

## License

The 5 sample skills in this repo are free for personal and commercial use. Please don't redistribute them as a competing pack. The paid library tiers are licensed per buyer.

---
Built by [Mass Density](https://www.massdensity.com/) · Questions and skill requests welcome in Issues.
