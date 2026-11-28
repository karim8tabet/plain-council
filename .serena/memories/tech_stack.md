# Tech stack

- Windows development environment.
- Pipeline: Python 3.12+ (README notes project built with 3.14); pipeline/requirements.txt installs httpx, BeautifulSoup, pdfplumber, RapidFuzz, textstat, Groq, Supabase, openpyxl, Shapely, pytest, pyshp 3.1.8, pyproj 3.8.0.
- Web: Next.js 16.4.6, React 19.3.0, TypeScript 5, Tailwind 4.3.3; npm with committed web/package-lock.json; Supabase SSR/client.
- DB: hosted Supabase/Postgres; ordered SQL migrations under supabase/migrations/.
- LLM: Groq API, model configured through GROQ_MODEL; secrets belong in ignored .env for pipeline, public Supabase values in web/.env.local.
- No root monorepo package scripts or Python project manifest observed. Entry points: `mem:suggested_commands`; checks: `mem:task_completion`.