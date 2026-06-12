# ashish.exe — vibe check

A single-file, swipeable dating profile site. Tinder mechanics, real photos, zero small talk.

## What's inside

`index.html` — that's everything. HTML, CSS, JS, and all 5 photos (base64-embedded). ~750 KB, no dependencies, no build step.

## Run it

Open `index.html` in any browser. Done.

## Deploy

- **Netlify / Vercel** — drag the file into the dashboard
- **GitHub Pages** — push to a repo, enable Pages in settings

Keep the filename `index.html` so it serves as the homepage.

## The deck

7 cards, swiped in order:

1. Hero — Tattoos. Guitar. Code.
2. Octopus — exhibit A
3. Tattoo closeup — 27 and counting
4. The essentials — coffee, guitar, gym
5. Bear mascot — night out, documented
6. Cat — the fine print
7. CTA — Instagram + WhatsApp

Swipe by dragging, the ✕ / ♥ buttons, or arrow keys. Right swipes are counted and the final card's message reacts to the score (`restack()` in the script holds those lines).

## Edit it

Open `index.html` and search for:

- **Contact links** — `instagram.com/` and `wa.me/` in the CTA card
- **Card copy** — plain HTML inside each `.card`, above the `<script>` tag
- **Photos** — each `<img>` uses a base64 data URI; swap the URI to change a photo
