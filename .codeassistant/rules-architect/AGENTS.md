# Architect Mode — AGENTS.md

## Non-Obvious Architectural Constraints

- **No build system, no dependencies** — the entire project is static files. Any architectural change must preserve zero-dependency nature.
- **Presentation is a single HTML file** — all CSS and JS are inline. Adding external files (separate .css or .js) would break the "open in browser" simplicity.
- **Dataset is synthetic** — the CSV is a training artifact, not a real data source. It should never be treated as production data.
- **Content is Russian-only** — the target audience is Russian-speaking bank analysts. Any new content must be in Russian.
- **Training scope is fixed** — the project covers 10 specific Git topics (slides 1-10). Adding new topics should follow the same slide structure and navigation pattern.
- **No testing infrastructure** — the project has no tests. If adding automated checks, they must not introduce dependencies (e.g., use shell scripts, not Jest/Mocha).
- **Branching convention** used in training materials: `feature/amount-analysis` (feature/ prefix with kebab-case). Training examples should follow this pattern.