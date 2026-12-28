# Purrnoir website

One-page studio site. Plain HTML and CSS, no build step.

- Text and links: `index.html`
- Look: `style.css`
- Team pictures: replace `assets/team/<name>.webp` (512 x 512) with a photo of the same name
- Event photo: `assets/img/fair.webp`
- Press kit: `press/purrnoir-press-kit.zip`

Preview: run `python -m http.server 8000` in this folder and open http://localhost:8000

Publish: GitHub Pages, Settings > Pages > Deploy from a branch > `main` / root.
The site address is https://aleql.github.io/purrnoir/. If it moves, change the `og:image` address in `index.html`.

Fonts: Anton and Barlow Semi Condensed, SIL Open Font License (see `assets/fonts`).
