---
description: Project rules, design system standards, and plan-first workflow for Sartaj Soleh's personal portfolio.
---

# Portfolio Project Rules

## 1. Tech Stack & Architecture
- Keep the portfolio **dependency-free**: pure HTML5, CSS3, and vanilla JavaScript only (no heavy frontend frameworks unless explicitly requested).
- Keep all styling in `style.css`, structure in `index.html`, and interactivity in `script.js`.
- Always use CSS custom properties defined in `:root` instead of hardcoding colors.

## 2. Dark-Orange Design System
- **Background**: `#121212` (`--bg-main`), elevated surfaces `#1b1b1b` (`--bg-surface`) and `#222222` (`--bg-surface-elevated`).
- **Primary Accent**: Burnt orange `#fd6f00` (`--accent`) and gradient `--accent-gradient`.
- **Typography**: `Poppins` for headings/buttons/brand, `Lato` for body copy.
- **Portraits & Logos**: Blend images cleanly with the dark theme (circular frame + subtle vignette for portraits; inverted/screen blend for dark-on-light logos).

## 3. Quality & Accessibility
- Use semantic HTML (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- Include descriptive `alt` text on all images and `aria-label` on icon-only buttons.
- Ensure every new section or card is responsive across desktop (`>992px`), tablet (`<=992px`), and mobile (`<=768px`).

## 4. Plan-First Protocol
- For any new section, redesign, or multi-file change, **read first and propose a short plan** before editing files.
- Only make edits after the user confirms the plan (unless the user explicitly asks to apply changes immediately).
