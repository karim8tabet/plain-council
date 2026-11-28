# Suggested commands (PowerShell / Windows)

- Create Python environment from repo root: python -m venv .venv; install: .venv/Scripts/pip install -r pipeline/requirements.txt.
- Pipeline commands run from pipeline/:
  - all Python tests: ..\.venv\Scripts\python -m pytest -q
  - draft/check item: ..\.venv\Scripts\python draft_item.py 2026.EX31.2
  - load item: ..\.venv\Scripts\python load_item.py 2026.EX31.2
  - source recheck: ..\.venv\Scripts\python recheck.py --dry-run
  - staff role: ..\.venv\Scripts\python set_staff.py person@example.org clerk (or demo)
- Website commands run from web/: npm install, npm run dev, npm run build, npm start, npm run lint, npm test.
- Postal-area/ward table rebuild (only after source boundaries change): from pipeline/, ..\.venv\Scripts\python build_fsa_wards.py; output goes to web/lib/fsa-wards.json.
- Web environment: web/.env.local needs NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY. Pipeline .env needs Supabase URL/secret and Groq key; never expose these in the website.