# AGENTS.md

See [README.md](README.md) for what this is and how to run it.

## Layout

- `index.html`: the whole site. CSS is inline in `<style>`, and a small script draws the star background.
- `google9c007889b3941c99.html`: Google Search Console verification file. Do not edit or delete it.

## Conventions

- No build tools, frameworks or dependencies. Keep it one static file. The only external script is GoatCounter analytics, loaded just before `</body>` (dashboard: https://arriba87.goatcounter.com).
- Career entries (`.tl-item`) are listed newest first. The current role is also named in the last sentence of the About bio, so update both together.
- Projects (`article.project`) are numbered by hand in `.proj-num`. Renumber the others when you insert one. Add the `live` class and a `badge-teal` badge for projects with a live demo, and `pub` for published papers.
- To check a change, open the page in a browser. There are no tests.
