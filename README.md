# Chanho Kim — Academic Homepage

Personal academic website for **Chanho Kim**, Ph.D. Candidate in High-Energy Astrophysics at Chungbuk National University, built with [al-folio](https://github.com/alshedivat/al-folio) and hosted on GitHub Pages at [https://chkim-astro.github.io](https://chkim-astro.github.io).

## Key Files

- `_config.yml`: Site settings, author name, metadata, and Jekyll Scholar configuration.
- `_pages/about.md`: Landing page bio, profile picture, news, and selected publications.
- `_pages/research.md` & `_projects/*.md`: Research showcase pages and PWN modeling animations.
- `_pages/publications.md` & `_bibliography/papers.bib`: Refereed papers, proceedings, and white papers (BibTeX).
- `_pages/talks.md`: Conference talks, posters, honors, and grants.
- `_pages/cv.md` & `_data/cv.yml`: Web CV and RenderCV PDF source (auto-compiled via `.github/workflows/render-cv.yml`).
- `_data/socials.yml`: Email, ORCID, GitHub, NASA ADS, and CV PDF links.

## GitHub Pages Deployment Settings

1. **Settings → Actions → General → Workflow permissions**: Enable **Read and write permissions**.
2. **Settings → Pages → Build and deployment**: Set Source to **Deploy from a branch**, branch **`gh-pages`**, folder **`/ (root)`**.
3. Push changes to `main`; GitHub Actions (`.github/workflows/deploy.yml`) builds and publishes the site automatically.
