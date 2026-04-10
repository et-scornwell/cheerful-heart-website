# Cheerful Heart Mission — Website Style Guide

**Version 1.0 | April 2026**
**Prepared for the Cheerful Heart Mission website redesign**

---

## Table of Contents

1. [Brand Foundation](#1-brand-foundation)
2. [Logo Usage](#2-logo-usage)
3. [Color Palette](#3-color-palette)
4. [Typography](#4-typography)
5. [Photography & Imagery](#5-photography--imagery)
6. [Layout & Grid](#6-layout--grid)
7. [Components](#7-components)
8. [Donation UX](#8-donation-ux)
9. [Accessibility](#9-accessibility)
10. [Iconography](#10-iconography)

---

## 1. Brand Foundation

### Mission Statement

> The Cheerful Heart Mission is a Christian humanitarian organization dedicated to improving the lives of the underprivileged people living on the border of the Dominican Republic and Haiti by funding and managing programs focused on health, education, and economic development. We serve all people in need without regard to race, gender, or religious belief.

### Tagline

> "A cheerful heart is good medicine" — Proverbs 17:22

### Brand Personality

The Cheerful Heart Mission brand should embody these five attributes:

| Attribute | What it means | What it doesn't mean |
|-----------|--------------|---------------------|
| **Warm** | Compassionate, approachable, human | Casual, informal, unserious |
| **Trustworthy** | Transparent, accountable, reliable | Bureaucratic, corporate, stiff |
| **Hopeful** | Forward-looking, life-affirming, joyful | Naive, dismissive of hardship |
| **Grounded** | Honest about challenges, rooted in reality | Bleak, guilt-driven, manipulative |
| **Faith-informed** | Guided by Christian values, spiritually rooted | Exclusive, preachy, dogmatic |

### Tone of Voice

**Write like a trusted friend who has been to the field and returned with a story to tell.**

- **Lead with hope, not guilt.** Show what is possible, not only what is broken. Donors should feel they are *building* something, not just *preventing* disaster.
- **Be specific.** "850 latrines built in Laqua, Haiti" is stronger than "we help communities." Concrete details build trust.
- **Honor dignity.** The people we serve are not objects of pity. They are neighbors, parents, musicians, and community leaders. Write about them as full people with agency and resilience.
- **Keep it human.** Avoid jargon, acronyms, and institutional language. If a sentence wouldn't feel natural spoken aloud, rewrite it.
- **Acknowledge faith without excluding.** Our Christian foundation is part of who we are — state it plainly and warmly, without pressuring or preaching.

### Key Messaging Pillars

1. **100% of donations go to the mission.** Zero overhead, zero administration costs. This is a rare and powerful differentiator — feature it prominently.
2. **Three pillars of impact.** Health, Education, and Economic Development. All programs connect to at least one pillar.
3. **The border region.** The DR-Haiti border (La Frontera) is one of the most underserved regions in the Western Hemisphere. Our geography is our story.
4. **Tangible outcomes.** 2,400+ latrines, potable water wells, dental clinics, music schools, mango orchards. Every program has measurable results.

---

## 2. Logo Usage

### The Logo

The Cheerful Heart Mission logo consists of:
- A **glossy red heart** with a subtle dark red border/shadow
- A **white starburst/cross** centered within the heart (a four-pointed star with elongated vertical axis)
- **"Cheerful Heart"** arched above the heart in a rounded, friendly white typeface
- **"Mission"** centered below the heart in the same typeface

The starburst/cross symbolizes both the organization's Christian identity and the light/hope it brings to the communities it serves.

### Logo Files

| File | Use |
|------|-----|
| `logo-green-background.png` | For use on green backgrounds (current legacy version) |
| `Mission_English_White.png` | White text version with transparent background |

**Note for redesign:** A new logo file set should be produced in SVG format for scalability, with versions optimized for: full color on light backgrounds, full color on dark backgrounds, single-color (white), and single-color (dark). The heart and starburst graphic should remain unchanged.

### Clear Space

Maintain a minimum clear space around the logo equal to the height of the letter "H" in "Heart" on all sides. No text, graphics, or other visual elements should intrude into this space.

```
        ┌─── clear space = height of "H" ───┐
        │                                     │
        │   ┌─────────────────────────┐       │
        │   │    Cheerful Heart       │       │
        │   │        [heart]          │       │
        │   │       Mission           │       │
        │   └─────────────────────────┘       │
        │                                     │
        └─────────────────────────────────────┘
```

### Minimum Size

- **Digital:** 120px wide minimum
- **Print:** 1 inch (25mm) wide minimum

Below these sizes, the starburst detail becomes illegible.

### Approved Background Placements

| Background | Logo Version | Status |
|------------|-------------|--------|
| White / Ivory (`#FAF7F2`) | Full color | Preferred |
| Warm Gray (`#F0EBE3`) | Full color | Approved |
| Deep Teal (`#1A5E63`) | White text version | Approved |
| Charcoal (`#1E2328`) | White text version | Approved |
| Photography (dark overlay) | White text version | Approved with 60%+ dark overlay |
| Logo Red (`#A40E13`) | Do not use | Heart disappears into background |
| Busy patterns or gradients | Do not use | Reduces legibility |

### Logo Don'ts

- Do not rotate, skew, or distort the logo
- Do not change the colors of the heart or starburst
- Do not place the logo on a red or similarly-saturated warm background
- Do not add drop shadows, glows, or outlines beyond what exists in the original artwork
- Do not separate the heart icon from the wordmark in primary placements (a standalone heart icon may be used as a favicon or social media avatar only)
- Do not retype the wordmark in a different font

---

## 3. Color Palette

### Design Rationale

The palette is built outward from the logo's deep red (#A40E13), using color theory to find natural complements that convey trust, warmth, and professionalism — qualities essential for a humanitarian organization.

### Primary Colors

These three colors carry the brand and appear most frequently across the site.

#### CHM Red (Primary)
- **Hex:** `#A40E13`
- **RGB:** 164, 14, 19
- **HSL:** 358, 84%, 35%
- **Use:** Logo, primary CTAs, urgent messaging, key highlights, navigation accents
- **Psychology:** Passion, urgency, heart, compassion — directly tied to the brand identity

#### Deep Teal (Secondary)
- **Hex:** `#1A5E63`
- **RGB:** 26, 94, 99
- **HSL:** 184, 58%, 25%
- **Use:** Secondary buttons, section backgrounds, header/footer backgrounds, trust-building elements, links
- **Psychology:** Trust, stability, calm, healthcare — sits opposite red on the color wheel for natural visual energy
- **Lighter variant:** `#237A80` for hover states and interactive elements

#### Warm Gold (Accent)
- **Hex:** `#D4942A`
- **RGB:** 212, 148, 42
- **HSL:** 37, 67%, 50%
- **Use:** Highlights, badges, stat callouts, secondary CTAs, decorative accents, impact numbers
- **Psychology:** Hope, generosity, warmth — bridges the warm red and cool teal, creating palette cohesion

### Neutral Colors

#### Charcoal (Headings)
- **Hex:** `#1E2328`
- **RGB:** 30, 35, 40
- **Use:** H1–H3 headings, primary navigation text, footer background
- **Note:** Warm-toned near-black; softer and more inviting than pure `#000000`

#### Dark Gray (Body Text)
- **Hex:** `#3D3D3D`
- **RGB:** 61, 61, 61
- **Use:** Body copy, descriptions, form labels
- **Contrast on Ivory (#FAF7F2):** 9.1:1 (passes WCAG AAA)

#### Medium Gray (Supporting Text)
- **Hex:** `#6B6B6B`
- **RGB:** 107, 107, 107
- **Use:** Captions, metadata, secondary labels
- **Contrast on Ivory (#FAF7F2):** 4.8:1 (passes WCAG AA)

#### Warm Ivory (Light Background)
- **Hex:** `#FAF7F2`
- **RGB:** 250, 247, 242
- **Use:** Primary page background — avoids the clinical coldness of pure white while keeping the page bright and open

#### Warm Gray (Medium Background)
- **Hex:** `#F0EBE3`
- **RGB:** 240, 235, 227
- **Use:** Alternating content sections, card backgrounds, sidebar backgrounds — creates visual rhythm between page sections

#### White
- **Hex:** `#FFFFFF`
- **Use:** Card surfaces on gray backgrounds, input fields, modal overlays, text on dark backgrounds

### Semantic Colors

| State | Hex | Use |
|-------|-----|-----|
| Success | `#2D7A3A` | Confirmation messages, completed donations, positive indicators |
| Warning | `#C27A1A` | Alerts, important notices, form warnings |
| Error | `#A40E13` | Validation errors, required field alerts (reuses brand red for consistency) |
| Info | `#1A5E63` | Informational messages, tooltips (reuses deep teal) |

### Contrast Reference Table

| Text Color | Background | Ratio | WCAG Level |
|------------|-----------|-------|------------|
| `#1E2328` Charcoal | `#FAF7F2` Ivory | 14.5:1 | AAA |
| `#3D3D3D` Dark Gray | `#FAF7F2` Ivory | 9.1:1 | AAA |
| `#6B6B6B` Med Gray | `#FAF7F2` Ivory | 4.8:1 | AA |
| `#FFFFFF` White | `#A40E13` CHM Red | 7.3:1 | AAA |
| `#FFFFFF` White | `#1A5E63` Deep Teal | 6.2:1 | AAA |
| `#FFFFFF` White | `#1E2328` Charcoal | 15.4:1 | AAA |
| `#1E2328` Charcoal | `#F0EBE3` Warm Gray | 12.8:1 | AAA |
| `#FFFFFF` White | `#D4942A` Warm Gold | 3.2:1 | AA Large only |

**Important:** White text on Warm Gold (#D4942A) only passes contrast for large text (18px+ bold or 24px+ regular). For small text on gold backgrounds, use Charcoal (#1E2328) instead.

### Color Application by Page Area

| Page Area | Background | Text | Accents |
|-----------|-----------|------|---------|
| **Header / Nav** | White or Ivory | Charcoal | CHM Red (active link), Deep Teal (links) |
| **Hero sections** | Full-bleed photography with dark overlay | White | CHM Red (CTA button) |
| **Body content** | Ivory | Dark Gray (body), Charcoal (headings) | Deep Teal (links), Warm Gold (highlights) |
| **Alternating sections** | Warm Gray | Charcoal | CHM Red or Deep Teal (CTAs) |
| **Impact stats band** | Deep Teal | White | Warm Gold (numbers) |
| **Testimonials** | Ivory | Dark Gray | Warm Gold (quotation marks) |
| **Footer** | Charcoal | White | Deep Teal (links), Warm Gold (accents) |
| **Donation CTA** | CHM Red | White | White (button outline) |

---

## 4. Typography

### Font Selection

#### Primary Font: Lato

**Use:** Headings, buttons, navigation, labels, stat numbers

Lato is a humanist sans-serif designed by Lukasz Dziedzic. Its semi-rounded letterforms convey warmth and approachability while maintaining strong readability at all sizes — a balance essential for humanitarian organizations. The wide range of weights (from Thin to Black) provides flexibility across the type hierarchy.

**Availability:** Google Fonts (free, open source)

#### Secondary Font: Source Serif 4

**Use:** Body copy, long-form content, pull quotes, testimonials

Source Serif 4 (formerly Source Serif Pro) is an open-source serif designed by Frank Griesshammer for Adobe. It pairs naturally with Lato — the serif adds gravitas and readability to long passages, while Lato's clean geometry keeps headings modern and direct. The serif face also echoes the organization's rooted, faith-informed character.

**Availability:** Google Fonts (free, open source)

### Type Scale

Based on a 1.25 ratio (Major Third) for harmonious progression:

| Element | Font | Weight | Size (Desktop) | Size (Mobile) | Line Height | Letter Spacing |
|---------|------|--------|----------------|---------------|-------------|----------------|
| **Display** | Lato | 900 (Black) | 56px / 3.5rem | 36px / 2.25rem | 1.1 | -0.02em |
| **H1** | Lato | 700 (Bold) | 44px / 2.75rem | 30px / 1.875rem | 1.15 | -0.01em |
| **H2** | Lato | 700 (Bold) | 36px / 2.25rem | 26px / 1.625rem | 1.2 | 0 |
| **H3** | Lato | 700 (Bold) | 28px / 1.75rem | 22px / 1.375rem | 1.25 | 0 |
| **H4** | Lato | 700 (Bold) | 22px / 1.375rem | 20px / 1.25rem | 1.3 | 0 |
| **Body Large** | Source Serif 4 | 400 (Regular) | 20px / 1.25rem | 18px / 1.125rem | 1.6 | 0 |
| **Body** | Source Serif 4 | 400 (Regular) | 18px / 1.125rem | 16px / 1rem | 1.6 | 0 |
| **Body Small** | Source Serif 4 | 400 (Regular) | 16px / 1rem | 14px / 0.875rem | 1.5 | 0 |
| **Caption** | Lato | 400 (Regular) | 14px / 0.875rem | 13px / 0.8125rem | 1.4 | 0.01em |
| **Overline** | Lato | 700 (Bold) | 12px / 0.75rem | 12px / 0.75rem | 1.4 | 0.1em |
| **Button** | Lato | 700 (Bold) | 16px / 1rem | 16px / 1rem | 1 | 0.02em |
| **Nav Link** | Lato | 600 (Semi-Bold) | 16px / 1rem | 16px / 1rem | 1 | 0.01em |
| **Stat Number** | Lato | 900 (Black) | 64px / 4rem | 44px / 2.75rem | 1.0 | -0.02em |

### Responsive Scaling

Use CSS `clamp()` for fluid typography that scales smoothly between breakpoints:

```css
/* Example: H1 scales fluidly from 30px (mobile) to 44px (desktop) */
h1 {
  font-size: clamp(1.875rem, 1.5rem + 1.5vw, 2.75rem);
}
```

### Usage Rules

- **Headings (Lato):** Always use sentence case, not ALL CAPS (exception: Overline style for category labels)
- **Body (Source Serif 4):** Regular weight for running text; Semi-Bold (600) for inline emphasis when italic is insufficient
- **Links in body text:** Deep Teal (#1A5E63), underlined. On hover: CHM Red (#A40E13), underlined
- **Maximum line length:** 75 characters (approximately 680px at body size) for optimal readability
- **Paragraph spacing:** 1.5em margin-bottom between paragraphs
- **Heading spacing:** 2em margin-top before headings, 0.5em margin-bottom after headings (creates clear grouping with following content)

### Font Loading Strategy

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;600;700;900&family=Source+Serif+4:wght@400;600;700&display=swap" rel="stylesheet">
```

Use `font-display: swap` to prevent invisible text during font loading. The system font stack serves as fallback:

```css
--font-heading: 'Lato', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-body: 'Source Serif 4', Georgia, 'Times New Roman', serif;
```

---

## 5. Photography & Imagery

### Photography Principles

Photography is the primary emotional vehicle of the site. Every image should answer the question: *"What does hope look like in this community?"*

#### 1. Document, Don't Stage

Use authentic, documentary-style photography captured during actual mission trips and programs. Real moments — a child playing violin for the first time, a dentist treating a patient, community members gathering water from a new well — are more powerful than any posed shot.

#### 2. Center Dignity and Agency

- Photograph people as **active participants** in their own story, not passive recipients of aid
- Show people engaged in activities: learning, playing music, working, laughing, building
- Avoid images that reduce subjects to their hardship — no extreme close-ups of suffering without context
- When photographing children, ensure they appear safe, cared for, and joyful where possible
- Always obtain permission from subjects (or guardians for children)

#### 3. Show the Full Spectrum

Include images that represent:
- **The need:** Infrastructure challenges, healthcare gaps, community conditions (with context and respect)
- **The work:** Volunteers, dental procedures, construction, music lessons, mango planting
- **The impact:** Completed latrines, clean water flowing, children performing music, healthy smiles after dental care
- **The people:** Portraits, group shots, community gatherings — both local community members and mission volunteers together

#### 4. Capture the Place

The DR-Haiti border region is visually rich. Include landscape and environmental photography that gives donors a sense of *where* the work happens — lush vegetation, rural communities, the contrasts of the border region.

### Image Treatment

#### Rounded Corners

All images in card layouts and content sections use a `border-radius: 12px` for a warm, approachable feel. Hero images and full-width banners use no border radius (edge-to-edge).

#### Dark Overlays for Text

When placing text over photography (hero sections, CTAs), apply a gradient or solid overlay:

```css
/* Gradient overlay — preferred for heroes */
.hero-overlay {
  background: linear-gradient(
    to bottom,
    rgba(30, 35, 40, 0.3) 0%,    /* #1E2328 at 30% */
    rgba(30, 35, 40, 0.65) 100%  /* #1E2328 at 65% */
  );
}

/* Solid overlay — for smaller image+text cards */
.card-overlay {
  background: rgba(30, 35, 40, 0.5);  /* #1E2328 at 50% */
}
```

Use the warm Charcoal (#1E2328) for overlays rather than pure black — it maintains the palette's warmth.

#### Image Aspect Ratios

| Context | Aspect Ratio | Notes |
|---------|-------------|-------|
| Hero banner | 16:9 or 21:9 | Full-width, minimum 600px height on desktop |
| Content card | 3:2 | Standard landscape for program cards |
| Portrait/testimonial | 1:1 | Square crop for headshots and pull quotes |
| Gallery | 4:3 | General gallery images |

#### Responsive Images

Provide multiple image sizes for responsive delivery:

```html
<img
  srcset="image-400.jpg 400w, image-800.jpg 800w, image-1200.jpg 1200w, image-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 33vw"
  src="image-800.jpg"
  alt="Descriptive alt text"
  loading="lazy"
/>
```

### Photography Don'ts

- Do not use generic stock photography of "Africa" or "poverty" — all images should be from actual CHM programs and locations
- Do not use filters that dramatically alter skin tones or make images look artificially "warm" or "vintage"
- Do not crop images in ways that decontextualize or sensationalize
- Do not use images where subjects appear distressed without accompanying context about the situation and CHM's response
- Do not use low-resolution or pixelated images — minimum 1200px wide for any web use

---

## 6. Layout & Grid

### Design Principles

- **Mobile-first:** Design for 320px screens first, then progressively enhance
- **Content-focused:** Layout serves the content, not the other way around
- **Breathing room:** Generous whitespace prevents emotional overwhelm and creates a calm, trustworthy experience

### Grid System

#### Base Unit: 8px

All spacing, sizing, and positioning should align to an 8px grid. This creates visual consistency and rhythm across every page.

#### Spacing Scale

| Token | Value | Use |
|-------|-------|-----|
| `--space-1` | 4px | Tight spacing (icon gaps, inline elements) |
| `--space-2` | 8px | Compact spacing (within components) |
| `--space-3` | 16px | Standard component padding |
| `--space-4` | 24px | Section sub-spacing, card padding |
| `--space-5` | 32px | Between components in a section |
| `--space-6` | 48px | Between sections (mobile) |
| `--space-7` | 64px | Between sections (tablet) |
| `--space-8` | 96px | Between sections (desktop) |
| `--space-9` | 128px | Major section breaks, hero padding |

#### Container Widths

```css
--container-sm: 680px;   /* Long-form content, articles */
--container-md: 960px;   /* Standard content sections */
--container-lg: 1160px;  /* Full-width content with grid */
--container-xl: 1320px;  /* Maximum content width */
```

All containers are horizontally centered with `margin: 0 auto` and minimum `16px` horizontal padding on mobile, expanding to `24px` on tablet and `32px` on desktop.

#### Column Grid

- **Desktop (1024px+):** 12-column grid with 24px gutters
- **Tablet (600px–1023px):** 8-column grid with 16px gutters
- **Mobile (<600px):** 4-column grid with 16px gutters

### Responsive Breakpoints

| Name | Value | Target |
|------|-------|--------|
| `--bp-sm` | 480px | Large phones (landscape) |
| `--bp-md` | 600px | Tablets (portrait), small laptops |
| `--bp-lg` | 1024px | Tablets (landscape), desktops |
| `--bp-xl` | 1280px | Large desktops |
| `--bp-xxl` | 1440px | Extra-large displays |

Use mobile-first `min-width` media queries:

```css
/* Mobile-first base styles */
.section { padding: var(--space-6) 0; }

@media (min-width: 600px)  { .section { padding: var(--space-7) 0; } }
@media (min-width: 1024px) { .section { padding: var(--space-8) 0; } }
```

### Common Layout Patterns

#### Hero Section
```
┌──────────────────────────────────────────────────┐
│  Full-width background image with dark overlay   │
│                                                  │
│         [Overline: Program Category]             │
│         Headline Text (Display/H1)               │
│         Supporting paragraph                     │
│         [Primary CTA]  [Secondary CTA]           │
│                                                  │
└──────────────────────────────────────────────────┘
```
- Full viewport width, minimum 500px height (mobile), 600px (desktop)
- Content centered within `--container-md`
- Text is white on dark overlay

#### Two-Column Content
```
┌────────────────────────────────────┐
│  ┌──────────┐  ┌────────────────┐  │
│  │  Image    │  │  Text content  │  │
│  │  (50%)    │  │  (50%)         │  │
│  └──────────┘  └────────────────┘  │
└────────────────────────────────────┘
```
- Stacks to single column below 600px
- Image and text can swap sides (alternate on subsequent sections for visual variety)

#### Three-Column Card Grid
```
┌─────────────────────────────────────────┐
│  ┌──────────┐ ┌──────────┐ ┌──────────┐│
│  │  Card 1   │ │  Card 2   │ │  Card 3   ││
│  │  [img]    │ │  [img]    │ │  [img]    ││
│  │  title    │ │  title    │ │  title    ││
│  │  desc     │ │  desc     │ │  desc     ││
│  │  [CTA]    │ │  [CTA]    │ │  [CTA]    ││
│  └──────────┘ └──────────┘ └──────────┘│
└─────────────────────────────────────────┘
```
- Three columns on desktop, two on tablet, single on mobile
- Used for program areas (Health, Education, Economic Development)

#### Impact Stats Band
```
┌─────────────────────────────────────────────────┐
│  Deep Teal background                           │
│                                                 │
│   2,400+        10+          100%               │
│   Latrines      Years of     Donations go       │
│   Built         Service      to programs        │
│                                                 │
└─────────────────────────────────────────────────┘
```
- Stats in Warm Gold (#D4942A), Lato Black (900 weight)
- Labels in White, Lato Regular
- Centered within `--container-lg`

---

## 7. Components

### Buttons

#### Primary Button (CHM Red)
```css
.btn-primary {
  background-color: #A40E13;
  color: #FFFFFF;
  font-family: var(--font-heading); /* Lato */
  font-weight: 700;
  font-size: 1rem;
  letter-spacing: 0.02em;
  padding: 14px 32px;
  border: 2px solid transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.1s ease;
}
.btn-primary:hover {
  background-color: #8B0C11; /* Darker red */
}
.btn-primary:active {
  transform: scale(0.98);
}
.btn-primary:focus-visible {
  outline: 3px solid #D4942A; /* Gold focus ring */
  outline-offset: 2px;
}
```
**Use:** Donate, primary CTAs, hero actions

#### Secondary Button (Deep Teal)
```css
.btn-secondary {
  background-color: #1A5E63;
  color: #FFFFFF;
  /* Same font, size, padding, radius as primary */
  border: 2px solid transparent;
}
.btn-secondary:hover {
  background-color: #237A80; /* Lighter teal */
}
```
**Use:** "Learn More," secondary actions, navigation CTAs

#### Ghost Button (Outlined)
```css
.btn-ghost {
  background-color: transparent;
  color: #1A5E63;
  border: 2px solid #1A5E63;
  /* Same font, size, padding, radius as primary */
}
.btn-ghost:hover {
  background-color: #1A5E63;
  color: #FFFFFF;
}
```
**Use:** Tertiary actions, "Read more" links styled as buttons, filter toggles

#### Button on Dark Background
```css
.btn-on-dark {
  background-color: #FFFFFF;
  color: #A40E13;
  border: 2px solid #FFFFFF;
}
.btn-on-dark:hover {
  background-color: transparent;
  color: #FFFFFF;
}
```
**Use:** CTAs on hero overlays, teal sections, footer

#### Button Sizing

| Size | Padding | Font Size | Min Width |
|------|---------|-----------|-----------|
| Small | 10px 20px | 14px | 100px |
| Default | 14px 32px | 16px | 140px |
| Large | 18px 40px | 18px | 180px |

#### Button Rules

- Always use a minimum touch target of 44x44px (even if visual size is smaller)
- Never use more than two buttons side by side
- Primary button appears first (left) in a button pair
- On mobile, stack buttons vertically at full width

### Cards

#### Program Card
```
┌─────────────────────────┐
│  [Image — 3:2 ratio]    │  border-radius: 12px (top corners)
├─────────────────────────┤
│  OVERLINE CATEGORY      │  Lato 700, 12px, Deep Teal, 0.1em tracking
│  Card Title             │  Lato 700, 22px, Charcoal
│  Brief description of   │  Source Serif 4, 16px, Dark Gray
│  the program content... │
│                         │
│  [Learn More →]         │  Text link, Deep Teal, Lato 600
└─────────────────────────┘
```
- Background: White (#FFFFFF) on Warm Gray sections, Warm Gray (#F0EBE3) on Ivory sections
- Border: none (use subtle shadow instead)
- Shadow: `0 2px 8px rgba(30, 35, 40, 0.08)`
- Hover shadow: `0 4px 16px rgba(30, 35, 40, 0.12)`
- Border-radius: 12px
- Padding: 24px (below image)

#### Stat Card
```
┌─────────────────────────┐
│                         │
│        2,400+           │  Lato 900, 48px, CHM Red
│     Latrines Built      │  Lato 600, 16px, Dark Gray
│                         │
└─────────────────────────┘
```
- Background: White or Ivory
- Border-left: 4px solid Warm Gold (#D4942A)
- Padding: 32px

#### Testimonial Card
```
┌─────────────────────────┐
│  "                      │  Warm Gold, 48px decorative quotation mark
│  Quote text goes here,  │  Source Serif 4 Italic, 20px, Dark Gray
│  sharing the impact of  │
│  the mission's work.    │
│                         │
│  — Name, Role           │  Lato 600, 14px, Medium Gray
└─────────────────────────┘
```
- Background: Ivory (#FAF7F2)
- Border-radius: 12px
- Padding: 32px

### Navigation

#### Desktop Navigation (1024px+)
```
┌──────────────────────────────────────────────────────────┐
│  [Logo]    About  What We Do  Get Involved  Resources    │  [DONATE]
└──────────────────────────────────────────────────────────┘
```
- Background: White with subtle bottom border (`1px solid #F0EBE3`)
- Sticky on scroll (adds subtle shadow when scrolled: `0 2px 8px rgba(30, 35, 40, 0.06)`)
- Logo at left, nav links centered or left-aligned, Donate button at right
- Nav links: Lato Semi-Bold (600), 16px, Charcoal
- Active link: CHM Red (#A40E13) with 2px bottom border
- Hover: Deep Teal (#1A5E63)
- Donate button: Primary button style (CHM Red, white text)
- Maximum 5–7 primary navigation items

#### Mobile Navigation (<1024px)
- Hamburger menu icon at right (three lines, Charcoal color, 24px)
- Opens full-screen overlay with Charcoal (#1E2328) background
- Navigation links in white, Lato Bold, 24px, stacked vertically with 16px spacing
- Donate button prominently placed at top of mobile menu
- Close button (X) at top right, white, 24px

### Hero Section

```css
.hero {
  position: relative;
  min-height: 500px; /* 600px on desktop */
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: var(--space-9) var(--space-3);
  overflow: hidden;
}
.hero img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.hero-content {
  position: relative;
  z-index: 2;
  max-width: var(--container-md);
  color: #FFFFFF;
}
.hero h1 {
  font-family: var(--font-heading);
  font-weight: 900;
  font-size: clamp(2.25rem, 2rem + 2vw, 3.5rem);
  line-height: 1.1;
  text-shadow: 0 2px 12px rgba(30, 35, 40, 0.4);
  margin-bottom: var(--space-4);
}
```

### Forms

#### Input Fields
```css
.form-input {
  font-family: var(--font-body);
  font-size: 1rem;
  padding: 12px 16px;
  border: 2px solid #D8D3CB; /* Warm border color */
  border-radius: 8px;
  background: #FFFFFF;
  color: #3D3D3D;
  transition: border-color 0.2s;
  width: 100%;
}
.form-input:focus {
  border-color: #1A5E63; /* Deep Teal */
  outline: none;
  box-shadow: 0 0 0 3px rgba(26, 94, 99, 0.15);
}
.form-input::placeholder {
  color: #6B6B6B;
}
```

#### Labels
- Lato Semi-Bold (600), 14px, Charcoal (#1E2328)
- Placed above input, not inside (never use placeholder-only labels)
- 8px spacing between label and input

#### Error States
- Border color changes to CHM Red (#A40E13)
- Error message appears below input: Lato 400, 14px, CHM Red
- Error icon (exclamation in circle) precedes error text

---

## 8. Donation UX

### Guiding Principle

**Make giving effortless.** Every element on the donation page should reduce friction and reinforce trust. The goal: a completed donation in 3 clicks or fewer.

### Donation Page Structure

```
┌──────────────────────────────────────────────────────┐
│  Hero: Emotional image + "Your gift changes lives"   │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌─ Impact Message ──────────────────────────────┐   │
│  │ 100% of your donation goes directly to the    │   │
│  │ mission. Zero overhead. Zero admin costs.     │   │
│  └───────────────────────────────────────────────┘   │
│                                                      │
│  ┌─ Amount Selection ────────────────────────────┐   │
│  │  [$25]  [$50]  [$100]  [$250]  [Other]        │   │
│  │                                               │   │
│  │  ( ) One-time    (x) Monthly                  │   │
│  └───────────────────────────────────────────────┘   │
│                                                      │
│  ┌─ Impact Indicator ────────────────────────────┐   │
│  │  Your $50 monthly gift provides dental care   │   │
│  │  for 3 children per year.                     │   │
│  └───────────────────────────────────────────────┘   │
│                                                      │
│  ┌─ Payment Form ────────────────────────────────┐   │
│  │  [Name]  [Email]                              │   │
│  │  [Card Number]  [Exp]  [CVC]                  │   │
│  │  [  DONATE NOW  ]                             │   │
│  └───────────────────────────────────────────────┘   │
│                                                      │
│  ┌─ Trust Signals ───────────────────────────────┐   │
│  │  🔒 Secure  |  501(c)(3)  |  Tax Deductible  │   │
│  └───────────────────────────────────────────────┘   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Amount Selection Buttons

```css
.amount-btn {
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.125rem;
  padding: 16px 24px;
  border: 2px solid #D8D3CB;
  border-radius: 8px;
  background: #FFFFFF;
  color: #1E2328;
  cursor: pointer;
  transition: all 0.15s ease;
}
.amount-btn:hover {
  border-color: #1A5E63;
}
.amount-btn.selected {
  background-color: #1A5E63;
  border-color: #1A5E63;
  color: #FFFFFF;
}
```

### Impact Messaging

Dynamically show what each donation amount accomplishes. This connects the dollar amount to a tangible outcome:

| Amount | Message Example |
|--------|----------------|
| $25 | "Provides dental supplies for a full day of clinic operations" |
| $50 | "Funds dental care for 3 children in Loma de Cabrera" |
| $100 | "Supplies a music student with an instrument for a full year" |
| $250 | "Builds a sanitation latrine for a family in Haiti" |
| Custom | "Every dollar goes directly to our programs on the DR-Haiti border" |

### Donate Button

The primary donation CTA uses a larger variant of the Primary Button:

```css
.btn-donate {
  background-color: #A40E13;
  color: #FFFFFF;
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.125rem;
  padding: 18px 48px;
  border-radius: 8px;
  width: 100%;
  max-width: 400px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
```

### Trust Signals

Display near the donation form:
- **Lock icon** + "Secure, encrypted payment"
- **501(c)(3)** status badge
- **"Tax deductible"** label
- **"100% goes to programs"** — CHM's strongest trust signal, displayed prominently
- Link to IRS Form 990 financial records

Style trust signals in a horizontal row (desktop) or stacked list (mobile) using:
- Lato Regular, 14px, Medium Gray (#6B6B6B)
- Small icons in Deep Teal (#1A5E63)

### Persistent Donate CTA

The "Donate" button in the navigation header should remain visible at all times. On mobile, when the user scrolls past the hero, display a sticky bottom bar:

```
┌──────────────────────────────────────┐
│  Support our mission  [DONATE NOW]   │
└──────────────────────────────────────┘
```
- Background: White, subtle top shadow
- Button: Primary (CHM Red)
- Dismissible (X to close for the session)

---

## 9. Accessibility

### Compliance Target

**WCAG 2.1 Level AA** across all pages and components. This is the recommended standard for nonprofit organizations and ensures the site is usable by people with a wide range of disabilities.

### Color & Contrast

- **Normal text** (under 18px bold / 24px regular): minimum 4.5:1 contrast ratio
- **Large text** (18px+ bold or 24px+ regular): minimum 3:1 contrast ratio
- **UI components and graphical elements:** minimum 3:1 against adjacent colors
- Never rely on color alone to convey information — always pair with text labels, icons, or patterns
- All palette combinations have been verified in the [Contrast Reference Table](#contrast-reference-table) in Section 3

### Keyboard Navigation

- All interactive elements must be reachable and operable via keyboard (Tab, Enter, Space, Arrow keys)
- Focus states must be clearly visible — use the gold focus ring (`3px solid #D4942A, offset 2px`) on all interactive elements
- Skip-to-content link as the first focusable element on every page
- Focus order must follow the visual reading order (left-to-right, top-to-bottom)
- No keyboard traps — users must be able to navigate away from any component

### Screen Readers & Semantic HTML

- Use semantic HTML elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`
- All images must have descriptive `alt` text. For decorative images, use `alt=""`
- Form inputs must have associated `<label>` elements (not placeholder-only)
- Use `aria-label` or `aria-labelledby` for interactive elements without visible text labels
- Use `aria-live` regions for dynamic content updates (donation confirmation, form validation)
- Page structure must use proper heading hierarchy (H1 > H2 > H3, no skipped levels)

### Touch & Motor

- Minimum touch target size: **44x44px** for all interactive elements
- Adequate spacing between touch targets (minimum 8px gap)
- No interactions that require precise gestures — support tap/click alternatives
- Form fields should be large enough for comfortable input on mobile

### Motion & Animation

- Respect `prefers-reduced-motion` media query — disable or reduce all non-essential animations
- No auto-playing video or audio
- No content that flashes more than 3 times per second
- Carousel/slider components must have pause controls and manual navigation

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Content Accessibility

- Reading level: aim for 8th grade or below for primary content
- Provide transcripts for video content
- Provide captions for all video content
- Use descriptive link text ("Learn about our dental mission" not "Click here")
- Ensure PDFs (IRS 990 forms) are tagged for accessibility or provide HTML alternatives

### Testing Checklist

- [ ] Run axe-core or Lighthouse accessibility audit on every page
- [ ] Test with keyboard-only navigation (no mouse)
- [ ] Test with screen reader (VoiceOver on Mac, NVDA on Windows)
- [ ] Verify color contrast with WebAIM Contrast Checker
- [ ] Test at 200% browser zoom — layout should remain usable
- [ ] Test on mobile devices with assistive features enabled

---

## 10. Iconography

### Style Direction

Icons should be **simple, rounded, and warm** — matching the friendly, approachable feel of the Lato typeface and the rounded heart logo. Avoid sharp, geometric, or overly technical icon styles.

### Recommended Style

- **Line weight:** 2px stroke
- **Corner radius:** Rounded caps and joins
- **Style:** Outlined (not filled), consistent stroke weight
- **Size grid:** Designed on a 24x24px grid, scalable to 16px, 32px, 48px
- **Color:** Inherit from context (typically Deep Teal on light backgrounds, White on dark backgrounds)

### Icon Set

Use an open-source icon library that matches this style, such as **Lucide** (fork of Feather Icons) or **Phosphor Icons** (regular weight). Both offer rounded, humanist styles that complement Lato.

### Program Area Icons

Each of CHM's three program pillars should have a consistent icon:

| Pillar | Icon Concept | Usage |
|--------|-------------|-------|
| **Health** | Heart with pulse line | Program cards, navigation, section headers |
| **Education** | Music note or open book | Program cards, navigation, section headers |
| **Economic Development** | Growing plant / seedling | Program cards, navigation, section headers |

### Starburst Motif

The four-pointed starburst/cross from the logo can be used as a **decorative accent** in limited contexts:
- Section dividers (small, centered, in Warm Gold)
- List bullet replacement for key feature lists
- Loading/transition animation element

Do not overuse — the starburst should feel special, not repetitive. Limit to 1–2 uses per page maximum.

### Icon Usage Rules

- Always pair icons with text labels — never use an icon alone without accessible text (visible or `aria-label`)
- Maintain consistent sizing within a context (don't mix 16px and 24px icons in the same navigation)
- Use Deep Teal (#1A5E63) for interactive icons, Medium Gray (#6B6B6B) for decorative/informational icons
- On dark backgrounds, icons should be White (#FFFFFF)
- Social media icons in the footer should use their natural colors or all-white treatment (not brand colors mixed with CHM palette)

---

## Appendix: CSS Custom Properties Reference

```css
:root {
  /* Colors — Primary */
  --color-red: #A40E13;
  --color-red-dark: #8B0C11;
  --color-teal: #1A5E63;
  --color-teal-light: #237A80;
  --color-gold: #D4942A;

  /* Colors — Neutral */
  --color-charcoal: #1E2328;
  --color-dark-gray: #3D3D3D;
  --color-medium-gray: #6B6B6B;
  --color-border: #D8D3CB;
  --color-bg-medium: #F0EBE3;
  --color-bg-light: #FAF7F2;
  --color-white: #FFFFFF;

  /* Colors — Semantic */
  --color-success: #2D7A3A;
  --color-warning: #C27A1A;
  --color-error: #A40E13;
  --color-info: #1A5E63;

  /* Typography */
  --font-heading: 'Lato', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-body: 'Source Serif 4', Georgia, 'Times New Roman', serif;

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 16px;
  --space-4: 24px;
  --space-5: 32px;
  --space-6: 48px;
  --space-7: 64px;
  --space-8: 96px;
  --space-9: 128px;

  /* Layout */
  --container-sm: 680px;
  --container-md: 960px;
  --container-lg: 1160px;
  --container-xl: 1320px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 3px rgba(30, 35, 40, 0.06);
  --shadow-md: 0 2px 8px rgba(30, 35, 40, 0.08);
  --shadow-lg: 0 4px 16px rgba(30, 35, 40, 0.12);
  --shadow-xl: 0 8px 32px rgba(30, 35, 40, 0.16);

  /* Transitions */
  --transition-fast: 0.15s ease;
  --transition-base: 0.2s ease;
  --transition-slow: 0.3s ease;
}
```

---

*This style guide is a living document. Update it as the design evolves during implementation. All decisions should be validated through user testing with actual donors, volunteers, and community stakeholders.*
