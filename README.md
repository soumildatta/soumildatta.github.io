# soumildatta.github.io

Source of my personal website, https://soumildatta.github.io. Plain HTML, CSS and JavaScript, served by GitHub Pages without a build step.

- `content/*.yml`: news, publications, awards, service and teaching text on the home page
- `index.html`, `cv/`, `teaching/`: the pages
- `assets/`: styles and scripts
- `tools/prerender.py`: writes the `content/` text into `index.html`, so it is readable without JavaScript

After editing a file in `content/`, run `python3 tools/prerender.py` (needs PyYAML).

Preview locally with `python3 -m http.server 8000`.
