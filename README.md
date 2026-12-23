# Portfolio — Anugrah Tri Putra

Personal portfolio site for a software developer internship application. Static, single page, no build step.

**Live:** https://eunoiamerta.github.io/portfolio/ *(enable GitHub Pages: Settings → Pages → Deploy from branch `main` → `/` root)*

![Preview](docs/preview.png)

## Stack

Plain HTML + CSS in one file. No framework, no bundler, no runtime dependencies. Screenshots live in `assets/`.

## Structure

```
index.html                 the whole site (markup + inline CSS, ~19 KB)
assets/
  Anugrah_Tri_Putra_Software_Developer.pdf
  simbolo.jpg              Simbolo app screenshot
  sparkpens-*.png          SparkPens web screenshots
  sigma-dashboard.png      SIGMA dashboard screenshot
  tixdesk-*.jpg            TixDesk Android screenshots
docs/preview.png           full-page preview used in this README
```

Sections: hero → metrics → projects (Simbolo, SparkPens, SIGMA, TixDesk) → experience → skills → education & honours → contact → footer.

## Run locally

```
python3 -m http.server 8000
```

Open http://localhost:8000. Opening `index.html` directly also works.

## Deploy

- **Cloudflare Pages** — connect the repo, framework preset "None", build command empty, output directory `/`.
- **Vercel** — import the repo, framework "Other", no build command, output `/`.
- **GitHub Pages** — Settings → Pages → source `main`, folder `/`.

## Notes

- All facts come from the CV (`cv-software-developer.html`); no invented metrics or links.
- Demo screenshots were redacted before publishing: SparkPens customer names and the SIGMA leaderboard student names were replaced with placeholders.
