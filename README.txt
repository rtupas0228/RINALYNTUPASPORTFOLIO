RINALYN TUPAS — PROFESSIONAL PORTFOLIO

This archive contains the current four-page static website and its styling and downloadable public résumé.

GITHUB / CLOUDFLARE PAGES
1. Extract this archive.
2. Upload the dist folder and README to the root of a GitHub repository. Keep dist/assets intact.
3. Connect the repository to Cloudflare Pages.
4. Use these build settings:
   Framework preset: None
   Production branch: main
   Build command: exit 0
   Build output directory: dist
5. Save and deploy. View the resulting Pages URL.

To preview locally, use a static web server serving dist as its root, for example:
python -m http.server 8000 --directory dist
Open http://localhost:8000/ in your browser.

The current ChatGPT-hosted website is separate; updates to this repository will not sync automatically.
