# Static Personal Portfolio (v1)

A simple multi‑page, **static** portfolio using semantic HTML5 and vanilla CSS.

## Pages
- `index.html` — **Home**: hero section, quick highlights, CTAs.
- `about.html` — **About**: short bio and skills cards.
- `projects.html` — **Projects**: a grid of sample projects.
- `contact.html` — **Contact**: static form (no backend).

## Tech
- HTML5: `<header>`, `<nav>`, `<section>`, `<article>`, `<footer>` used throughout.
- CSS: `styles.css` for layout, theming, and responsive design.
- No JS frameworks. One tiny script sets the footer year.

## How to run locally
1. Download this folder and open `index.html` in your browser, or
2. Use a simple server:
   - Python: `python -m http.server 5500` then visit `http://localhost:5500`
   - Node: `npx serve .`

## How to deploy
- **GitHub Pages**
  1. Create a new GitHub repository and push these files.
  2. In repo settings → Pages → Source: select `main` and `/ (root)`. Save.
  3. Wait for the site to build; your URL will appear in the Pages section.

- **Netlify**
  1. Drag‑and‑drop this folder into the Netlify dashboard.
  2. Or connect your GitHub repo and select this project.
  3. Build settings: none needed (static).

## Customize
- Replace `assets/images/logo.png` with your own logo/headshot.
- Edit page titles, text, and projects.
- Tweak colors in `:root` of `styles.css`.

## License
MIT — modify and use freely.
