# Academic website

Extract the source archive into its own folder. Put the contents at the root of a new GitHub repository owned by Adel. Connect that repository to her Netlify account. The included netlify.toml builds with Hugo 0.146.0 and publishes public/.

Review the biography, summaries and public CV before publishing. To use the custom domain, add it to the Netlify project and follow the DNS instructions for that domain at the registrar. Check both the bare domain and www over HTTPS.

For local changes run hugo server. Edit layouts/index.html for the biography, data/papers.toml for papers and static/style.css for styling. Replace the PDF in static with a public copy using the same filename. Run hugo --minify for a production build.
