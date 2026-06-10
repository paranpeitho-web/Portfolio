# Harbourline Web — site handover

A static, no-build website (plain HTML/CSS/JS). No frameworks, no npm, nothing to compile.
Open `index.html` in a browser to preview locally, or drag the whole folder onto a host (below).

---

## 1. Files

```
index.html            Home
portfolio.html        Portfolio (2 live clients + 2 demos)
services.html         Services + "what I won't do"
pricing.html          3 tiers + FAQ
about.html            About
contact.html          Email + contact form
css/style.css         All styling for the 6 main pages
js/main.js            Mobile nav, scroll reveal, form submit
favicon.ico           Site icon (slate + amber)
robots.txt            Search-crawler rules
sitemap.xml           Page list for search engines
portfolio/
  abc-plumbing/index.html          Demo (self-contained, navy theme)
  coastline-electrical/index.html  Demo (self-contained, light theme)
```

The two demo pages are **fully self-contained** (their own CSS is inside the file). They don't use `css/style.css`, so you can tweak them without touching the main site.

---

## 2. Replace before going live  ← important

Everything below is a placeholder. Search-and-replace across all files.

| What | Placeholder value | Where |
|---|---|---|
| **Brand name** | `Harbourline Web` | All pages (nav, footer, titles, JSON-LD) |
| **Email** | `hello@harbourlineweb.co.nz` | All footers, contact.html, JSON-LD |
| **Domain (canonical/OG/sitemap)** | `https://harbourlineweb.co.nz` | `<link rel="canonical">` + OG tags in every page head, `sitemap.xml`, `robots.txt` |
| **Web3Forms key** | `YOUR_WEB3FORMS_ACCESS_KEY` | contact.html, hidden `access_key` input |
| **About photo** | "HW" monogram block | about.html — replace the monogram `<div>` with `<img src="assets/img/you.jpg">` (a commented example is right above it) |
| **Reply-time claim** | "within one business day" | contact.html — change if you want a different promise |

> The site never invents facts about you (years in business, number of clients, qualifications). The About copy is written to be true by default. If you want to add specific claims, add them yourself so they stay honest.

---

## 3. Make the contact form work (free)

The form uses **Web3Forms** — free, no backend, works on any static host.

1. Go to **web3forms.com**, enter your email, get an **Access Key** (no account needed).
2. In `contact.html`, replace `YOUR_WEB3FORMS_ACCESS_KEY` with that key.
3. Done — submissions land in your inbox.

**Honest limits (verified Jun 2026):** free plan = **250 submissions/month**, submissions stored **30 days**, spam protection (hCaptcha) is opt-in. That's plenty for a lead site; if you ever outgrow it, their paid plan lifts the cap. Until a real key is in place, the form politely tells visitors to email you directly instead (it won't silently fail).

The access key is **safe to expose** in the HTML — it's an alias to your email, not a secret.

---

## 4. Deploy (free options)

Any of these host static sites for free and give you HTTPS:

- **Netlify** — drag the folder onto app.netlify.com/drop. Or connect a Git repo.
- **Cloudflare Pages** — connect a repo, build command blank, output dir = project root.
- **GitHub Pages** — push to a repo, enable Pages on the main branch.

Then point your `.co.nz` domain at the host (each has a "custom domain" guide).
If you host on **Netlify**, you could swap the form to **Netlify Forms** instead of Web3Forms — say the word and that's a 2-line change.

---

## 5. Things worth knowing (honest notes)

- **Google Fonts** load from Google's CDN (Archivo / IBM Plex Sans / IBM Plex Mono). Free, fast, and standard — but it is a third-party request. If you'd rather not call Google (privacy/GDPR tidiness), the fonts can be self-hosted instead; ask and I'll bundle them.
- **No stock photos** anywhere — by design. The look is built from type, colour and layout, so there are **no broken-image risks** and nothing to license. The portfolio uses styled "browser-frame" cards. If you later get real screenshots of the live sites, they can drop straight into those cards.
- **Pricing** is shown in NZD and **excludes GST**. Confirm your GST situation and adjust the note on `pricing.html` if needed. The numbers ($900 / $1,800 / $39 a month) are a starting proposal — change them to whatever you actually charge.
- **Portfolio claims** about the two live sites are written from what their public pages actually show (verified). The Best Buy description is kept deliberately general because its page exposed limited detail — flesh it out if you want.
- **Demos** are clearly labelled "Demo concept · not a real business" so no visitor mistakes them for real clients. The phone number on the plumbing demo (`0800 000 000`) is a deliberate placeholder.

---

## 6. Accessibility & quality floor (already done)

Responsive to mobile, keyboard focus rings, reduced-motion respected, semantic headings, per-page meta + Open Graph, JSON-LD business schema on the home page, and a sitemap/robots pair. No console dependencies.
