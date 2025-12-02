# Project Steps

Use this checklist to stand up the VodGate IPTV landing experience and integrate it with your stack.

## 1) Prepare the workspace
1. Clone the repository and keep the `mirasat.zip` archive untouched as a reference theme.
2. Open `templates/homepage-template.html` in a browser to confirm assets load correctly from the relative paths.
3. Install a simple static server (e.g., `npm install -g serve`) if you want to test navigation or images with correct MIME types.

## 2) Brand the experience
1. Update the color tokens and fonts in `designs/template-layout.css` to match your final palette.
2. Replace placeholder logo text with your production logo or SVG inside the `<header>` block.
3. Drop hero background images and channel art into `assets/`, then update the `url()` references in the CSS.

## 3) Wire data and interactions
1. Connect hero CTAs to your signup flow, deep linking to platform-specific app stores if needed.
2. Populate the feature grid and testimonials with live data or CMS-driven content; each item is a semantic `<article>` for accessibility.
3. Add navigation anchors or router bindings (React, Vue, etc.) while preserving the semantic elements already present.

## 4) Performance and accessibility
1. Keep image assets under 200 KB and use `loading="lazy"` on non-hero imagery.
2. Confirm focus states are visible for all interactive elements and that keyboard tab order follows the page flow.
3. Run a quick audit with Lighthouse or axe-core and adjust contrast or aria labels accordingly.

## 5) Deployment
1. Serve the templates from your CDN or edge cache; they are static and do not require server-side rendering.
2. If bundling into an SPA, keep the loader styles and hero section IDs consistent so analytics and feature flags continue to work.
3. Document any deviations from these templates in `docs/design-documentation.md` to retain team-wide alignment.
