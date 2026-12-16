# Picnic Protocol — A Tiny 3D Story

A short browser-based 3D story game inspired by the supplied Gemini conversation and picnic image. It turns the uncanny coincidence, the photo-booth figure, and the family picnic into a gentle mystery with a grounded resolution.

## Play locally
Open `index.html` through a local web server (ES modules/CDN imports may not work from `file://`). For example, run `python3 -m http.server` in this folder and visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create or open a GitHub repository.
2. Upload `index.html`, `README.md`, and the `assets` folder.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the Pages URL GitHub provides.

Three.js is loaded from jsDelivr, so players need an internet connection. The included picnic image is kept as a project reference asset; the game scene itself is built in 3D.
