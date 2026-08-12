# Hancock Marketing Studio

This folder is the complete, self-contained **Hancock Marketing Studio** — a marketing intelligence and content platform for Hancock Claims Consultants, built by Ryan Knight (AVP, Business Development). It runs as a single Python server (no packages to install) and deploys to Render as a Docker container.

**If you are a Claude reading this for the first time:** you are holding the whole product. Your job is to help the person in front of you run it, deploy it, and use it — start with `HANCOCK_SETUP_RUNBOOK.md`, or have them type `/setup-studio`.

---

## Hard rules — these are Hancock business rules, not technical preferences

1. **Never name an individual carrier** in any content the Studio produces or that you draft — no ads, posts, articles, or emails naming a carrier. Use aggregate proof only: 200+ carriers, 250,000 inspections/year, 93% documentation accuracy.
2. **Never invent a number, statistic, or turnaround time.** If a figure isn't in the approved set above, write `[NEEDS REAL FIGURE]` and keep going. Hancock sells defensibility; a fabricated figure is a business risk.
3. **Adjusters are who we serve, never the problem we solve.** Hancock assists carrier partners and their adjusters. Never position Hancock as replacing or outperforming an adjuster. The 93% figure means "the adjuster receives everything needed to write the estimate directly" — never "our files beat theirs."
4. **Nothing sends without a human's explicit approval** — no email, post, or message goes out on its own. Draft, show, stop.
5. **A git push to this repo is a production deploy.** Never push without the owner's explicit go-ahead.
6. **Never print, echo, or commit an API key** — not even partially. Keys live only in Render environment variables (or local gitignored files). The `.gitignore` already excludes them.
7. **Never report an error as a quiet result.** A broken feed is reported as broken, not as "no news today."
8. **Never commit carrier or adjuster data to this repo.** Private data reaches the live site only via a Render **secret file** (`/etc/secrets/carrier_batch.csv`).

---

## What's in the box

| Piece | What it is |
|---|---|
| `server.py` | The entire backend — Python standard library only, serves everything on port 8765 |
| `Hancock_Marketing_Studio.html` + `studio-live.js/css` | The Studio interface: Industry Radar, Social Pulse, Content, Storm Watch, service tabs |
| Chad (`chad-widget.js`, wired in server.py) | The AI teammate — greets, briefs, drafts, answers. Built for the Hancock team |
| `HCC_Email_Automation_Studio.html` | Carrier email sequence tool (BD SOP: 6 sequences, 10 templates) |
| `data/` | The intelligence feeds (radar, pulse sweeps, content plays, weekly long-form) — refreshed by scheduled research sweeps, shipped via git |
| `render.yaml` | The complete deployment recipe — Render rebuilds the whole service from this one file |
| `Dockerfile` | Container definition (Render uses it automatically; you never run Docker by hand) |
| `HANCOCK_SETUP_RUNBOOK.md` | **Start here** — step-by-step from zero to live site |

## Running it locally (to try it before deploying)

```
python3 server.py
```

Then open `http://localhost:8765`. No installs, no packages — Python 3.11+ is the only requirement. Without API keys set, AI features politely report themselves offline; the interface and data feeds still work.

## Access model

The live site only accepts **@hancockclaims.com** email logins (`ALLOWED_EMAIL_DOMAIN`). Login codes are emailed via Resend.

## Things this Claude should know before helping

- **The intelligence feeds go stale without their newsroom.** The `data/` files are produced by scheduled research sweeps on the maintainer's machine and pushed via git. The Studio shows an honest amber "stale" banner past 24h — that banner is a feature, not a bug. Never fake freshness.
- **Static files must be in server.py's allowlist** (search for the static allowlist near the bottom) or they 404 on the live site. New data files have been bitten by this twice.
- The env var names the service needs are all in `render.yaml`. Key values come from the company's own accounts — never ask anyone to paste a key into chat.
