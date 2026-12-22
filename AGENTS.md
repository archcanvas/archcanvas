# AGENTS.md

The public home of ArchCanvas: documentation, examples, roadmap and issues. The application source is
not here and is not public: never add it, link to it or describe private infrastructure.
CONTRIBUTING.md says what belongs here.

## Cloud sessions

- Attach this repository alone. Setup: none. Check claims against the live site, not memory.
- Recompile an example with `npx @chanmeng666/archlang compile examples/<slug>/plan.arch -o plan.svg`
  (examples/README.md). Screenshots in `assets/screenshots/` are re-shot from the live site with
  Chromium. `.github/readme/card.svg` is a byte-for-byte copy of `public/cards/archcanvas.svg` in
  ChanMeng666/ChanMeng666; rebuild it there and copy it here.
- The `scan` workflow fails on secret-shaped text, server addresses or credential variable names; keep
  them out of every file.
- Use pull requests; merge after the scan is green.
