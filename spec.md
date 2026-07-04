# Neurogrid — project spec

**Site:** [www.neurogrid.com](https://www.neurogrid.com) (GitHub Pages + Jekyll)  
**Repo:** `neurogrid` (sibling to `AR-Comedy` comedy site pattern)  
**Contact:** sam@neurogrid.com

Two offerings on one static site:

1. **Python & AI Leadership Community** — vetted Slack + Zoom round tables (grew out of [Rebel AI](https://github.com/ianozsvald) / Ian Ozsvald’s network).
2. **AI Leadership podcast** — interviews with leaders in AI ([Spotify](https://open.spotify.com/show/4O3iu1kBCx4er0jF5LC5Vk), [Apple](https://podcasts.apple.com/gb/podcast/ai-leadership/id1793831352), [RSS](https://anchor.fm/s/100a8af9c/podcast/rss)).

### Audience

| Offering | Who it’s for |
|----------|----------------|
| **Online community** | Anyone who codes professionally on a regular basis — not limited to people in leadership roles. |
| **AI Leadership podcast** | Anyone interested in AI. |

---

## Current state (configured)

| Item | Location | Value / behaviour |
|------|----------|-------------------|
| Calendly (guest booking) | `_config.yml` → `calendly_url` | [calendly.com/sam-neurogrid/ai-leadership-podcast](https://calendly.com/sam-neurogrid/ai-leadership-podcast) (embed on `/book-guest/`) |
| Podcast listen links | `_data/podcast.yml` → `listen` | Spotify, Apple, RSS (see above) |
| Podcast copy | `_data/podcast.yml` | Official show description from feed |
| Community join | `_data/community.yml` → `join.mode: application` | CTAs → `/apply/` until external form URL is set |
| Apply page | `apply.md` → `/apply/` | Email fallback + field checklist; no public Slack invite |
| Contact email | `_config.yml` → `contact_email` | sam@neurogrid.com |
| Membership checkout | `_config.yml` → `membership_url` | Empty — placeholder on `/membership/` |

### Pages

| Path | Purpose |
|------|---------|
| `/` | Hero + community / podcast pillars |
| `/community/` | What you get, cadence, apply CTA |
| `/apply/` | Application instructions (vetted access) |
| `/podcast/` | Show blurb + listen links |
| `/book-guest/` | Calendly embed |
| `/membership/` | Future paid access |

### Edit map

- **Site-wide:** `_config.yml`
- **Community copy:** `_data/community.yml`
- **Podcast copy:** `_data/podcast.yml`
- **Styles:** `assets/css/custom.css`
- **Layout / nav:** `_layouts/default.html`

### Local preview

```bash
cd neurogrid
jekyll serve
```

→ http://127.0.0.1:4000

More detail: `docs/SITE-SPEC.md`, `docs/ROADMAP.md`.

---

## Future work

### 1. Community application form (priority)

**Goal:** Replace email-only applications with a structured form; **no** public Slack self-join link on the site.

**Requirements**

- Collect: name, email, role, organisation, LinkedIn/profile URL, free-text “why join / what you’d contribute”.
- Optional: how they heard about the community, timezone, Python/AI leadership experience.
- Submissions go to Sam (email notification) and/or a spreadsheet/Airtable for review.
- After approval: manual Slack invite (or automated in phase 2).
- Rejected/pending applicants never see a Slack invite URL on the public site.

**Static-site-friendly options** (pick one)

| Option | Pros | Cons |
|--------|------|------|
| **Tally** / **Typeform** / **Google Forms** | Free tier, embed or link, no backend | Manual Slack invite after review |
| **Formspree** / **Getform** | POST from simple HTML form in Jekyll | Spam risk; tune filters |
| **Netlify Forms** | If you ever move host off pure GitHub Pages | Needs Netlify deploy |
| **Stripe + application** | Only if tying apply to paid tier | Heavier |

**Implementation when chosen**

1. Create form; copy share URL.
2. Set `_data/community.yml` → `join.application_url: "https://…"`.
3. Update `apply.md` / `_includes/community-content.html` if embedding inline (optional).
4. Document review workflow (who approves, SLA, template reply).

### 2. Recurring membership payments

**Goal:** Paid recurring access to Slack + round tables without custom server on GitHub Pages.

1. Create subscription product in **Stripe Payment Links** or **Lemon Squeezy**.
2. Set `_config.yml` → `membership_url`.
3. Update `/membership/` copy (price, what’s included, cancel policy).
4. **Phase 2 automation:** payment webhook → Zapier/Make → email with Slack invite or Google Sheet queue.

Keep **application vetting** even with payment if you want both paid and quality bar — or payment replaces manual vetting (product decision).

### 3. Content & polish

- [ ] OG / social preview image (`image:` in front matter or default in layout)
- [ ] Link to Sam’s book (*How to Interact with Humans after Spending Too Much Time with Computers*) if desired on podcast page
- [ ] LinkedIn link in footer (podcast episodes reference [linkedin.com/in/tansaku](https://www.linkedin.com/in/tansaku/))
- [ ] `_data/roundtables.yml` — upcoming session title/date on community page
- [ ] Redirect strategy when replacing old www content (DNS already targets `www.neurogrid.com` via `CNAME`)

### 4. Deploy

- [ ] GitHub repo + Pages from `main`
- [ ] Confirm DNS `CNAME` `www` → GitHub Pages host
- [ ] Smoke-test Calendly embed, listen links, apply flow on production URL

### 5. Explicit non-goals (for now)

- Public Slack invite link on the website
- WordPress / dynamic CMS
- Hosting podcast audio on this site (listen links only)
- Auto-approve applications without human review

---

## Agent handoff notes

- Comedy site pattern lives in `../AR-Comedy` — same Jekyll theme + custom layout approach.
- `spec.md` is excluded from Jekyll build (`_config.yml` → `exclude`) so it stays repo docs only.
- When `join.application_url` is set, `/apply/` should still explain what happens after submit (review timeline, no instant Slack access).

*Last updated: Calendly + podcast links + application flow scaffold.*
