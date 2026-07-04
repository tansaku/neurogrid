# Neurogrid (www.neurogrid.com)

Prototype static site for the **Python & AI Leadership Community** and **AI Leadership Podcast**.

**Stack:** GitHub Pages + Jekyll (`jekyll-theme-midnight`), custom layout — same approach as the comedy site repo.

## Local preview

```bash
cd neurogrid
jekyll serve
```

Open **http://127.0.0.1:4000** (use `--livereload` if you want auto-rebuild on save).

Requires Jekyll installed (`gem install jekyll` if needed).

## Edit content

| What | Where |
|------|--------|
| Site email, Calendly, membership URL | `_config.yml` |
| Community copy & join CTA | `_data/community.yml` |
| Podcast copy & listen links | `_data/podcast.yml` |
| Page structure | `index.md`, `community.md`, `podcast.md`, `book-guest.md`, `membership.md` |
| Styles | `assets/css/custom.css` |

## Docs

- [`docs/SITE-SPEC.md`](docs/SITE-SPEC.md) — architecture, config, deploy checklist  
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — membership & later phases  

## Deploy

`CNAME` is set to `www.neurogrid.com`. Push to a GitHub repo with Pages enabled; see SITE-SPEC for DNS steps.
