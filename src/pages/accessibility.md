---
title: 'Accessibility Statement'
description: 'Kakum’s commitment to digital accessibility and how to report accessibility issues.'
date: 'Last Modified'
permalink: /accessibility/index.html
layout: page
---

I believe a work of art — and a website — should not decide in advance who it is for.
Accessibility is part of my artistic practice, not an extra.

## Conformance Status

The [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
define requirements for designers and developers to improve accessibility for people with
disabilities, across three levels: A, AA and AAA.

This website aims to be conformant with **WCAG 2.1 Level AA**.

## What that means in practice

- **Keyboard access**: every page can be used without a mouse. A skip link is the first stop, and
  focus is always visible.
- **Your preferences are respected**: light or dark mode, reduced motion, and larger text all
  follow your system settings — with a manual theme toggle in the footer.
- **Legible type**: body text is set in Atkinson Hyperlegible, a typeface designed for readers
  with low vision.
- **Described images**: every artwork carries a description written by the artist herself.
- **Clear structure**: semantic landmarks, headings in order, and descriptive link text
  throughout.

## Testing

This site is audited automatically with [pa11y-ci](https://github.com/pa11y/pa11y-ci) on every
update, and reviewed manually with keyboard navigation and a screen reader.

## Feedback

If you encounter any accessibility barrier on this site, I want to know:

- **Email**: [{{ personal.email }}](mailto:{{ personal.email }})
- **GitHub**: [open an issue](https://github.com/GiandomenicoRiceputi/kakum-portfolio/issues)

**Response time**: I aim to respond to accessibility feedback within one week.

---

_Last updated: {{ page.date | formatDate('MMMM D, YYYY') }}_
