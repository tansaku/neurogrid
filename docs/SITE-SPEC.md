# Neurogrid site spec

**Domain:** `www.neurogrid.com` (replaces outdated www content)  
**Stack:** GitHub Pages + Jekyll (`jekyll-theme-midnight`) + custom layout/CSS — same pattern as [comedy.neurogrid.com](https://comedy.neurogrid.com).

**Purpose:** A fast, maintainable brochure site for two offerings:

1. **Python & AI Leadership Community** — Slack + Zoom round tables  
2. **AI Leadership Podcast** — listen links + Calendly for guest booking  

Recurring **membership** is documented but not implemented on-site yet (placeholder page + config hook).

---

## Pages

| Path | File | Role |
|------|------|------|
| `/` | `index.md` | Hero + two pillar cards (community / podcast) |
| `/community/` | `community.md` | Community detail, join CTA |
| `/podcast/` | `podcast.md` | Show description + listen links |
| `/book-guest/` | `book-guest.md` | Calendly embed + guest expectations |
| `/membership/` | `membership.md` | Future paid access; register interest meanwhile |

---

## Editable content (YAML)

### `_config.yml` (site-wide)

| Key | Purpose |
|-----|---------|
| `title`, `description`, `url` | Branding + SEO (`url` must be `https://www.neurogrid.com` for production) |
| `contact_email` | Mailto fallbacks (join, membership interest, book without Calendly) |
| `calendly_url` | Embed URL for guest booking iframe (see Calendly section) |
| `membership_url` | Future Stripe / Lemon Squeezy checkout link |

### `_data/community.yml`

Community title, tagline, intro, `what_you_get` list, cadence, join mode (`email` vs `link`), optional `invite_url`.

### `_data/podcast.yml`

Podcast title, tagline, description, `listen` URLs (Spotify / Apple / RSS), guest copy and expectations.

---

## Includes

| Include | Used on |
|---------|---------|
| `home-pillars.html` | Home |
| `community-content.html` | Community |
| `podcast-content.html` | Podcast |
| `listen-links.html` | Podcast (and anywhere listen links needed) |
| `calendly-embed.html` | Book a guest |

---

## Calendly setup

1. Create an event type in Calendly (e.g. “Podcast guest — 45 min”).  
2. In Calendly: **Share → Add to website → Inline embed** — copy the embed URL.  
3. Set in `_config.yml`:

```yaml
calendly_url: "https://calendly.com/YOUR_HANDLE/podcast-guest?embed=true"
```

Until set, `/book-guest/` shows a placeholder and mailto fallback.

---

## Local preview

```bash
cd /path/to/neurogrid
jekyll serve
```

Open http://127.0.0.1:4000

---

## Going live (GitHub Pages)

1. Create a GitHub repo (e.g. `neurogrid` or `www.neurogrid.com`).  
2. Push this directory; ensure `CNAME` contains `www.neurogrid.com`.  
3. **Settings → Pages** — deploy from `main`, root `/`.  
4. DNS at your registrar: `CNAME` record `www` → `<user>.github.io` (or org pages host).  
5. If apex `neurogrid.com` should redirect to `www`, configure at DNS/host (optional).  
6. Set `url: https://www.neurogrid.com` in `_config.yml` before production builds.

---

## What this site does *not* do (by design)

- Process payments (link out to Stripe / Lemon Squeezy when ready)  
- Auto-provision Slack (manual or Zapier later)  
- Host podcast audio (links only)

See `docs/ROADMAP.md` for membership and automation options.

---

## Copy TODOs for Sam

- [ ] Confirm official **podcast title** and add listen URLs in `_data/podcast.yml`  
- [ ] Add **Calendly** URL to `_config.yml`  
- [ ] Confirm **community join** flow (email vs Slack invite link) in `_data/community.yml`  
- [ ] Tune hero tagline / intro to match how you pitch the community today  
- [ ] Optional: headshot or logo under `assets/images/` for OG `image:` front matter

*Last updated: prototype scaffold.*
