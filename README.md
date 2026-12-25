<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Today, your way

One same-day order that changes with your day. Approve swaps from a photo, move pickup when plans move, get a two-minute Drive Up, and add the thing you forgot at no extra cost.

**Unofficial concept.** Not affiliated with, or endorsed by, Target. No Target logos or brand assets are used. The interface is designed in the spirit of Target's public design language. The people, stores, prices and times in the prototype are fictional.

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype, one self-contained HTML file |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Desktop shows a phone frame; screens 600px wide or less open full screen.
- `app/?embed=1`: used inside the story page. The page's "Follow Priya's Saturday" steps drive it through `postMessage` (same origin only).
- `app/?view=1..5`: opens a moment of the day (9:00, 11:30, 1:00, 2:40, 3:30).

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.
