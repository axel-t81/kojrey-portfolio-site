# AGENTS.md

## Project overview

This is Kojrey's single-page personal portfolio. It is a static site with no application server, package manager, framework, build step, or automated test suite.

- `index.html`: all page content, Tailwind configuration, and inline JavaScript.
- `styles.css`: custom animations and small global styles.
- `img/`: portrait, project screenshots, favicon, and other image assets.
- `CNAME`: custom domain for static hosting (`www.kojreycodes.com`).
- `README.md`: brief project description.

The page sections are the fixed navigation, hero, projects (`#projects`), about (`#about`), qualifications (`#quals`), contact (`#contact`), and footer. Qualifications have Technology and Finance tabs controlled by `showTab()`.

## Run locally

From the repository root, start a static server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000>. Opening `index.html` directly also works for most of the page, but a local server is the preferred check. Internet access is required for CDN assets, fonts, and analytics.

Do not run `npm install` or look for a production build unless package tooling is deliberately added later.

## Editing conventions

- Keep routine content and styling changes small and within the existing static architecture.
- Follow the existing four-space indentation in HTML and CSS.
- Use Tailwind utility classes for layout, spacing, typography, colors, and responsive behavior. Reuse the custom fonts and colors defined in the inline `tailwind.config` in `index.html`.
- Put reusable custom CSS and keyframes in `styles.css`; keep section-specific behavior with the existing inline scripts in `index.html`.
- Tailwind is loaded from `https://cdn.tailwindcss.com`. The `@tailwind` directives in `styles.css` are not processed by a compiler in the current setup.
- Preserve the existing section IDs because navigation and smooth scrolling depend on them. When changing tab markup, keep `showTab()`, `.qual-tab`, `.qual-panel`, and the `tab-*`/`panel-*` IDs in sync.
- Store new images in `img/`, use descriptive filenames and meaningful `alt` text, and add `loading="lazy"` to below-the-fold images where appropriate.
- Optimize large screenshots before adding them; some existing source images are much larger than their displayed size.
- Add `rel="noopener noreferrer"` when creating external links with `target="_blank"`.
- Keep third-party service IDs and URLs unchanged unless specifically updating that integration.

## Verification

There are no repository test, lint, or build commands. After changes, manually verify:

1. The page loads without browser console errors or missing local assets.
2. Desktop and mobile layouts remain usable, including the mobile menu.
3. Navigation links scroll to the correct sections.
4. Both qualification tabs show the correct panel and active styling.
5. Project and social links go to the intended destinations.
6. Images render with useful alternative text and without layout distortion.
7. The Calendly link opens the intended scheduling page, and the CDN-hosted Tailwind, Google Fonts, and Font Awesome assets load when network access is available.

## Deployment notes

The repository is configured for static hosting with a custom domain through `CNAME`; there is no deployment workflow in the repository. Preserve `CNAME` and the root-level `index.html` when changing hosting or deployment. Do not assume that deployment happens automatically without checking the hosting configuration.
