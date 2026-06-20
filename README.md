# Portfolio for github.com/Adenuga-Adeyemi

This is a minimal static portfolio that pulls profile data and repositories from the GitHub API for `Adenuga-Adeyemi`.

Files added:
- [index.html](index.html)
- [assets/styles.css](assets/styles.css)
- [assets/script.js](assets/script.js)

Interactive features added:
- Search repositories by name/description (`search` input)
- Filter by language (dropdown)
- Sort by stars / recently updated / name (dropdown)
- Caching of GitHub API responses in `localStorage` (1 hour TTL)
- Debounced search for better responsiveness
- Accessibility improvements: skip link, ARIA labels, focus styles
- Visual polish: hover, transitions, and lazy-loading avatar

Run locally:
```bash
# from the project root
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Deploy: Drop these files into a GitHub Pages branch or any static host.

Automatic deploy with GitHub Actions

This project includes a workflow at `.github/workflows/deploy.yml` that will publish the repository root to GitHub Pages whenever you push to the `main` branch.

Quick steps to publish from your machine:

```bash
# create a new repo on GitHub (e.g. "portfolio") or use an existing one
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
# use HTTPS or SSH remote URL depending on your setup
git remote add origin https://github.com/Adenuga-Adeyemi/portfolio.git
git push -u origin main
```

Notes:
- The workflow uses the built-in `pages` permissions; no extra secrets are required.
- The site URL will be `https://<your-username>.github.io/<repo-name>/` unless you publish to a repository named `<your-username>.github.io` (user site).

