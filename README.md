# Portfolio — Graha

Personal portfolio site for a software developer internship application. Static, single page, no build step.

**Live:** https://eunoiaamerta.github.io/portfolio/

![Preview](docs/preview.png)

## Stack

Plain HTML + CSS in one file. No framework, no bundler, no runtime dependencies. Screenshots live in `assets/`. Fonts: Instrument Serif + Inter via Google Fonts, with system fallbacks.

## Structure

```
index.html                 the whole site (markup + inline CSS)
assets/
  Anugrah_Tri_Putra_Software_Developer.pdf
  simbolo.jpg              Simbolo app screenshot
  sparkpens-*.png          SparkPens web screenshots
  sigma-dashboard.png      SIGMA dashboard screenshot
  tixdesk-*.jpg            TixDesk Android screenshots
docs/preview.png           full-page preview used in this README
```

Sections: hero → metrics → projects (Simbolo, SparkPens, SIGMA, TixDesk) → experience → skills → education & honours → contact → footer.

## Contact

WhatsApp is the primary channel: https://wa.me/6282224124552

## Themes

Two themes, switchable from the pill in the nav (persisted in `localStorage`), or via query string:

- **Noir** (default) — neutral black, champagne accent.
- **Dune** — warm umber/sand palette, amber accent. Open `/?theme=dune` to jump straight to it.

## Run locally

```
python3 -m http.server 8000
```

Open http://localhost:8000. Opening `index.html` directly also works.

## Deploy

- **GitHub Pages** — already enabled (Settings → Pages → `main`, `/`).
- **Cloudflare Pages** — connect the repo, framework preset "None", build command empty, output directory `/`.
- **Vercel** — import the repo, framework "Other", no build command, output `/`.

## Notes

- All facts come from the CV (`cv-software-developer.html`); no invented metrics or links.
- Project links: Simbolo APK folder on Google Drive, SparkPens and SIGMA live demos, TixDesk on Google Play plus the two QA repo links.
- SIGMA is a guest demo; the page publishes the guest login (`guest@sma.belajar.id` / `12345`) with the owner's consent.
- Screenshots were redacted before publishing: SparkPens customer names and the SIGMA leaderboard student names were replaced with placeholders.
