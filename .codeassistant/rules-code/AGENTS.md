# Code Mode — AGENTS.md

## Non-Obvious Coding Rules

- **Presentation is self-contained**: All edits to `presentation/index.html` must keep CSS and JS inline. No external files, no build step.
- **CSV format**: comma-separated, no quoting around values, dot as decimal separator. 11 columns, header row required.
- **Git commit messages**: English, present tense imperative (e.g., "Add amount_category column for transaction analysis").
- **No `.gitignore` exists** — if creating one, include `*.tmp`, `*.log`, `.DS_Store`, `Thumbs.db`.
- **HTML style**: lowercase tags, double quotes for attributes, 2-space indentation.
- **CSS style**: section headers with `/* ===== SECTION NAME ===== */` pattern.
- **JS style**: vanilla JS only, `camelCase` naming, `onclick` attributes for nav buttons, `addEventListener` for keyboard/touch events.