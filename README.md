# ritamraha.github.io

Source of Ritam Raha's academic homepage, <https://ritamraha.github.io>.
Built with Jekyll 4 and [jekyll-scholar](https://github.com/inukshuk/jekyll-scholar)
(publications are generated from `bibs/ref.bib`). Based on the academic template by
[Spencer Bryngelson](https://github.com/sbryngelson/sbryngelson.github.io) (MIT).

## Branches

- `source`: everything you edit. Pushing here builds and deploys the site.
- `master`: the old hand-copied build output. No longer needed once Pages
  is set to deploy from GitHub Actions (see below).

## Editing

| What | Where |
|---|---|
| Homepage text | `_pages/home.md` |
| Name, links, education | `_data/pi.yml` |
| Publications | `bibs/ref.bib` (PDFs in `papers/`) |
| Talks | `_data/talks.yml` (slides in `slides/`) |
| Service, teaching, misc | `_pages/service.md`, `_pages/miscellaneous.md` |
| Footer addresses | `_data/footer.yml` |
| Navbar entries, SEO settings | `_config.yml` |
| CV | `cv/cv.pdf` (only the PDF is published) |

## Preview locally

Needs Ruby 3.2 or newer.

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

## Deploy

`.github/workflows/deploy.yml` builds the site and publishes it to GitHub Pages
on every push to `source`. One-time setup: repository **Settings → Pages →
Build and deployment → Source: GitHub Actions**.

Large files: keep videos out of git (GitHub warns above 50 MB per file);
link to YouTube/Vimeo or a GitHub Release asset instead.
