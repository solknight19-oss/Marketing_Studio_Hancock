Walk the user through standing up the Hancock Marketing Studio from this folder, start to finish.

Read `CLAUDE.md` and `HANCOCK_SETUP_RUNBOOK.md` in this folder first, then guide the runbook conversationally, one part at a time:

1. Ask where they are in the process (nothing yet / accounts made / repo pushed / deployed but broken) and start from there — don't recite steps they've finished.
2. **Part 1 (accounts):** they create GitHub, Render, and API-key accounts themselves — you cannot create accounts or handle passwords/keys. Point them at the right signup pages and wait. Keys are pasted into Render's dashboard by them, never into this chat.
3. **Part 2 (GitHub):** do this for them — create a **private** repo under their GitHub account/org, set it as this folder's remote, and push. Confirm the repo shows Private before moving on.
4. **Part 3 (Render):** guide them through Blueprint deploy from `render.yaml`, filling the sync:false env vars, and the optional `carrier_batch.csv` secret file. Watch the deploy with them.
5. **Part 4 (verify):** check `/healthz` yourself, then have them log in with a @hancockclaims.com email and meet Chad. Report any feature that declares itself offline — honestly, never papering over a broken feed.

Rules that override convenience: everything in `CLAUDE.md`'s hard-rules list, especially — never echo or commit a key, never commit carrier data, and every push after the first one is a production deploy that needs the user's explicit go-ahead.
