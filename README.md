# Adél Luca Szűcs

The site at [szucsadel.com](https://szucsadel.com/) uses Hugo 0.146.0. Run `hugo server` to preview it locally and `hugo --minify` to build the public folder. Serve the built folder at the root of a web server.

Edit the biography in `layouts/index.html` and the research list in `data/papers.toml`. The homepage features the first two projects. Keep existing paper IDs stable so shared links continue to work. Replace the PDF in `static` with a public copy using the same filename.

Netlify builds main automatically. The manual GitHub workflow requests a retry. The footer displays the build date. EB Garamond is bundled under the SIL Open Font License in `static/fonts`.
