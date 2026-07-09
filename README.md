# Not Applicable

A journal of research questions that are not quite applicable to anything super academic. Edited by Nahee & Alvaro.

## Publishing this on GitHub Pages

1. **Create a new repo** on GitHub — e.g. `not-applicable` (public, since GitHub Pages needs a public repo unless you're on GitHub Pro/Team).
2. **Upload these files** to the repo, keeping the folder structure:
   ```
   index.html
   style.css
   papers/
     ice-tray.html
   ```
   Easiest way: on the repo page, click "Add file" → "Upload files," drag in everything (make sure `ice-tray.html` ends up inside a `papers` folder).
3. **Turn on Pages**: go to the repo's **Settings → Pages**. Under "Build and deployment," set Source to **Deploy from a branch**, branch **main**, folder **/(root)**. Save.
4. Wait a minute, then your site will be live at:
   ```
   https://<your-username>.github.io/not-applicable/
   ```

## Adding a new paper

1. Duplicate `papers/ice-tray.html` and rename it, e.g. `papers/roommate-thermostat.html`.
2. Edit the title, byline, abstract, and section content.
3. Add a new entry to the Table of Contents in `index.html` — copy one `<a class="paper-row">` block, update the link `href`, title, meta, and abstract.
4. Commit and push (or upload again) — the live site updates automatically.

## Structure

- `index.html` — homepage / cover sheet / table of contents
- `style.css` — shared styling for every page
- `papers/` — one HTML file per paper

No build tools, no dependencies — just plain HTML and CSS, so either of you can edit a file directly on GitHub.com without installing anything.
