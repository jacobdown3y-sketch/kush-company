# Kush Company — Smoke Kush Co

A revamped brand site for **Kush Company** (smokekushco.com) — award-winning cannabis cultivators out of the San Fernando Valley. Top-shelf, hand-trimmed, slow-cured OG flower.

Single-page interactive experience on a clean **white theme**, built around the brand's real bold black `‹‹C` chevron logo.

## Highlights

- **Real logo & identity** — the actual Kush Company mark, processed into crisp transparent black + white-knockout variants.
- **Bold industrial system** — heavy Archivo display type + Space Mono technical labels, the chevron motif throughout, brutalist black-on-paper cards.
- **21+ age gate** with persistence (local storage), chevron loader, and custom cursor (desktop).
- **3D coverflow collection** — the OG lineup as depth-transformed cards you scroll, drag or swipe; each strain carries a generated SVG bud illustration and lab-style data.
- **Scroll-driven interactions** — spotlight hero, word-by-word manifesto light-up, magnetic buttons, animated counters, reveal-on-scroll.
- **Fully mobile-optimized** — responsive layout, swipeable gallery, off-canvas menu, `prefers-reduced-motion` support.
- **Complete legal suite** — Terms, Cookies, Privacy & Legal, and Accessibility pages (California cannabis framing).

## Structure

```
index.html            — main experience
terms.html            — Terms of Use
cookies.html          — Cookies Policy
legal.html            — Privacy & Legal
accessibility.html    — Accessibility Statement
assets/
  kush-logo.png       — full stacked logo (black, transparent)
  kush-logo-white.png — full stacked logo (white knockout)
  kush-mark.png       — ‹‹C monogram (black, transparent)
  kush-mark-white.png — ‹‹C monogram (white knockout)
  kush-favicon.png    — favicon mark
  legal.css           — shared styling for policy pages
vercel.json           — clean URLs + security/cache headers
```

## Develop / preview

Pure static HTML/CSS/JS — no build step.

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy

Deployed on Vercel as a static site. Any push to the default branch redeploys.

---

*For adults 21+ only. Licensed California cannabis. Please consume responsibly.*
