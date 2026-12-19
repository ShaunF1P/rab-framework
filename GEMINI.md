# RAB Framework - Fast-Context Header

- **Stack**: Zero-dependency static HTML/CSS/JS framework site | **Package Manager**: None (zero npm install) | **Runtime**: Python 3 HTTP server
- **Dev Command & Ports**: `python3 -m http.server 3000 --bind 0.0.0.0` -> `http://localhost:3000`
- **Key Directories**: Root HTML pages (`index.html`, `analytics.html`, `briefing.html`, `bukola-briefing-v2.html`, `bukola-briefing-v3.html`, `leap.html`), `css/`, `js/`
- **Fast Verification**: Serve locally on port `3000` and verify pages load cleanly with zero console errors
- **Vercel Project**: None (static site; also referenced as `frontend/` submodule in `RAB`)
- **Required Env Keys (Names Only)**: None (zero-secret static site; boots immediately)
- **Hard Guardrails**: Never commit `.env*`, secrets, or large binary assets; zero emojis in UI/docs.
