# Jiarui Zhang's Academic Homepage

Personal academic website for **Jiarui Zhang** (Incoming M.S. Student at [HCP Lab](https://www.sysu-hcp.net/), Sun Yat-sen University), built with **[al-folio](https://github.com/alshedivat/al-folio)** and hosted on GitHub Pages at [https://jrookie2005.github.io](https://jrookie2005.github.io).

## Site Structure

- `_config.yml` — Core site settings, metadata, and theme options.
- `_pages/` — Site pages (`about.md`, `publications.md`, `projects.md`, `cv.md`, `blog.md`).
- `_bibliography/papers.bib` — Publications and preprints.
- `_news/` — Latest announcements timeline displayed on the homepage.
- `_projects/` — Standalone open-source and engineering projects.
- `_posts/` — Blog and research notes (`YYYY-MM-DD-title.md`).
- `_data/cv.yml` & `assets/pdf/Jiarui_Zhang_CV.pdf` — Web CV and single-page English PDF CV (LaTeX source at `assets/pdf/Jiarui_Zhang_CV.tex`).
- `_data/socials.yml` — Email, Google Scholar, GitHub, and CV links.

## Local Preview

```bash
bundle exec jekyll serve --port 4000 --livereload
```

Then open `http://localhost:4000` in your browser.

## Deployment (GitHub Pages)

Push to `main` on `Jrookie2005/Jrookie2005.github.io`. The GitHub Actions workflow (`.github/workflows/deploy.yml`) automatically builds and publishes `_site` to the `gh-pages` branch. In repository **Settings → Pages**, make sure the source branch is set to **`gh-pages`**.
