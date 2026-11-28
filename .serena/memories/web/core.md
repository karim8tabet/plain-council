# Next.js website

- web/app/ route tree, web/components/ UI, web/lib/ shared data/staff/labels/reading/redline logic, web/tests/ Node tests.
- Resident-facing pages and staff review screen share Supabase-backed records; public queries must expose approved content only and respect source-stale state.
- web/lib/redline.ts compares official step wording deterministically; tests are in web/tests/.
- web/package.json scripts: dev/build/start, ESLint lint, Node test runner. TypeScript is strict with @/* alias.
- web/AGENTS.md requires reading the installed local Next.js guide in node_modules/next/dist/docs/ before code edits because this Next version has breaking changes.
- Rules: `mem:conventions`; verification: `mem:task_completion`.