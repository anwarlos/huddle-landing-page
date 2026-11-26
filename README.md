# Huddle landing page — Winc CSS Advanced project

Solution to the [Frontend Mentor](https://www.frontendmentor.io) challenge "Huddle landing page with curved sections", built for the Winc Academy CSS Advanced project. HTML and CSS only.

## Winc requirements

| Requirement | Where |
|---|---|
| Responsive | Breakpoints at `768px` (tablet) and `1024px` (desktop) |
| Mobile first | Base CSS is mobile; only `min-width` media queries |
| Flexbox | `.site-header`, `.newsletter`, `.contact li` |
| 2 columns on desktop | `.stats`, `.feature__inner`, `.footer__inner` |
| CSS Grid | `.stats`, `.feature__inner`, `.footer__inner` |
| Custom properties for text colors and sizes | `:root` → `--color-*`, `--fs-*` |

## Run locally

Open `index.html` in a browser.

## AI assistance and my contribution

- **AI assistance:** the HTML structure and CSS were written with help from an AI assistant (Claude Code), which also ran the browser tests.
- **My contribution:** I chose the challenge and set it up, reviewed the code section by section, did the exercises below and can explain each part:
  - mobile-first media queries
  - Flexbox in the header and newsletter
  - Grid for the two-column layouts
  - custom properties for colors and font sizes
- **My own changes:** _(add yours here before submitting)_

## Tested

Chrome (Playwright) at 320, 375, 768 and 1440px: no horizontal overflow, no broken images, 2-column grid from 1024px.

## Notes

- The newsletter form is HTML only (no JavaScript), as advised by Winc.
- The social icons from the design are left out: the starter has no icon assets and no extra libraries were used.
