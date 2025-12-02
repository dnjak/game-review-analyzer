# video game review analyzer — MVP

## What It Does
a 1 page web app that analyzes a pasted game review and displays:
- outlook: Positive / Neutral / Negative
- specifics: Bug/Crash, Performance, Gameplay, Balance, Story, UI/Controls, etc.

## How to Use
1. open `index.html` in your web browser (double click file). no install needed.
2. paste a review into the textarea.
3. click "analyze review" (or press ctrl enter).
4. see the sentiment and tags appear below.

## Files Included
- `PRD.md` - product requirements document 
- `index.html` — the single-file application
- `PROTOTYPE_TESTING.md` — template to record tests of ai generated prototypes
- `ITERATION_LOG.md` — log for iterations and fixes
- `README.md` — this file

## How I Built It (short)
- built a single page HTML app with embedded CSS and JS.
- used simple keyword based logic instead of external models to keep it self contained.

## Out Of Scope
- replace keyword engine with a real model that can understand language
- add batch analysis and csv export
- add dashboard with charts for trends
- save analyzed reviews in localStorage or a backend

## Deployment (GitHub Pages)
see `DEPLOY.md` for step by step instructions to host on github pages.
