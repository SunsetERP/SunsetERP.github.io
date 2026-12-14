# SunsetERP.github.io

Source for [sunseterp.org](https://sunseterp.org/), the public website of
[SunsetERP](https://github.com/SunsetERP).

- Static HTML and CSS with a small vanilla-JS color-scheme toggle. No build step.
  Edit `index.html`, `assets/css/main.css` and `assets/js/theme.js` directly.
- The scheme choice persists in localStorage under `pha-color-scheme` (values
  `system | light | dark`), the same key quarkus-pha uses, so the choice carries to any
  quarkus-pha page served from this origin.
- The page makes no external requests: system font stack, no CDN, no analytics.
- Served by GitHub Pages with the custom domain in `CNAME`.
- `assets/sunseterp-logo.svg` is the logo. The PNG icons and `assets/og-banner.png` are
  rendered from it.
- The documentation under `/docs/` is not in this repository. The workflow
  `.github/workflows/site.yml` checks out `docs/` from `SunsetERP/SunsetERP`, renders it
  with the shared `SiteNetSoft/GitHub-Actions` actions (`render-diagrams` in check mode,
  then `asciidoc-site` into `_out/docs`), copies the hand-written pages next to it, runs
  the site checks and deploys the result to GitHub Pages. It runs on a push to `main`, on
  a `docs-updated` repository dispatch from the SunsetERP build, by hand, and weekly.
  The generated docs pages link this repository's `assets/css/main.css` and
  `assets/js/theme.js`, so the tokens and the colour-scheme toggle apply to them too.

## Checks before a change lands

- Validate the HTML with the Nu HTML Checker, for example
  `podman run --rm -v "$PWD:/data:ro,z" ghcr.io/validator/validator:latest vnu --skip-non-html --also-check-css /data`.
  The workflow runs the same check on the whole artifact, generated docs included.
- Keep the WCAG 2.2 AA rules: one `h1`, landmarks, the skip link, visible focus,
  4.5:1 text contrast in both schemes, animation only under
  `prefers-reduced-motion: no-preference`.

## License

The site code is under the Apache License 2.0, see `LICENSE`. The SunsetERP name and logo
are property of SiteNetSoft.
