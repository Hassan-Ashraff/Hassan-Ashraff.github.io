# hassan-ashraff.github.io

The source of my portfolio page: one HTML file, one stylesheet, one self-hosted font. No build step, no JavaScript framework, no external requests.

Live at **https://hassan-ashraff.github.io/**

## Files

- `index.html` — the page
- `styles.css` — all styling
- `fonts/inter-latin.woff2` — Inter, Latin subset, self-hosted

## Editing

- Colours, spacing and type scale are CSS variables at the top of `styles.css`.
- All text lives in `index.html`.

## Preview locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploying

This repository is a GitHub Pages user site: it serves from the `main` branch, root folder, at the address above. Push a change to `main` and Pages rebuilds within a minute or so.
