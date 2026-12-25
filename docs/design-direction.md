# Milestone 1 design direction

December 24, 2026. First local implementation; not deployed.

A restrained engineering notebook: a single centered content column, large introduction, two selected project previews, notebook entries, and compact navigation. Project diagrams emphasize the flow of information rather than decorative stock images. Catppuccin Latte and Mocha provide the light and dark palettes, with purple accents and browser-local System/Light/Dark settings.

Routes: `/`, `/projects/`, `/projects/guardian-agent/`, `/projects/bryan-dev/`, `/notes/`, `/notes/starting-small/`, `/resume/`.

The initial copy is a design draft. Guardian Agent is represented without private evaluation figures or unverified individual contribution claims. The website project distinguishes current frontend work from planned automation. Résumé dates, employers, education, outcomes, PDF generation, and deployment await later work. This preview does not complete Milestone 1.

Review the hierarchy, palette, project diagrams, mobile layout, and navigation before expanding content. Keep the shared project data structure as the handoff point for future reviewed career exports.

## Validation

- Astro production build passed: eight static pages.
- Browser checks passed for internal routes, a single main heading on each page, theme persistence after reload, System following OS appearance, and unavailable local storage.
- No horizontal page overflow at 1440, 768, 390, or 320 pixels. Desktop and mobile screenshots inspected.
- npm audit reports five dependency advisories (three moderate, two high), traced to Astro's SVG processing dependency chain. No compatible upstream fix was reported by npm; do not force a framework downgrade as part of design work. Review these before deployment.

Remaining Milestone 1 work: approved introduction and substantive case-study content, verified résumé and PDF, deployment configuration, and a full keyboard/contrast review.
