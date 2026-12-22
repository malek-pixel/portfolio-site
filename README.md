# portfolio-site

A static portfolio page, hosted on Vercel. There is no build step or package manager.

- `index.html` the page and its content
- `support.js` the runtime that renders it, using React from unpkg (pinned, with integrity hashes)
- `img/` images
- `vercel.json` security and cache headers

To preview it, serve the folder with any static server, for example `python3 -m http.server`.

`support.js` needs `'unsafe-eval'` in the Content-Security-Policy, so do not remove it without
replacing the runtime.
