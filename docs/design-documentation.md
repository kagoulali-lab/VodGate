# Design Documentation

This document records the design intent behind the VodGate IPTV starter templates so that implementers can tailor the visuals without losing cohesion.

## Brand direction
- **Voice:** Confident but friendly, reflecting a dependable service that still feels approachable.
- **Color palette:**
  - Primary crimson `#d6111e` for key actions and highlights.
  - Deep navy `#0f1629` as the base background.
  - Soft gray `#f3f5fa` for panels and cards.
  - Accent gold `#f0c259` to emphasize subscription tiers or featured channels.
- **Typography:**
  - Headlines use **Shrikhand** for the stylized "V" loader lettermark and hero title flourishes.
  - Body and UI text use **Heebo**, providing crisp legibility on dark backgrounds.

## Layout principles
- **Responsive grid:** The homepage uses a max-width container and a 12-column-inspired flexible grid so feature cards break into two or three columns on desktop and a single column on mobile.
- **Hierarchy:** Large hero messaging leads the page, followed by content blocks for features, channel lineups, and testimonials. CTAs repeat at the top and bottom to keep conversions within reach.
- **Whitespace and contrast:** Generous spacing separates cards on dark surfaces to reduce visual noise and highlight streaming imagery.

## Components
- **Preloader:** A branded spinner appears before the main content. It centers a rotating ring with the letter **V** inside, backed by a subtle radial gradient for depth.
- **Navigation:** Sticky top navigation carries brand mark, primary sections (Home, Live TV, On Demand, Support), and an outline-styled sign-in button.
- **Hero block:** Uses layered gradients and a background image hook to showcase marquee programming. Buttons for "Start Watching" and "View Plans" offer immediate funnel entry.
- **Feature grid:** Cards with icons, short titles, and blurbs explain reliability, device coverage, DVR, and parental controls.
- **Footer:** A compact footer reiterates support links, copyright, and social placeholders.

## Accessibility considerations
- Maintain a **4.5:1** contrast ratio for body text; the provided palette exceeds this on dark surfaces.
- Use semantic HTML (e.g., `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) to aid screen readers.
- Provide `aria-label`s on navigation toggles and ensure focus states are visibly distinct from hover states.

## Asset guidance
- Place imagery (backgrounds, logos, device shots) in the `assets/` directory; keep exports under 200 KB where possible.
- Use SVG for logos and monochrome icons to avoid pixelation on 4K displays.
- When embedding video previews, prefer MP4 (H.264) with fallback poster images to avoid blocking page load.
