# Contributing to ARA 3093 — Myth Chronicler · Magic Mirrors

Thank you for tending the archive. ARA 3093 is a single-file, local-first, trilingual (EN/PT/ES) agent page: no build step, no dependencies, no network calls. Contributions should keep it that way — a chronicle that phones home is no chronicle at all.

## Ground rules

- **Local-first, always.** `index.html` must never call `fetch`, `XMLHttpRequest`, or `WebSocket`, and must not load remote fonts, images, or scripts. User entries live in `localStorage` only.
- **One file, no build.** The whole agent ships as `index.html` with embedded data. Do not add bundlers, frameworks, or package manifests.
- **i18n parity.** Every user-facing string exists in English, Portuguese, and Spanish. Embedded content keeps its shape: 6 facts, 6 items, 4 glossary terms, 3 quiz questions — each fully trilingual. If you add a string in one language, add it in all three in the same commit.
- **Accessibility.** Keep the viewport meta, semantic landmarks, visible focus, and keyboard operability. The language switcher must remain reachable by keyboard.
- **Chronicler's voice.** New lore content follows the house style: lineage before legend, stable epithets, dated layers, variants preserved rather than resolved.

## Before you commit

Run the test suite — it is the same check CI runs:

```bash
node tests/run.mjs
```

It verifies the viewport, the tool hook, `localStorage` usage, EN/PT/ES presence, the absence of network APIs, required repository files, and the embedded content counts and trilingual parity. A green `OK ara3093` is required before opening a pull request.

## Workflow

1. Fork and create a branch named for the change (e.g. `feat/variant-table`, `fix/quiz-pt`).
2. Make focused commits with imperative summaries ("Add variant table to guide", not "updates").
3. Update `CHANGELOG.md` under an Unreleased heading for user-visible changes.
4. Run `node tests/run.mjs`, then open the pull request describing what changed and how you verified it in all three languages.

## Documentation changes

`docs/guide.md` and `examples/scenarios.md` are trilingual too: full sections in EN, PT, and ES for the guide; three scenarios in English with PT/ES summaries for the examples. Keep epithets and mirror names consistent across languages — a chronicler's names do not change at the border.

## License

By contributing, you agree that your contributions are licensed under the repository's `LICENSE`.
