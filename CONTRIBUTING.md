# Contributing to ARA 2621 — Meteorologist · Deserts

Thanks for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** `index.html` must work offline from a single file. No accounts, no tracking, no external requests, no build step.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one language and you must update `README.md`, `README.pt-BR.md`, `README.es.md` and the matching `docs/guide.md` sections in the same change.
- **Role accuracy:** content is specific to a Meteorologist in Deserts (diurnal cycle, dust/haboobs, virga, flash floods, heat). Generic filler is not accepted, and nothing may contradict official warnings.
- **Accessibility:** semantic HTML, visible focus, sufficient contrast, text that survives 200% zoom.

## Development
1. Clone and open `index.html` in any modern browser — that is the whole setup.
2. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   CI (`.github/workflows/ci.yml`) uses Node 20; tests check file presence, trilingual parity markers and that the page stays self-contained.
3. Fix failing tests at the cause; only change an assertion if it is itself wrong, and explain why in the commit message.

## Commits and pull requests
- One logical change per commit, clear imperative message (e.g. `Add haboob visibility thresholds`).
- Describe what changed, why, and how you verified it (`node tests/run.mjs` output, browsers checked).
- Update `CHANGELOG.md` for user-visible changes. Never commit secrets, station credentials or files in `.gitignore`.

## Content guidelines
- Prefer specific, observed detail: units, thresholds, tendencies, visibility values, times in UTC and local.
- Never present this page as a substitute for official forecasts, warnings or emergency services.
- Keep translations natural; preserve numbers, units and warnings exactly across languages.

## Reporting issues
Include browser/version, language selected, steps to reproduce, and whether opened from disk or GitHub Pages. For translation issues, quote the exact string and suggest the correction.

## License
By contributing you agree your contribution is licensed under the repository `LICENSE`.
