# Contributing to ARA 2871 — Archaeologist · Ancient Festivals

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` works offline; no accounts, trackers, or network calls for core features.
- **Context first:** archaeological claims name feature, layer/context, dating, and confidence; never help launder unprovenanced objects.
- **i18n parity:** EN, PT-BR, and ES strings and the three READMEs change together with identical meaning.

## Before you commit
1. Open `index.html` locally; check language switching, keyboard access, and small screens.
2. Run:

   ```bash
   node tests/run.mjs
   ```

3. Keep commits small, descriptive, and single-concern.

## Content guidelines
- Prefer excavation reports and museum records; distinguish excavated fact from reconstruction.
- Consistent festival/site names across languages (Olympia/Olímpia, Eleusis/Elêusis).
- Accessibility: semantic headings, alt text, sufficient contrast.
