# Contributing to ARA 2950 — Host · Houseplants

Thank you for helping ARA 2950 welcome people and plants better. This project is a local-first, trilingual (EN/PT/ES) home agent: a single `index.html`, documentation in `docs/`, examples in `examples/`, and tests in `tests/`.

## Local-first principles
- No accounts, analytics, trackers, or network calls. The page must work offline from a plain file.
- User data stays in the browser (local storage). Never add a backend or third-party script.
- Keep dependencies at zero: vanilla HTML, CSS, and JavaScript only.
- Respect privacy in examples: use fictional names, guests, and homes.

## Running the tests
With Node.js 20 or newer:

```bash
node tests/run.mjs
```

The suite checks the page structure, the three READMEs, the banner, and i18n parity. Run it before every commit and make sure CI (`.github/workflows/ci.yml`) is green.

## i18n parity (EN / PT / ES)
- Every user-facing string must exist in English, Portuguese (pt-BR), and Spanish.
- Keep the same number of facts, steps, and sections in each language; the tests count them.
- Update `README.md`, `README.pt-BR.md`, and `README.es.md` together, and mirror guide changes in all three sections of `docs/guide.md`.
- Use natural, warm language for hosts and guests; avoid machine-literal phrasing.

## Content guidelines for the Host role
- Advice must be safe for guests, children, and pets: flag toxic plants and allergy risks explicitly.
- Prefer specific, practical hosting steps (prepare, welcome, tour, gift cuttings, follow up) over generic plant care.
- Seasonal notes should cover spring propagation, summer shade, autumn move-ins, and winter drafts.

## Making changes
1. Open an issue describing the improvement, or pick an existing one.
2. Make small, focused commits with clear messages (for example, `Add guest allergy checklist`).
3. Run `node tests/run.mjs` and open `index.html` locally to check all three languages.
4. Update `CHANGELOG.md` under "Unreleased".
5. Open a pull request explaining what changed and how you tested it.

## Code style
- Two-space indentation, semantic HTML, accessible labels, and keyboard-friendly controls.
- No inline event handlers; keep scripts readable and commented where intent is not obvious.

By contributing, you agree your work is licensed under the MIT License in `LICENSE`.
