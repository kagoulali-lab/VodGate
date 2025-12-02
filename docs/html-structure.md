# HTML Structure Notes

The templates prioritize semantic structure so content is readable by both search engines and assistive technologies. The outline below maps IDs and classes to their purpose and the related CSS hooks.

## Page outline
- `<header class="site-header">` wraps the brand, navigation list, and sign-in button.
- `<main>` contains the hero, feature grid, and testimonials.
  - `<section id="hero">` serves as the primary call-to-action zone with headline, copy, and two CTA buttons.
  - `<section id="features">` holds the feature cards inside a `.feature-grid` container.
  - `<section id="testimonials">` provides social proof in a `.testimonial-rail` layout.
- `<footer>` closes with quick links and copyright text.

## Utility classes
- `.container` centers content and constrains the max width.
- `.btn` provides shared button styling, extended by `.btn-primary` and `.btn-outline` modifiers.
- `.card` is reused by feature and testimonial blocks for consistent padding and shadows.
- `.muted` softens supporting text and captions.

## Loader block
The preloader markup stays above the main content in the HTML file:

```html
<div class="preloader-container" aria-label="Loading VodGate">
  <div class="preloader"></div>
  <div class="letter">V</div>
  <div class="loading-text">Loading...</div>
</div>
```

The preloader fades out when you remove the `.active` class or hide it via JavaScript once your app is ready.
