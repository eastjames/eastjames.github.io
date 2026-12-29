# jamesdeast.com

Source for James D. East's academic website, served at <https://jamesdeast.com>.
Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT license, see `LICENSE`).

## Where things live

| What | File |
| --- | --- |
| Home / about | `_pages/about.md` |
| Research | `_pages/projects.md` |
| Publications | `_pages/publications.md`, `_bibliography/papers.bib`, `_bibliography/papersother.bib` |
| Data | `_pages/researchdata.md` |
| CV (PDF) | `assets/pdf/jamesdeast.cv.pdf` |
| Nav bar | `_includes/header.html` |
| Site settings | `_config.yml` |
| Custom styles | `_sass/_base.scss` (bottom of file) |

## Build locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Deploy

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and pushes it to the `gh-pages` branch via `bin/deploy`.
The `CNAME` file sets the custom domain (jamesdeast.com).
