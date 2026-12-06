# Yuewei Liu's portfolio

Personal portfolio and academic website built with [Academic Pages](https://github.com/academicpages/academicpages.github.io) and hosted on GitHub Pages.

The site is configured to deploy at `https://llliliue.github.io/` from the repository `llliliue/llliliue.github.io`.

## Editing content

- Update site-wide identity and social links in `_config.yml`.
- Edit the home page in `_pages/about.md`.
- Add one Markdown file per project in `_portfolio/`.
- Put public downloads such as a CV in `files/` and images in `images/`.
- Use `WORKLOG.md` for private working notes and `inbox/` for local source material; both are intentionally ignored by Git.

## Local preview

With Docker Desktop running, open PowerShell in this folder and run `docker compose up --build -d`. Visit [the local portfolio](http://localhost:4000). Saved content edits rebuild automatically. After changing `_config.yml`, run `docker compose restart`. To see build messages, run `docker compose logs -f`. To stop the preview, run `docker compose down`.

Install Ruby and Bundler, then run `bundle install` followed by `bundle exec jekyll serve -l -H localhost`. Open `http://localhost:4000`.
