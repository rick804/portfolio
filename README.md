# Gairick Bhattacharjee Portfolio

Static portfolio site: one `index.html` plus an `images/` folder. No build step.

## Publish on GitHub Pages

1. Create a free GitHub account and a new public repository named `<your-username>.github.io`.
2. Upload `index.html`, `README.md` and the `images` folder (Add file → Upload files), then commit.
3. In the repository, open Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After about a minute the site is live at `https://<your-username>.github.io`.

## Editing

- Text lives directly in `index.html`, one section per project.
- Machining gallery photos are listed in the `photos` array near the bottom of `index.html`.
- The resonance chart is drawn from the two frequencies in the script (`B` and `O`, in kHz).
- Add images to `images/` and reference them as `images/name.jpg`.

## Favicon

Put a `favicon.ico` file in the root folder, next to `index.html`. The page already links to it (`<link rel="icon" href="favicon.ico">`), so browsers pick it up automatically.
