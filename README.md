# SafePkg

**Python Supply Chain Scanner** — check your `requirements.txt` against the OSV vulnerability database before you ship.

![SafePkg Screenshot](https://raw.githubusercontent.com/YOUR_USERNAME/safepkg/main/screenshot.png)

## What it does

Paste any `requirements.txt` and SafePkg scans every package against the [OSV.dev](https://osv.dev) database in real time. Each package gets a risk rating (critical, high, medium, low, safe) with CVE IDs, summaries, and direct links to the full advisory.

No backend. No API key. No data leaves your browser except direct calls to the public OSV API.

## Features

- Real-time package-by-package scanning with live progress
- Severity-ranked results (critical / high / medium / low / safe)
- CVE IDs and summaries pulled directly from OSV
- Drag-and-drop or click-to-upload `.txt` files
- Exportable plain-text report
- Works entirely client-side

## Data source

All vulnerability data comes from [OSV.dev](https://osv.dev), Google's open-source vulnerability database. Covers the full PyPI ecosystem.

## Deploy on Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USERNAME/safepkg)

Or manually:

1. Fork or clone this repo
2. Connect to Netlify
3. Set publish directory to `public`
4. Deploy

No build step required.

## Run locally

```bash
git clone https://github.com/YOUR_USERNAME/safepkg
cd safepkg
# Serve the public/ directory with any static server
npx serve public
# or
python3 -m http.server 8080 --directory public
```

## Stack

- Vanilla HTML/CSS/JS — zero dependencies, zero build step
- [OSV.dev API](https://google.github.io/osv.dev/api/) — free, open, no auth required
- Netlify static hosting

## Part of Skait Labs

Built by [Kevin Ibironke](https://elaraco.netlify.app) under the [Skait Labs](https://github.com/YOUR_USERNAME) security tooling portfolio, alongside:

- [PhishGuard](https://github.com/YOUR_USERNAME/phishguard) — phishing detection platform
- [BreachRadar](https://github.com/YOUR_USERNAME/breachradar) — password breach checker
- [ExtAudit](https://github.com/YOUR_USERNAME/extaudit) — browser extension auditor

## License

MIT
