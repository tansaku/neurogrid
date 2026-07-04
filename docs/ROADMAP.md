# Neurogrid site roadmap

## Phase 1 — Shipped in prototype

- [x] Static Jekyll site structure  
- [x] Home, community, podcast, book-guest, membership placeholder  
- [x] YAML-driven copy (`_data/community.yml`, `_data/podcast.yml`)  
- [x] Calendly embed hook (config-driven)  
- [x] Mailto fallbacks when Calendly / listen links unset  

## Phase 2 — Content & launch

- [ ] Real podcast listen URLs (Spotify, Apple, RSS)  
- [ ] Calendly event live + URL in `_config.yml`  
- [ ] Community join path decided (email vs invite link)  
- [ ] Push to GitHub; point `www.neurogrid.com` DNS at Pages  
- [ ] Retire or redirect old www content  

## Phase 3 — Membership (no custom backend required)

Static site stays static; add a **hosted checkout**:

| Approach | Effort | Notes |
|----------|--------|-------|
| Stripe Payment Link (subscription) | Low | Button on `/membership/` → Stripe hosted page |
| Lemon Squeezy | Low | Similar; good for digital memberships |
| Stripe + Zapier → Slack invite email | Medium | Semi-automated onboarding |

Set `join.application_url` in `_data/community.yml` when checkout exists. Community access remains **application-only** — see root [`spec.md`](spec.md).

## Phase 4 — Optional enhancements

- [ ] `_data/roundtables.yml` — upcoming session titles/dates on community page  
- [ ] Default OG image in layout + per-page `image:` front matter  
- [ ] `/press/` or one-sheet PDF for podcast guests  
- [ ] Link to comedy site only if you want cross-promo (not required)  

## Explicit non-goals (for now)

- WordPress or dynamic CMS  
- Built-in payment processing on GitHub Pages  
- Replacing Slack with Circle/Mighty Networks  

---

*Edit as priorities change.*
