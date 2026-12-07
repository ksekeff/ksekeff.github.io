---
name: frontend-design
description: Use when changing the visual design or responsive behavior of ksekeff.github.io.
---

# Frontend design for this site

Use the existing page content and the user's stated visual preferences as the design brief. Keep dark mode as the default; the light theme should remain low-glare, not pure white.

## Design and accessibility

- Keep theme colors in CSS variables and verify text against the final composited background, including translucent badges.
- Maintain at least 4.5:1 contrast for normal text and 3:1 for large text and meaningful interface graphics.
- Use distinct, readable colors for skill categories and links in both themes. Do not rely on hue alone to communicate meaning.
- Preserve visible keyboard focus, descriptive control labels, and the existing Portuguese content.
- Avoid unrelated redesigns or unnecessary dependencies.

## Validation

- Test both themes and verify that the selected theme persists after reload.
- Inspect the rendered page at desktop and mobile widths, including narrow screens; check that controls remain reachable and there is no horizontal overflow.
- Review screenshots when browser tools are available and correct visual regressions before finishing.
- Report the actual viewport sizes and contrast measurements used; do not claim a check that was not run.

For broader design guidance, see the [upstream Frontend Design skill](https://skillsmp.com/pt/creators/anthropics/skills/skills-frontend-design).
