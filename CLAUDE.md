# CLAUDE.md — Xpendster public site

Guidance for Claude Code when working in this repo.

## What this is

The public marketing + legal site for the **Xpendster** Android app (app repo: `apropl/Xpendster`, package `com.xpendster`). It is a **plain static site** — no framework, no build step, no dependencies. Just HTML + one CSS file + a few lines of inline JS.

Served via **GitHub Pages** from the **`main`** branch at the repo root, on the custom domain **`xpendster.com`** (see `CNAME`).

## Files

| File | Purpose |
|------|---------|
| `index.html` | Landing page. **Bilingual EN/SV** via a language toggle (see below). |
| `privacy-policy.html` | Privacy policy (English). Linked from the Play Store listing + app. |
| `privacy-policy.md` | Markdown source/mirror of the privacy policy. |
| `account-deletion.html` | Account & data deletion instructions (English). Required by Google Play. |
| `styles.css` | **Shared** brand stylesheet for all three pages. |
| `assets/` | Images copied from the app repo's `store-assets/` (see below). |
| `CNAME` | Custom domain for GitHub Pages: `xpendster.com`. Do not delete. |

## Brand system (in `styles.css`)

Palette derives from the app's real brand art:
- Navy `#0D1117` (background / hero), surface `#161B22`
- Coin green `#49DB7E` (primary accent — sampled from the app icon)
- App indigo `#4A5BC4` / `#7C88E8` (secondary accent, matches the app's Material theme `primary`)
- Text `#E6EDF3`, muted `#9AA4B2`

The landing page and page chrome are **dark** (navy); long-form legal pages render on a **light `.paper` card** (`.legal .paper`) for readability. All three pages share the same `.topbar` header and `<footer>`. Keep them consistent — if you change the header/footer on one, change it on all.

## Bilingual toggle (index.html)

- Every translatable element is duplicated with `data-lang="en"` / `data-lang="sv"`.
- CSS hides `[data-lang]` by default and reveals the one matching `<html lang>`.
- Inline JS sets `<html lang>` from `localStorage` (`xp-lang`) or the browser language, defaulting to English, and toggles on the EN/SV buttons.
- **When adding landing-page copy, always add both EN and SV variants**, or it will be invisible in one language.
- The legal pages (`privacy-policy.html`, `account-deletion.html`) are **also bilingual** (EN/SV). They wrap the whole document in per-language `<div data-lang="en">` / `<div data-lang="sv">` blocks (rather than duplicating every element) and carry their own copy of the language-toggle inline script. Keep both languages in sync when editing legal copy.

## Assets

Images live in `assets/` and are **copied from the app repo** (`../Xpendster/store-assets/`), not generated here:
- `feature-graphic.png` ← `store-assets/feature_graphic_1024x500.png` (the link preview image, `og:image` and `twitter:image`)
- `icon-512.png` ← `store-assets/store_icon_512.png` (favicon + logo)
- `phone_1..6.png` ← `store-assets/phone/phone_1..6.png` (screenshot gallery)
- `web_1.png` / `web_dark_1.png`: the web app at 1440×900 in light and dark (2200×1375), shown in a browser frame under the gallery and switched by its Light/Dark buttons. Taken from a local production web build used offline with the store demo data restored from a backup (see the app repo's `store-assets` skill).

If the store assets are regenerated in the app repo, re-copy them here.

## Conventions

- Keep contact email as **`support@xpendster.com`** everywhere (matches the Play Store listing).
- No analytics, trackers, or third-party scripts — this site collects nothing.
- Every page links the stylesheet as `styles.css?v=YYYYMMDD`. **When `styles.css` changes, set that date on all five pages** (a second change the same day adds `-2`, `-3`) (`index`, `faq`, `changelog`, `privacy-policy`, `account-deletion`). GitHub Pages lets browsers reuse the stylesheet for 10 minutes, so without a new number a visitor can get new HTML with old styles (that happened with the hero chips on 2026-12-18). The changelog script keeps the page's `<head>`, so the link survives a regenerate.
- Test by opening the HTML files directly in a browser (no server needed). Check both EN and SV, and that footer links resolve.

## Branching & PR workflow

**`main` is the only permanent branch** — there is no `develop` here, because `main` *is* the published site. Work on a `feat/*`, `fix/*` or `chore/*` branch, open a PR into `main`, merge.

**Merge with `--merge`, never `--squash`.** Every PR so far (#1–#8) used a real merge commit and `main`'s history is consistent because of it. The sibling repos carry the same rule for the same reason: squashing rewrites a PR's commits into a new one, so the branch's commits never become ancestors of `main` and any later PR from a long-lived branch re-diffs against a stale common ancestor, listing the whole history again. The Android repo hit that for real (PRs #205 and #210 each showed 100+ commits). One permanent branch makes the damage smaller here, not absent — keep the histories honest.

Delete a feature branch after its PR merges. Several stale ones (`feat/hero-*`, `feat/nav-menu`, `feat/landing-site`, `chore/nojekyll`) are still on the remote from earlier work.

## Deploy

Merging to `main` publishes via GitHub Pages. Custom domain + HTTPS are configured in the repo's **Settings → Pages** plus Cloudflare DNS (A records to GitHub Pages IPs for the apex, `www` CNAME → `apropl.github.io`).

## Known follow-ups

- The hero shows one **Open the web app** button and availability chips under it ("Web · beta", "Android & iOS · coming soon"; `.platforms` in `styles.css`) (both platforms are in active development; iOS reached its first TestFlight staging build 2026-09-22). Once each store listing goes **publicly** live (neither is yet — Play Store releases currently auto-promote to the internal track only, pending an account transfer; iOS has shipped no store build at all), replace the relevant chip with a real install badge + link: Google Play at `https://play.google.com/store/apps/details?id=com.xpendster`, the App Store link once one exists. Do the two independently — they will not go live on the same day.
