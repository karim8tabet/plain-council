# Plain Council

- Product: Toronto council decision cards; pipeline reads public records, AI drafts/source-checks sentences, a human approves them; public site shows only approved claims.
- Source traceability is a product invariant: keep staff recommendations, committee outcomes and Council decisions distinct; every displayed claim has a source passage and stage. Never infer participation deadlines.
- Public submissions are counted only; never summarize or expose submitter names. Reviewer approval and source freshness govern public visibility.
- Source map: pipeline/ ingests and checks City records; web/ contains resident/staff Next.js app; supabase/migrations/ defines schema and review security; docs/ holds requirements/architecture/verification.
- Pipeline details: `mem:pipeline/core`. Resident and staff site details: `mem:web/core`.
- Shared stack, Windows commands, conventions and completion commands: `mem:tech_stack`, `mem:suggested_commands`, `mem:conventions`, `mem:task_completion`.