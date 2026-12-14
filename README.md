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
- Documentation is not published yet. The site links to GitHub until it is.

## Checks before a change lands

- Validate the HTML with the Nu HTML Checker, for example
  `podman run --rm -i ghcr.io/validator/validator:latest vnu --stdin < index.html`.
- Keep the WCAG 2.2 AA rules: one `h1`, landmarks, the skip link, visible focus,
  4.5:1 text contrast in both schemes, animation only under
  `prefers-reduced-motion: no-preference`.

## License

The site code is under the Apache License 2.0, see `LICENSE`. The SunsetERP name and logo
are property of SiteNetSoft.
