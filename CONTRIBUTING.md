# Contributing to ARA 3032 — Imaginary Cartographer · Tales

Thank you for helping the Cartographer draw new lands. This is a local-first, trilingual (EN/PT/ES) agent: a single `index.html` page, documentation in `docs/`, examples in `examples/`, and tests in `tests/run.mjs`.

## Ground rules
- **Local-first always.** No accounts, no analytics, no network calls that carry user text.
- **i18n parity.** Every user-facing string exists in English, Portuguese and Spanish, in `index.html`, the READMEs and `docs/guide.md`.
- **Keep the role.** ARA 3032 is the Imaginary Cartographer: maps of invented places that generate tales. Changes should deepen mapcraft, not turn it into a generic chatbot.
- **Small, focused commits.** One concern per commit.

## Running the tests
```sh
node tests/run.mjs
```
Run it before every pull request; CI runs the same command on push and pull requests.

## Making a change
1. Fork and branch from `main`.
2. Edit `index.html` for behaviour, `docs/guide.md` for guidance, `examples/scenarios.md` for scenarios.
3. Update `CHANGELOG.md` under *Unreleased*.
4. Run `node tests/run.mjs` and open `index.html` in all three languages.
5. Open a pull request describing what changed and how you verified it in EN, PT and ES.

## Style
Plain HTML/CSS/JS, no build step, no dependencies. Accessible labels and keyboard-friendly controls. Maps and examples should be kind, specific and clearly imaginary.

## Português (resumo)
Mantenha o princípio local-first, a paridade trilíngue e o papel do Cartógrafo Imaginário. Rode `node tests/run.mjs` antes do pull request.

## Español (resumen)
Mantén el principio local-first, la paridad trilingüe y el papel del Cartógrafo Imaginario. Ejecuta `node tests/run.mjs` antes del pull request.
