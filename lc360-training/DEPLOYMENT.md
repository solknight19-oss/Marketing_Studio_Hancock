# LC360 Calibration Deployment

Render service: `hancock-lc360-calibration` (Docker, root directory `lc360-training`, health check `/healthz`).

Render service URL: `https://hancock-lc360-calibration.onrender.com`

This folder is a static training site served by `server.py`. It needs no database or API keys.

- `index.html` holds the steps, questions and sample answers.
- `shots/` holds the LC360 screens, one per step.
- `photos/` holds the home photos used as answer evidence.
