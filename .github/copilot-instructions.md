# Repository overview

This is a static GitHub Pages site. `index.html` contains the page markup, styles, and browser JavaScript. `.github/workflows/pages.yml` publishes the repository root to GitHub Pages from `main`.

# Build, test, and lint

There are no build, test, or lint commands configured.

# Architecture

The page displays OASA bus arrivals in “From home”, “From gymnastics”, and “From Lagonisi” groups, defined in `index.html`. Each group loads only when its own refresh button is clicked. For each place it requests the closest stop, routes for that stop, and current arrivals, then renders stop and bus rows. The OASA API does not provide browser CORS headers, so requests go through the public Jina Reader relay at `r.jina.ai`; its `Markdown Content:` response section contains the API JSON.

# Repository conventions

- Keep the page self-contained in `index.html`; there is no framework or package manager.
- `getClosestStops` uses latitude as `p1` and longitude as `p2`, matching the current OASA API behavior.
- Keep the Pages artifact rooted at the repository root.
