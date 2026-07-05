# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Project Overview

- **Purpose**: Git training project for Russian-speaking bank analysts. All content is in Russian.
- **Stack**: No build system, no package manager, no tests. Pure documentation + static HTML.
- **License**: MIT (Vladimir Tkachenko, 2026)

## Non-Obvious Discoveries

- **Presentation** (`presentation/index.html`) is a single self-contained HTML file — all CSS and JS are inline. No external dependencies, no build step. Open directly in a browser.
- **Dataset** (`dataset/bank_transactions.csv`) is **synthetic** (not real bank data). Contains 100 records with 11 columns: `transaction_id`, `date`, `time`, `client_id`, `client_name`, `account_number`, `transaction_type`, `amount`, `currency`, `description`, `status`.
- **Branching convention** used in training: `feature/amount-analysis` (feature/ prefix with kebab-case).
- **`.gitattributes`** enforces `* text=auto` (LF normalization) — all text files get CRLF→LF conversion on commit.
- **No `.gitignore`** exists — if adding one, consider entries for `*.tmp`, `*.log`, `.DS_Store`, `Thumbs.db` (as documented in the presentation).
- **`git.txt`** is a standalone Git command reference sheet, not part of any automated workflow.

## Commands

No build, test, lint, or run commands exist. The presentation is opened by double-clicking `presentation/index.html` in a browser.

## Code Style

- HTML: lowercase tags, double quotes for attributes, 2-space indentation (inferred from existing file).
- CSS: organized by sections with `/* ===== SECTION NAME ===== */` headers.
- JS: vanilla JavaScript (no frameworks), `camelCase` naming, event listeners via `onclick` attributes and `addEventListener`.
- CSV: comma-separated, no quoting around values, dot as decimal separator.
- Git commit messages: English, present tense imperative style (e.g., "Initial commit: add bank transactions dataset").