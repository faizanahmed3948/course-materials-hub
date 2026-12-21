# Course Materials Hub

A free Progressive Web App giving Computer Engineering students at the University of Sharjah centralized access to course materials, hosted via Google Drive.

**Live app:** https://linksforall.netlify.app

## Features
- **Course Drive** — 44 courses across categories (Core, Advanced, Lab, Math, General), with search and filtering
- **Eng. Ahmed Videos** — video lecture library
- **Community Wall** — student discussion space
- **Private Tutoring** — booking section for 1:1 sessions
- **My Study Plan** — personal study planner

## Tech
- Installable PWA (`manifest.json`)
- Custom service worker (`sw.js`) with a mixed caching strategy:
  - HTML/navigation requests: network-first (always serves the latest content)
  - Same-origin assets: cache-first (fast repeat loads)
  - Third-party assets: stale-while-revalidate
- Hosted on Netlify

## Files
- `course-hub.html` — main application
- `index.html` — redirects to `course-hub.html`
- `manifest.json` — PWA manifest
- `sw.js` — service worker

## Run it locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The course links, study plan and pages need no
setup. The community wall and study plan sync use Firebase Firestore; to use
your own project, replace the `cfg` object in `course-hub.html`.
