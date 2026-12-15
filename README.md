# WDD 331R Portfolio

**Student:** Helga Gaona
**Semester:** Fall 2026
**Live Site:** [View Site](https://helgagaona.github.io/wdd331-portfolio/)

## About

This repository is my portfolio for WDD 331R: Advanced CSS.
Each week I add new pages and styles as I work through the course
assignments. The site deploys automatically to GitHub Pages on
every push to main.

## Project Structure
```
├── index.html        # Catalog homepage
├── css/              # Shared styles, loaded through main.css
│   ├── tokens/       # Colors, spacing, and type
│   ├── base/         # Reset and element defaults
│   ├── layout/       # Page layout
│   ├── components/   # Buttons, cards, nav, icons
│   ├── utilities/    # Helper classes
│   └── js/           # Theme preference script
├── fonts/            # Self-hosted Roboto Flex
├── public/files/     # Reports and images
└── src/              # Course work, one folder per unit
    ├── unit-1/       # Custom properties and nesting
    ├── unit-2/       # Cascade layers, PostCSS, Tailwind
    ├── unit-3/       # Color and visual effects
    ├── unit-4/       # Grid, container queries, anchoring
    ├── unit-5/       # Typography, forms, print resume
    ├── unit-6/       # Motion and CSS icons
    └── unit-7/       # Unofficial BYU-Idaho homepage
```

## Typography

Typography tokens live in `css/tokens/variables.css`, including the numbered
fluid type scale and semantic body, caption, and heading sizes and line heights.
Primary `h1` headings use Lobster as an accent; other headings use DM Sans.
Both fonts load from Google Fonts with `display=swap`; heading and body tokens
include cursive and system sans-serif fallback stacks.
The variable-font demo self-hosts Roboto Flex in `fonts/` and uses its variable
weight, width, and slant axes; its font license is included alongside the file.

## Build

The PostCSS setup is located in `src/unit-2/postcss-demo/`. It bundles CSS
`@import`s with `postcss-import`, adds vendor prefixes with Autoprefixer, and
minifies the output with cssnano. It processes
`src/unit-2/postcss-demo/css/main.css` into
`src/unit-2/postcss-demo/dist/styles.css`.

From the repository root, install the demo's dependencies and build its CSS:

```sh
cd src/unit-2/postcss-demo
npm ci
npm run build
```

To rebuild the demo stylesheet automatically while editing its CSS, run
`npm run watch` from `src/unit-2/postcss-demo/`.

## Tailwind CSS

Tailwind CSS 4 and its CLI are installed in the root project. From the
repository root, build the demo stylesheet with:

```sh
npm run tailwind:build
```

To rebuild it automatically while editing the Tailwind demo, run
`npm run tailwind:watch`. The generated stylesheet is
`src/unit-2/tailwind/styles.css`.

## AI Usage
I used AI assistance for planning and brainstorming, HTML structure and formatting, debugging code, tutoring, and identifying opportunities for improvement. AI generated suggestions and feedback that I reviewed and adapted as part of my own development process. I am responsible for the final implementation and understanding of the work submitted.

## Pages

- [Home](index.html) — portfolio landing page with an accessible inline SVG icon sprite.
- [Unit 1 Overview](src/unit-1/unit-1.html)
- [Custom Properties and Nesting](src/unit-1/custom-properties/index.html)
- [Unit 2 Overview](src/unit-2/unit-2.html)
- [Layered Components](src/unit-2/layered-components/index.html)
- [Part and Slotted](src/unit-2/part-and-slotted/index.html)
- [Tailwind CSS](src/unit-2/tailwind/index.html)
- [PostCSS Demo](src/unit-2/postcss-demo/index.html)
- [Unit 3 Overview](src/unit-3/unit-3.html)
- [OKLCH](src/unit-3/oklch/index.html)
- [Relative Color Syntax](src/unit-3/relative-color-syntax/relative-color-demo.html)
- [Shape Outside](src/unit-3/shape-outside/shape-outside-demo.html)
- [Visual Effects](src/unit-3/visual-effects/index.html)
- [Unit 4 Overview](src/unit-4/unit-4.html)
- [Anchor Positioning](src/unit-4/anchoring/index.html)
- [Editorial Layout](src/unit-4/grid-layouts/editorial.html)
- [Responsive Card Grid](src/unit-4/grid-layouts/cards.html)
- [Container Query Demo](src/unit-4/advanced/container-demo.html)
- [Sticky Section Headers](src/unit-4/advanced/sticky-demo.html)
- [Intrinsic Sizing](src/unit-4/intrinsic-sizing/intrinsic-sizing-demo-final-final.html)
- [Unit 5: Variable Font Axes](src/unit-5/index.html)
- [Variable Font Axes Demo](src/unit-5/variable-font-axes.html)
- [Form Control Styling Demo](src/unit-5/form-controls.html)
- [Resume](src/unit-5/resume.html) — includes print styles in [resume.css](src/unit-5/resume.css) and a styled contact form.
- [Motion Dashboard](src/unit-6/motion/index.html)
- [Display Transitions Demo](src/unit-6/starting-style/index.html) — entry and exit animations with `@starting-style` and `allow-discrete`.
- [Pure CSS Icons Demo](src/unit-6/pure-css-icons/css-icons.html) — border triangles, pseudo-element layers, `currentColor`, and a hamburger-to-close morph with a reduced-motion guard.
- [Unofficial BYU-Idaho Homepage](src/unit-7/reimagined-home/index.html) — landing page with cascade layers, light and dark themes, and a mobile menu without JavaScript.
