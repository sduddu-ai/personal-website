# sduddu-ai.github.io

Personal site for Shanti Duddu — enterprise product leader, open banking & payments.

Live at **https://sduddu-ai.github.io**

Static, hand-written HTML. No build step, no dependencies. Deployed on GitHub Pages.

---

## Structure

| File | Purpose |
|---|---|
| `index.html` | The whole site. Self-contained: CSS, JS, portrait, and all 8 recommendation avatars are inlined (~1.7 MB). |
| `robots.txt` | Crawler policy. |
| `sitemap.xml` | Single-URL sitemap. Update when new pages ship. |
| `.nojekyll` | Tells Pages to serve files as-is, skipping Jekyll. |

Edit `index.html` directly. There is nothing to compile.

---

## Deploy

Pages serves the `main` branch root. Any push to `main` publishes.

```
git add -A && git commit -m "..." && git push
```

First-time setup in the repo's **Settings → Pages**: source = *Deploy from a branch*,
branch = `main`, folder = `/ (root)`.

### Custom domain — not set up

No custom domain is registered. `sduddu.ai` is **not owned**; `sduddu-ai` is only the
GitHub username. Canonical URL, `og:url`, and `sitemap.xml` all point at
`https://sduddu-ai.github.io/`, which is where the site actually lives.

If a domain is registered later, change those three values to the new domain
(`index.html` has two, `sitemap.xml` and `robots.txt` have one each), then:

1. **Settings → Pages → Custom domain** → enter the domain → Save.
   GitHub writes a `CNAME` file to the repo — pull before your next push.
2. At the registrar, create these records:

   | Type | Name | Value |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |
   | CNAME | `www` | `sduddu-ai.github.io` |

   (`@` = apex. The `www` CNAME target is `sduddu-ai.github.io` regardless of the domain bought.)

3. Wait for DNS to propagate, then tick **Enforce HTTPS**.

---

## Design system

Locked. Do not drift without a decision.

- **Palette** — "Regal Heritage": navy gradient background, royal-blue surfaces, ivory
  headings, powder-blue body text, metallic gold `#d0a24a` accent.
- **Type** — Fraunces (display) + Inter (body), via Google Fonts.
- **Motion** — rotating headline (~4.8s), 3-at-a-time skill rotator (3.6s),
  recommendations marquee (80s, pauses on hover), reveal-on-scroll.
  All respect `prefers-reduced-motion`.
- **Portrait** — blend-by-light recipe. Never re-encode as lossy WebP; it destroys the alpha.
- **Voice** — confident and direct, written for hiring leaders. No company names in the intro.

---

## Not yet shipped

`about.html`, `projects.html`, and `recommendations.html` exist but are still on the
previous (v10) teal design with stale metrics. They are deliberately **not** in this repo.

`index.html` was adjusted for the single-page deploy so no link goes nowhere:

- nav trimmed to brand + *Let's talk*
- *See the work* points at the in-page `#work` section
- the three work rows are static (arrow and hover affordance removed)
- *All 11 projects →* removed
- *Read all recommendations →* points at LinkedIn

Reverse these four changes when the other pages are rebuilt in the v13 design.

### Assets needed for the About rebuild

`assets/team-2025.jpg`, `assets/iwd-discover.jpg`, `assets/marquis-2025.png` —
currently only on the local machine.
