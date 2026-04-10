# Cheerful Heart Mission Website

## Project Overview
Astro website for Cheerful Heart Mission, a Christian humanitarian nonprofit
serving the DR/Haiti border region through health, education, and economic
development programs.

## Key References
- `style-guide.md` — Brand colors, typography, components, layout grid, accessibility requirements
- `writing-style-guide.md` — Tone, voice, content patterns
- `content/` — Page content in markdown (home, donate, volunteer, missions, etc.)
- `images/` — Photos organized by category (branding, dental, food-security, general, music, sanitation)

## Tech Stack
- **Framework**: Astro (static site)
- **Styling**: Tailwind CSS v4
- **Deployment**: Vercel
- **Fonts**: Lato (headings/UI), Source Serif 4 (body/content) via Google Fonts

## Conventions
- Read `style-guide.md` before creating any new component or page
- Use content from `content/` files — do not invent copy
- Follow the brand color palette and typography defined in the style guide
- All images must have descriptive alt text (accessibility requirement from style guide)
- Mobile-first responsive design
- Maximum line length: 75 characters (~680px at body size)

## Brand Colors
- CHM Red: #A40E13
- Deep Teal: #1A5E63
- Warm Gold: #D4942A
- Charcoal: #1E2328
- Warm Ivory: #FAF7F2

## Project Structure
```
src/
  layouts/     — Base layouts
  components/  — Reusable UI components
  pages/       — Astro pages (file-based routing)
  styles/      — Global styles (global.css with Tailwind)
public/
  images/      — Site images organized by category
content/       — Source content markdown files
```

## Commands
- `npm run dev` — Start dev server (port 4321)
- `npm run build` — Production build
- `npm run preview` — Preview production build
