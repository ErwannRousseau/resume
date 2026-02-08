# Slidev CV Theme

Minimal one-page CV theme built with Slidev.

## Overview

- Portrait A4 layout (`aspectRatio: 210/297`)
- Header with photo on the left and identity/contact on the right
- Compact typography tuned for a single-page CV export
- Markdown-first content in `slides.md`

## Project Structure

```text
.
├── slides.md
├── layouts/
│   ├── cv-header.vue
│   ├── cv-section.vue
│   └── cv-two-cols.vue
├── styles/
│   └── index.css
├── public/
│   └── photo-placeholder.svg
└── package.json
```

## Run

```bash
pnpm install
pnpm dev
pnpm run build
pnpm run export
```

- `pnpm dev`: local preview
- `pnpm run build`: production build
- `pnpm run export`: PDF export (`cv-prenom-nom.pdf`)

## Content Authoring

Edit only `slides.md` for CV content.

- Keep your content in French if needed.
- Keep the CV on a single slide.
- Use short bullet points to avoid overflow.

Header data is configured in the first frontmatter block:

```yaml
name: Name Surname
jobTitle: Job Title
photo: /photo-placeholder.svg
email: email@example.com
phone: "+33 6 12 34 56 78"
location: Paris, France
linkedin: linkedin.com/in/prenomnom
github: github.com/prenomnom
website: prenomnom.dev
```

## Theme Customization

Main style tokens are in `styles/index.css`:

- `--cv-primary`
- `--cv-text`
- `--cv-muted`
- `--cv-border`

For tighter layout density, adjust:

- `.slidev-layout.cv-page` (`padding`, `font-size`, `line-height`)
- `.cv-header-block` and `.cv-photo-frame`
- heading and list spacing under `.cv-content`

## Notes

- `slides.md` remains the source of truth for CV content.
- Layout and style logic stays in `layouts/` and `styles/index.css`.
