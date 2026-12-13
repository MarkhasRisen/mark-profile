# mark-profile Project Rules

## Always Read CLAUDE.md First

Before making any changes to this project, read `CLAUDE.md` in the repository root.
It contains authoritative conventions for architecture, theming, deployment, and asset paths.

## Critical Constraints (Quick Reference)

1. **Single-file site**: All code lives in `index.html` (inline `<style>` and `<script>`).
   - Exceptions: `agapay.html` (self-contained case-study page; its company name lives only in
     `window.AGAPAY_CONFIG.company`) and `creatives.html` (the creative-work gallery, with copies of
     the main style block and lightbox JS) and `recolor.html` (ReColor case-study page) and `velobuild.html` (VeloBuild org page with its own always-dark brand, not the portfolio theme; its
     design-canvas source in `assets/velobuild/_source/` is reference only). See `CLAUDE.md`.
   - Never create a separate stylesheet or script file.
   - There is no build system, no framework, no package.json.

2. **Asset path casing**: Developed on Windows (case-insensitive), served on Linux (case-sensitive).
   - Always match asset path casing to `git ls-files` output, not the local folder display.
   - After editing asset references, verify with the grep/sed pipeline documented in `CLAUDE.md`.

3. **JS pattern**: Add behavior by writing an `initX()` function and calling it from the single
   `DOMContentLoaded` handler at the top of the main `<script>` in `index.html`.

4. **Theme tokens**: Use CSS custom properties (`--bg`, `--ink`, `--accent`, `--on-accent`, `--lime`, `--sage`, `--white`). Fonts: Inter Tight / Inter / JetBrains Mono.
   - `--white` is theme-adaptive (dark in dark mode) — use it for cards, not literal `#fff`.

5. **Pushing to GitHub**: Only push when the user explicitly asks. A plain push works with the
   saved credentials; the PAT-in-URL sequence in `CLAUDE.md` is the fallback.

6. **Ghost portraits**: Only add `.ghost-portrait` images to **full-width sections** (Projects,
   Credentials, Awards). Do not add them to `max-width:1100px` sections.
