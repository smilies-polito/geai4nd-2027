# GEAI4ND 2027 – Special Track website

Website of the **GEAI4ND 2nd Edition** special track (Generalizable & Explainable AI for the Care Continuum of Neurodegenerative Diseases) at **IEEE CBMS 2027**, Rome, 23–25 June 2027.

Static single page (`index.html`), no build step, ready for GitHub Pages.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `geai4nd-2027`), public.
2. Upload the whole folder (`index.html`, `favicon.svg`, `.nojekyll`, `img/`, this `README.md`) to the root of the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "GEAI4ND 2027 special track website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/geai4nd-2027.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)` → **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/geai4nd-2027/`.

Optional: to use a custom domain, add a `CNAME` file containing the domain and configure DNS as described in the GitHub Pages docs.

## Before going live

- [ ] Replace the placeholder contact e-mail in the footer (search for `TODO` in `index.html`).
- [ ] Add the submission-system link once CBMS 2027 opens submissions (section `#submission`).
- [ ] Update the journal special-issue status (section `#journal`) as discussions with BMJ Digital Health & AI progress.
- [ ] Add the co-chairs' photos to `img/` as `amprimo.jpg`, `relton.jpg`, `wong.jpg`, `ferraris.jpg` (square, at least 200×200 px). Until a file is there, the card shows the initials.
- [ ] Optionally add Google Scholar / LinkedIn links for the co-chairs (section `#organizers`).

## Editing

All content and styles are in `index.html`. Colours (CSS variables at the top of the `<style>` block) follow the CBMS 2027 website: navy `#1A233C`, teal `#5AC2C6`, blue `#00329B`, font Open Sans.

## Credits

Hero photo: *Sant'Angelo bridge, dusk, Rome, Italy* by Jebulon, [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sant%27Angelo_bridge,_dusk,_Rome,_Italy.jpg), CC0 1.0 (public domain).
