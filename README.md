# Mohamed Abdelnaby — Videographer & Editor Portfolio

A bilingual-ready, single-page portfolio for Mohamed Abdelnaby, presenting video production, editing, brand films, advertising work, and selected creative projects.

## Purpose

The site is designed as a visual portfolio rather than a general business website. It prioritizes project playback, clear creative positioning, responsive navigation, and a compact presentation of selected work.

## Current implementation

- Single-page experience with multiple in-page views.
- English and Arabic language direction support.
- Project gallery with video and poster assets.
- Responsive layout for desktop and mobile.
- Custom visual system using Manrope, DM Mono, and IBM Plex Sans Arabic.
- Inline HTML, CSS, and JavaScript currently live in `index.html`.

## Technology

- HTML5.
- CSS3.
- Vanilla JavaScript.
- Browser storage for language preference.
- Locally stored project media.
- Google Fonts for typography.

## Repository structure

```text
.
├── assets/
│   ├── projects/       # Project videos and poster/thumbnail images
│   └── ...             # Portraits, identity, and supporting media
└── index.html          # Portfolio structure, styles, and interactions
```

## Run locally

The project is static and does not require npm for a basic preview.

```bash
python -m http.server 8080
```

Open http://localhost:8080.

A static HTTP server is recommended for consistent browser behavior. Ensure the complete `assets/` directory is included when deploying.

## Media and performance notes

Video assets are a major part of this portfolio. Before release:

- Keep poster images available for every video.
- Prefer efficient video encoding and provide mobile-friendly dimensions.
- Avoid downloading every project video immediately on page load.
- Verify playback on mobile data, low-power devices, and browsers with autoplay restrictions.
- Preserve captions or descriptive text for work where context is important.

## Ownership and credits

The portfolio presents Mohamed Abdelnaby's creative work. Keep project ownership, client permissions, music licenses, footage rights, and contributor credits accurate. Do not redistribute private client deliverables or licensed music without permission.

## Maintenance checklist

- Test English and Arabic layouts after content edits.
- Check every project video and poster path.
- Verify keyboard focus and reduced-motion behavior.
- Keep media sizes reasonable and avoid committing temporary exports or source caches.
- Add a confirmed public domain and absolute social-preview metadata when the production URL is known.
