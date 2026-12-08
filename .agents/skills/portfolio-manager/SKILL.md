---
name: portfolio-manager
description: >-
  Use this skill when the user asks to add a new project, update skills or stats,
  add a CV download button, or update social links in Sartaj Soleh's portfolio.
---

# Portfolio Manager Skill

Follow these exact procedures when updating `index.html`, `style.css`, and `script.js` in this repository.

## 1. Adding a New Project Card
1. Open `index.html` and locate `<div class="projects-grid">`.
2. Add a new `<article class="project-card" data-category="...">` matching one of the existing filter categories (`design`, `webapp`, `interface`) — or add a matching `<button class="filter-btn" data-filter="...">` in `.filter-bar`.
3. Include:
   - `.project-thumb` with either a styled `.mockup-window` or a real project screenshot (`object-fit: cover`).
   - `.project-meta` with `.project-cat` and `.project-tech`.
   - `<h3>`, concise `<p>` description, and `.project-link`.

## 2. Updating Skills & Proficiency Rings
1. In `index.html`, locate `.skills-meters`.
2. Add or edit a `.meter-item` with `<div class="meter-ring" style="--percent: XX;"><span>XX%</span></div>` and a `<p>` label.
3. Keep the grid balanced (4 columns on desktop, 2 on tablet/mobile).

## 3. Adding a Downloadable CV
1. Place the PDF file (e.g., `Sartaj-Soleh-CV.pdf`) in the root of `My portfolio/`.
2. Update the secondary button in `.hero-cta` to:
   ```html
   <a href="Sartaj-Soleh-CV.pdf" class="btn btn-outline" download>Download CV</a>
   ```

## 4. Verification Checklist
- Check that no broken image paths or unused CSS classes were introduced.
- Confirm `.filter-btn` values match every `data-category` on `.project-card`.
- Verify responsive behavior at `1280px`, `992px`, and `768px`.
