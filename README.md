# THE DAILY BUILD — Shiv Jani's 2026 Archive

A newspaper-style, interactive year-in-review site archiving Shiv Jani's 2026:
two open-source tools shipped, three external contributors in three days,
nine upstream pull requests, and the lessons that came with them.

Built as a submission for the DEV New Year Challenge — *Build Your 2026 Archive*.

## What's inside

- **Front page** — masthead, headline story, and the lesson of the year:
  *"Small, clear issues bring contributors."*
- **Stats strip** — 2 tools shipped · 3 contributors in 3 days ·
  9 upstream PRs open · 5 DEV posts
- **The Year in Print** — a filterable timeline (All / Shipped / Community /
  Contributions / Writing)
- **Featured Stories** — [Localhost Atlas](https://github.com/Jani-shiv/localhost-atlas)
  and [DockWall](https://github.com/Jani-shiv/dockwall), plus the rest of the toolbox
- **The Contributors' Column** — Cr-coder0527, sarthakshetty94, and namanraii
- **The Upstream Wire** — nine open pull requests across Grafana Alloy,
  Kubernetes docs, Elastic docs, and more
- **2027 Outlook** — where the story goes next

## Run it

It's a single self-contained `index.html` — no build step, no dependencies
(Google Fonts with system-font fallback).

```bash
# just open it
open index.html

# or serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

Deploy anywhere static files are served (GitHub Pages, Netlify, Vercel, …)
by publishing this folder as-is.

## Features

- Light "paper" edition and dark "ink" edition toggle
- Timeline filtering, reading-progress bar, animated stat counters
- Responsive, keyboard-accessible, print-friendly
- Respects `prefers-reduced-motion`

## About Shiv

DevOps Engineer from Ahmedabad, Gujarat. Master's in DevOps student, RHCSA,
Elastic User Group Gujarat Chapter Leader.

- GitHub: [Jani-shiv](https://github.com/Jani-shiv)
- DEV: [@jani_712](https://dev.to/jani_712)
- Medium: [@shiv-jani](https://medium.com/@shiv-jani)
- Hashnode: [shivjanitech](https://shivjanitech.hashnode.dev)

## License

[MIT](LICENSE)
