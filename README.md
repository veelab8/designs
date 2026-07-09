# Rethinking an Economic Development CRM Experience

Static implementation of the "CRM Trust Hero" case study page, built from a
Claude Design export. Calm, editorial portfolio styling: ivory canvas, ink
text, clay/sage accents, General Sans throughout.

## Structure

- `index.html` — the full case study page (hero through footer)
- `css/styles.css` — design tokens (colors, type, spacing) plus all component
  and layout styles
- `assets/logo-heart.svg` — brand mark

## Viewing

No build step. Open `index.html` directly, or serve the folder:

```
python3 -m http.server 8000
```

## Notes

- This page was extracted from a larger design bundle that also included a
  homepage (`Homepage.dc.html`). Only the CRM case study was in scope here,
  so the top-nav "Home"/"About" links and the footer "Back to home" link
  point to `#` rather than a page that doesn't exist in this repo yet.
- Social links (LinkedIn, Dribbble, GitHub) in the footer are placeholders
  from the original design — swap in real URLs when available.
- Desktop-first layout with a mobile breakpoint added (source design had no
  responsive rules of its own).
