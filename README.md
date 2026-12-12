# lakshadeep.github.io

Personal website of Lakshadeep Naik, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll starter (v1.x).

## Run locally

With Docker (no Ruby setup needed):

```bash
docker compose pull
docker compose up
# open http://localhost:8080
```

Or with Ruby 3.3 and Bundler:

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

Changes to `_config.yml` need a restart of the server.

## Where things live

| What                                   | File                                           |
| -------------------------------------- | ---------------------------------------------- |
| Home page text, photo, subtitle        | `_pages/about.md`, `assets/img/prof_pic.jpg`   |
| Publications (and home page selection) | `_bibliography/papers.bib`                     |
| Publication thumbnails                 | `assets/img/publication_preview/`              |
| Research project pages                 | `_projects/`                                   |
| Teaching, service, talks               | `_pages/teaching.md`, `service.md`, `talks.md` |
| CV                                     | `_data/cv.yml`                                 |
| Social links                           | `_data/socials.yml`                            |
| Colours and personal styling           | `_sass/_custom.scss`                           |
| Redirects from old URLs                | `_pages/redirects/`                            |

To add a paper, copy an entry in `_bibliography/papers.bib`. `selected = {true}` puts it on the home page, `preview` sets the thumbnail, and `pdf`, `code`, `video` and `website` add link buttons.

## Deploy

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch. In the repository settings under Pages, the source must be set to "Deploy from a branch" with branch `gh-pages`.

## Local overrides of the theme

`assets/css/main.scss` is a copy of the theme's file with one extra line that loads `_sass/_custom.scss`. Everything else comes from the `al_folio_core` gem.
