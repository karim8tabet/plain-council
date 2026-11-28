# Project conventions and invariants

- Preserve source stage explicitly (staff recommendation, committee decision, Council decision); never present a recommendation as a final decision.
- Each public summary sentence must carry a source quote and stage; quote validation is code-based and a second model check supplements it. A person approves before publication.
- Participation status/method/deadline must come from an official source; never infer a deadline from a meeting date.
- Submission counts only; do not summarize public submissions or expose names. load_item.py must not overwrite an item after review.
- Votes must identify whether they are on an amendment or the whole item. Recorded-vote data may be incomplete; normalize item refs (City data has known punctuation quirks).
- Redline is deterministic code comparing official text, not AI interpretation; preserve exact source wording and label additions/removals in words.
- Python helpers live in pipeline/civic/; entry scripts live in pipeline/. Representative Python uses dataclasses, type annotations for structured results and focused docstrings.
- Web is strict TypeScript (web/tsconfig.json) with @/* rooted at web/; keep shared transformations/data helpers in web/lib/.
- Before changing Next.js code, follow web/AGENTS.md: read the installed local guide in web/node_modules/next/dist/docs/ first because this version has breaking changes.
- Cross-module map: `mem:core`, `mem:pipeline/core`, `mem:web/core`.