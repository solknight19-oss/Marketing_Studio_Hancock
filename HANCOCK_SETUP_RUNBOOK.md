# Hancock Marketing Studio — Setup Runbook

From zero to your own live Studio. Written for a non-technical operator working with Claude — every step is either "click this in a website" or "ask Claude to do it for you."

**What you'll create:** a Hancock-owned GitHub account (holds the code), a Hancock-owned Render account (runs the site), and your own API keys (power the AI features). About 60–90 minutes end to end, most of it waiting on account signups.

---

## Part 1 — Accounts (you do these; Claude cannot create accounts for you)

### 1. GitHub (the code's home)
- Go to github.com → Sign up. Use a Hancock email, ideally a shared/service one (e.g. `it@hancockclaims.com`) rather than one person's inbox.
- Recommended: create an **Organization** (free) named for Hancock, so the repo belongs to the company, not a person.

### 2. Render (the site's engine)
- Go to render.com → Sign up, ideally "Sign in with GitHub" using the account from step 1 — this links them in one click.
- Add a payment method. The Studio runs on the **Starter** plan (single web service + 1 GB disk).

### 3. API keys (the AI's fuel) — each from the company's own account
| Service | Powers | Where |
|---|---|---|
| Anthropic | All AI drafting + Chad | console.anthropic.com → API keys |
| ElevenLabs | Chad's voice | elevenlabs.io |
| Resend | Login emails + sending | resend.com (must verify the hancockclaims.com sending domain with IT) |
| DataForSEO | Live SEO keyword data | dataforseo.com (pay-as-you-go) |
| fal.ai | Image/video generation | fal.ai |

Keep keys in a password manager. **Never paste a key into a chat with Claude** — keys go directly into Render's dashboard (Part 3, step 3).

---

## Part 2 — Put the code in Hancock's GitHub

Ask your Claude:

> "Push this Studio folder to our new GitHub as a **private** repository."

Claude will create the repo (private!), connect this folder to it, and push. If Claude asks for authentication, GitHub's website will walk you through approving it — that's normal.

✅ **Check:** the repo appears at github.com under the Hancock account, marked **Private**.

## Part 3 — Deploy on Render

1. In Render: **New → Blueprint**, select the repo from Part 2. Render reads `render.yaml` and builds the whole service automatically — Docker container, disk, health check, all of it.
2. Render will prompt for the env vars marked "sync: false". Paste each key from Part 1 directly into Render's fields:
   - `ANTHROPIC_API_KEY`, `ELEVENLABS_API_KEY`, `RESEND_API_KEY`, `ADMIN_PASSWORD` (invent a strong one), and `DATAFORSEO_AUTH` + `FAL_KEY` if using those features.
3. If the Studio uses a private carrier list: in the service's **Environment → Secret Files**, add `carrier_batch.csv` (get the current file from Ryan directly — it is never in the code).
4. Click deploy and wait for "Live".

✅ **Check:** open `https://<your-service>.onrender.com/healthz` — it should answer OK. Then open the site itself and log in with a @hancockclaims.com email (a login code arrives by email via Resend).

## Part 4 — Prove it works

- Log in, open the Studio, confirm the tabs load.
- Say hello to Chad — he should greet you and give a briefing.
- Ask your Claude: *"Check the deployed Studio's health and tell me if any feature reports itself offline."* Anything broken reports itself honestly — that's by design.

---

## Ongoing care (the honest part)

- **The intelligence feeds (Industry Radar, Social Pulse, Content Plays, weekly long-form) are refreshed by scheduled research sweeps on the maintainer's machine and arrive via git pushes.** Your deployment serves whatever data was last pushed. If the Studio shows an amber "stale" banner, the feeds haven't been refreshed — the site isn't broken; the newsroom hasn't run. Until that pipeline is transferred, refreshes come from Ryan.
- **Every git push to this repo redeploys the live site.** Treat pushes like publishing.
- Keys can be rotated any time in each provider's dashboard + Render's Environment tab — no code changes needed.

## If something goes wrong

Tell your Claude what you see (or screenshot it). This folder's `CLAUDE.md` gives it the context to debug. Common first checks: Render's service logs, the `/healthz` endpoint, and whether an env var is missing — Claude knows to look at `render.yaml` for the full list.
