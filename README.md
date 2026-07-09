# Identity Security Presales Hub

A self-contained web app for presales architects ramping on **SailPoint** and **CyberArk** — structured learning paths (Level 1 → 2 → 3), knowledge quizzes, flashcards, a presales playbook, glossary, and curated source links.

**Live site:** https://sagitta414.github.io/presales-hub/

## Features
- **Leveled learning paths** per vendor: Foundation → Technical Presales (SE) → Solution Architect
- **Test Yourself**: knowledge quizzes (with scoring) and flip-card flashcards
- **Presales Playbook**: discovery questions, objection handling, competitive positioning, 30-second statements
- **Glossary** of key IGA/PAM terminology
- **Resources**: official portals, community, analyst and video sources
- Progress, notes, and quiz scores save automatically in your browser (localStorage)
- Light / dark theme, export your progress as JSON

> Vendor programs reflect mid-2026. Always confirm current course and certification details on the official portals (see the Resources tab).

## Running locally
It's a single static file — just open `index.html` in a browser.

To serve it over `http://localhost` (recommended, for reliable storage):
```
node server.js            # then open http://localhost:8080
# or choose a port:  PORT=8123 node server.js
```

## Structure
- `index.html` — the entire application (HTML + CSS + JS, no build step)
- `server.js` — optional tiny Node static server for local use
