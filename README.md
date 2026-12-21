# Course Materials Hub

**Every course folder, in one place, a search away.**

A free Progressive Web App giving Computer Engineering students at the University of Sharjah centralized access to course materials, hosted via Google Drive.

**Live app:** https://linksforall.netlify.app

![Searching for a course, filtering by subject and ticking off courses in the study plan](docs/tour.gif)

## The problem

It's the night before an exam and you need the past papers. Are they in a group chat? An email? A Drive link someone sent last year?

This app puts all of it behind one search box. It's free, and made for the sake of Allah.

## Features
- **Course Drive** — 44 courses across categories (Core, Advanced, Lab, Math, General), with search and filtering
- **Eng. Ahmed Videos** — video lecture library, with folders for 7 courses
- **Community Wall** — student discussion space
- **Private Tutoring** — booking section for 1:1 sessions
- **My Study Plan** — personal study planner: tick off courses, watch your credit hours grow, and download the plan as a PDF

| 44 courses to search and filter | Video lectures by course |
|---|---|
| ![The home page with search, filters and course cards](docs/home.png) | ![The video tab with lecture folders](docs/videos.png) |

## Works like an app, even with bad Wi-Fi

- Installable PWA (`manifest.json`)
- Custom service worker (`sw.js`) with a mixed caching strategy:

| What you open | Strategy | What that means for you |
|---|---|---|
| HTML/navigation requests | Network-first (always serves the latest content) | New course links show up at once |
| Same-origin assets | Cache-first (fast repeat loads) | Pages open faster the second time |
| Third-party assets | Stale-while-revalidate | Fonts and scripts load now and update quietly |

- Hosted on Netlify

**A bug worth remembering:** the service worker saves a list of files for offline use. Originally, if just one of them was missing, the browser threw away the whole thing, and offline mode silently stopped working. Now each file is saved on its own, so one missing icon can't break the rest.

## Files
- `course-hub.html` — main application
- `index.html` — redirects to `course-hub.html`
- `manifest.json` — PWA manifest
- `sw.js` — service worker
- `docs/` — pictures for this README

## Run it locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`. The course links, study plan and pages need no
setup. The community wall and study plan sync use Firebase Firestore; to use
your own project, replace the `cfg` object in `course-hub.html`.
