# portfolio.asuleiman.com

My portfolio: about, research, projects, repositories and CV.

It runs on Jekyll with the [al-folio](https://github.com/alshedivat/al-folio) theme and deploys to GitHub Pages through `.github/workflows/jekyll.yml` on every push to `main`.

Where things live:

- `about.md`, `publications.md` (research), `projects.md`, `repositories.md`, `cv.md`: the pages
- `_bibliography/papers.bib`: research entries, with preview images in `assets/img/publication_preview/`
- `_data/cv.yml`: the CV page; the full PDF is in `assets/pdf/`
- `_data/repositories.yml`: repositories shown on the site
- `assets/img/projects/`: project screenshots

Run it locally:

```bash
bundle install
bundle exec jekyll serve
```

© 2026 Abdulrahman Suleiman. The al-folio theme is under the MIT license (see `LICENSE`).
