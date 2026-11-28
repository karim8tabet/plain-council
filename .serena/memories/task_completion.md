# Task completion checks

- Pipeline changes: from pipeline/, run ..\.venv\Scripts\python -m pytest -q.
- Web changes: from web/, run npm test, npm run lint, and npx tsc --noEmit; run npm run build for production-build-affecting changes.
- No formatter script/config was identified in the inspected project manifests.
- README documents 56 pipeline tests; treat the current test run as authoritative.
- Manual/automated UI acceptance checks are catalogued in TESTS.md; checks marked Manual need a running site or deployment.
- See `mem:suggested_commands` for exact Windows invocations.