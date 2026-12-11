# ecogpt-tree-counter
Live counter tracking EcoGPT x Trees for the Future toward 1,000,000 trees by 2027 — 638,156 funded so far (63.8%). Dark campaign-style site with a live-updating tree counter, a personal chat-to-tree calculator and a contact page. Plain HTML, CSS and JS.


# 1,000,000 Trees by 2027 — Live Counter

A small, fast static site tracking EcoGPT's reforestation milestone with Trees for the Future: **638,156 trees funded** of the **1,000,000** goal for 2027 — **63.8%**.

## What it does

- **Live counter** — reads `bomen.json` every 30 seconds and animates upward when a new tree is added, with a "+1 tree" flash.
- **Your trees** — enter your chat count and plan to see how many trees you've contributed and how far you are from the next one.
- **Honest numbers** — the total is documented funding, not independently audited; 1,000,000 by 2027 is an ambition, not a guarantee.
- **Contact page** — plain mailto link, no backend.

## Files

- `index.html` — the counter, the calculator and the sources
- `contact.html` — contact page
- `bomen.json` — the current total; edit this to push the counter up

## Run it

Open `index.html` through a local server (e.g. `npx serve`) or deploy to Vercel/Netlify, so `bomen.json` can be fetched.

## Sources

- https://ecogpt.com/about
- https://trees.org/support/corporate-sponsors/ecogpt

Made by maxkiekens | maxkiekens89@gmail.com
