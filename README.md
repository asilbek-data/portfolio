# Asilbek Zarifov — Portfolio

Single-page portfolio site. Static HTML/CSS/JS, no build step, no dependencies.

## Files
- `index.html` — the whole site (styles and scripts inline)
- `Asilbek_Zarifov_CV.pdf` — linked from the "Download CV" buttons
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Local preview
```
python -m http.server 8000
```
Then open http://localhost:8000

## Deploy
Push to GitHub, then enable Pages (Settings -> Pages -> Deploy from branch -> main / root),
or import the repo at vercel.com.

## Editing content
Everything lives in `index.html`:
- Projects: `<article class="proj rv">` blocks in the `#projects` section
- Education / Experience: `<ul class="tl">` blocks
- Stack: `<div class="sgroup">` blocks
- Colours: the `html[data-theme="dark"]` and `html[data-theme="light"]` blocks at the top of the `<style>`
