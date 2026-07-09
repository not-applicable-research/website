# Contributing

## Adding a New Paper

1. Duplicate `papers/ice-tray.html` and rename the copy with a short, lowercase filename, for example `papers/roommate-thermostat.html`.
2. Open the new file and update the page `<title>`, paper title, byline, abstract, and body sections.
3. Keep the shared links in paper pages as `../style.css` for styles and `../index.html` for the table of contents. These paths work for every paper stored directly inside `papers/`.
4. Open `index.html` and add a matching Table of Contents entry. Copy the existing `<a class="paper-row">` block, then update the `href`, paper number, title, metadata, and abstract.
5. Preview `index.html` in a browser and click the new paper link. From the paper page, click the back link to confirm it returns to the table of contents.
6. Commit and push the changes. GitHub Pages will redeploy the site automatically.
