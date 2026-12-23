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

## Design notes

- Numbered sections (`01 Work` … `04 Contact`), tab nav marks and the active one via IntersectionObserver; every anchor has scroll-margin so the sticky header never covers a heading.
- A mono marquee strip of stack keywords sits under the hero, with edge masks and a reduced-motion guard.
- Oversized ghost serif words sit behind each section heading (decorative, aria-hidden via pseudo-element).
- Project rows carry 01–04, a pull-quote metric, two bullets, and media offset ±18px on desktop.
- Skills are an editorial index: name + dotted leader + the project it was used in (blank when it appears only on the CV).
- Hero name animates letter by letter; footer has `Let's talk.` CTA, last-updated and back-to-top.

## v6 additions

- **Index overlay** — `Index` button in the nav opens a full-screen list (01–05, including CV); closes on Esc, backdrop click or link.
- **Ivory section** — the Education block flips to paper `#e3dcc6` with dark ink for light/dark rhythm.
- **Sigil** — 12-point SVG crest behind the hero, same shape used for the touch icon.
- **Dot-matrix + scanline** — fixed dot grid over the page, scanlines folded into the grain layer.
- **Status bar** — fixed bottom strip with a scroll progress fill and `Scroll 000%`.
- **Tech polish** — OG/Twitter card (`assets/og.png`), apple-touch icon, `manifest.webmanifest`, styled `404.html`, print stylesheet, custom scrollbar, `::selection`.
- **Case studies** — `work/simbolo/` and `work/tixdesk/` with context, decisions, pull metrics and next steps; linked from the project cards.

## Theme

One theme: warm black (`#0c0907`), cream text (`#f4e9d8`), a single amber accent (`#e0a458`), serif display (Instrument Serif) + Inter body. The earlier Noir and Dune variants live in git history (commits up to `f3c2b73`).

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
