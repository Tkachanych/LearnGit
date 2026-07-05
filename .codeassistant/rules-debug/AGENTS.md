# Debug Mode — AGENTS.md

## Non-Obvious Debugging Notes

- **No runtime environment**: This is a static documentation project. There is no server, no build step, no test runner to debug.
- **Presentation debugging**: Open `presentation/index.html` directly in a browser. Use browser DevTools (F12) to debug JS, inspect CSS, and view console logs.
- **CSV issues**: If the CSV doesn't load correctly in a spreadsheet app, check for:
  - Missing or extra commas (11 columns expected)
  - Cyrillic characters causing encoding issues (file is UTF-8 without BOM)
  - Dot vs comma as decimal separator (dot is correct)
- **`.gitattributes`** enforces LF normalization — if files show CRLF in the working tree, run `git add --renormalize .` to fix.
- **No `.gitignore`** — if files like `*.tmp` or `Thumbs.db` appear in `git status`, they are not being ignored.