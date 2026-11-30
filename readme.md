# Kakum — artist portfolio

Portfolio of emergent artist **Kakum**: a gallery of works, studio notes (blog), and an accessibility-first design. Built with [Eleventy Excellent](https://github.com/madrilene/eleventy-excellent).

## Features

- **Gallery** — `src/gallery/*.md`, one file per artwork (title, year, medium, dimensions, image, alt, caption). Each piece gets its own page at `/gallery/<slug>/`; the index at `/gallery/` renders an accessible card grid.
- **Studio Notes** — blog in `src/posts/`, with tags, RSS/JSON feeds and accessible pagination.
- **Accessibility** — WCAG 2.1 AA target: skip link, keyboard-operable everything, visible focus, dark/light theme toggle, `prefers-reduced-motion` support, Atkinson Hyperlegible body font, hand-written alt text on every artwork, automated pa11y-ci audits.
- **Design tokens** — edit `src/_data/designTokens/colorsBase.json`, then run `npm run colors`.

## Commands

```bash
npm install        # install dependencies
npm run dev        # local dev server (eleventy --serve)
npm run build      # production build to dist/
npm run test:a11y  # build + pa11y-ci accessibility audit
npm run colors     # regenerate color palette from colorsBase.json
npm run favicons   # regenerate favicons from the SVG logo
```

Generated artwork images in `src/assets/images/gallery/` are placeholders created for this portfolio.
