# CIVIC Hack 2026 — Project Context

> Paste this into the project root as `CLAUDE.md` so Claude Code reads it automatically.
> The product concept is NOT decided yet. Start by helping me plan; ask me questions before writing code.

## 1. The event
- **Hackathon:** CIVIC Hack 2026, run by the Future Cities Institute (FCI), University of Waterloo. 36 hours, online.
- **Deadline:** submit on Devpost (https://civic-hack-2026.devpost.com/) by **Sat Nov 14, 2026, 10:00 AM ET**. Code freeze at that time; no further commits, generation or edits. Late = not considered.
- **Team:** 1–4 people, at least one UW student.
- **Friday Nov 13:** checkpoints at 8 AM, 3 PM, 6 PM. Mentors 10 AM–4 PM.
- **Judging:** async review of video + report from 10:30 AM Sat. Top 5 announced at 12 PM. Finalists give a live 5-min pitch/demo + 3 min Q&A at 12:30 PM.
- Municipal leaders chose this challenge. Judges want something **a city could realistically pilot**, usable by a municipal leader **without our team in the room**.

## 2. The challenge
**"Making municipal decisions easier to understand"**
> How might we help residents understand a proposed municipal decision, how it could affect them, and when they can have a say?

Three parts, all required:
1. **Understand:** what is proposed and why, in plain language
2. **Relevance:** who and where it affects ("is this near me?")
3. **Timing/action:** what stage it's at, whether input is still possible, and how and when to give it

### The problem
- Council decisions (zoning, budgets, bylaws, bike lanes, development applications, fees) are scattered across agendas, minutes and staff reports. A single item can be hundreds of pages of planning or legal language.
- One issue passes through stages: **staff recommendation → committee decision (may amend) → City Council final decision**. Understanding it means connecting several records across meetings. Agendas change; proposals get amended.
- Residents can give input only at set points (written comments, speaking at committee, notice and comment periods). Windows are short and easy to miss, so most people learn of decisions after they're made.
- Stats: only 20% of Canadians have ever joined a municipal consultation (9% very likely to). Ontario municipal turnout was about 36% in 2022. Toronto residents' top problems are that info is hard to find and they don't know how to give input.
- Least likely to take part: renters, newcomers, students, shift workers.

### Users
- **Primary: residents**, especially people unfamiliar with council: renters, newcomers, youth, seniors, lower literacy, limited English, people offline.
- **Municipal:** clerks, communications and engagement staff, councillors and their staff (need accurate summaries to share).
- **Others:** community associations, local businesses, journalists, civic advocates.

### What success looks like (from the brief; treat as acceptance criteria)
Take a real municipal decision or staff report and show, in plain language:
- [ ] What is being proposed, and why
- [ ] Who and where it affects
- [ ] Key dates, and how and when to have a say
- [ ] A link back to the **exact source passage** for every claim, including important amendments and conditions
- [ ] Evidence of thinking about who the tool might leave out
- [ ] Tested on **2–3 real agenda items**: accurate and neutral in tone
- [ ] A municipal leader can use it independently

### Hard constraints
- **Distinguish staff recommendations, committee decisions and final council decisions.**
- **Show the source and date** for each explanation.
- Summaries must **preserve important conditions and uncertainty**. AI output must be checked against the records. "A summary that mis-states a decision is worse than no summary."
- **Verify participation info on the official item page. Never infer a submission deadline from a meeting date.**
- Clear, accessible, plain language. No unnecessary personal info from public correspondence. Non-partisan and neutral.

### Technical considerations the brief names
- Document parsing: PDFs with inconsistent structure; extracting decision, location, timeline and recommendation is hard.
- Summarization: LLMs can omit, distort or invent. Link to source and flag uncertainty.
- Geolocation: linking a decision to an address, ward or neighbourhood (addresses, legal descriptions, maps).
- Personalization vs. data minimization (location, tenure, travel patterns).
- Timeline modelling: consistent process stages (notice, meeting, decision, appeal) across decision types.
- Accessibility: WCAG, plain language, translation, mobile-first.

## 3. Data
Starter datasets (City of Toronto Open Data):
- **Report Request Log:** https://open.toronto.ca/dataset/report-request-log/
  Adopted requests for staff reports, item references, report-back timing, status. Covers report requests only, not every decision. A closed request doesn't prove a wider commitment was delivered.
- **Council Voting Record:** https://open.toronto.ca/dataset/members-of-toronto-city-council-voting-record/
  Recorded votes, agenda item references, motion descriptions, results. A vote may be on an **amendment**, not the main item. Not every decision has a recorded vote.
- Both use **agenda item references** (format like `2026.PH12.3` = year.committee+meeting.item) to link to official agenda items, reports and decisions.

Other allowed public data (cite sources and dates; make limitations visible):
- Toronto council and committee agendas, minutes, staff reports, decisions (City of Toronto council meeting site)
- Ward boundaries, zoning, development applications (Toronto Open Data)
- Public notice and engagement pages
- Background: City of Toronto "Be Informed", "Participate in Council and Committee Meetings", "Council agendas, reports and decisions"

## 4. Deliverables (all on Devpost)
1. **Code repo** (required). Commits are checked, so commit often. A live prototype link is optional but encouraged.
2. **Demo video, 2–3 min** (required). Over 3 min = not considered. Suggested shape: 0:00–0:30 problem and who it's for, 0:30–2:00 tool working on real items, 2:00–2:30 how it's built and the hard part (name the AI model and how outputs were checked), 2:30–3:00 next steps and how a city would pilot it.
3. **Municipal Readiness Report, 1 page** (required; can be a PDF in the repo). Covers: who would use it, data and resources needed, rough cost, privacy considerations, what residents should know, how other municipalities could adapt it. Template in Discord #resources.
4. **Short description** (required): problem, users, solution, next steps.

## 5. Scoring (100 pts)
- **Project: 40.** Problem understanding and stakeholders 10, quality and functionality 15, design, clarity and feasibility 10, impact 5.
- **Software design: 20.** Requirements and **UML** 5, architecture rationale and scalability 5, **understanding the code, including AI-generated code** 5, **credits for open-source libraries and AI assistance** 5.
- **Presentation: 40.** Readiness Report 20, demo video 20.
- Extra recognition: Most community-centred project; Best storytelling and visualizations.

Implications for the repo:
- `README.md` with setup instructions, data sources (with dates), assumptions, limitations, and a **Credits** section (libraries, datasets, AI tools and models used).
- `docs/` with requirements, a UML or architecture diagram, and architecture rationale.
- Explain AI's role and limits, and how outputs were verified.
- Every team member should be able to explain the main code paths (finalist Q&A).

## 6. Tech options discussed (working assumptions, not final)
- **Backend/DB:** Supabase (hosted Postgres + pgvector for embeddings + auth + storage + edge functions + cron). Lets one database do both relational data and vector search, so ward/stage/date filters and semantic search can run in one query. Simpler fallback for 2–3 items: JSON or SQLite in the repo.
- **LLM:** Groq free tier (OpenAI-compatible API, open models like Llama/Qwen/GPT-OSS). Free-tier limits are roughly 30 req/min and ~8K tokens/min per org, shared by the team, so chunk documents and pre-process once. Groq likely has no embedding models; use a separate embedding source (e.g. local sentence-transformers).
- **API keys:** never in frontend code or git. Use `.env` + `.gitignore`; call the LLM from a backend or edge function.
- **Preferred AI pattern:** pre-process (offline) — run the LLM once over the chosen items, extract claims along with their quoted source passages, have a human verify them, store the verified results. Any live Q&A should be clearly labelled, answer only from stored source passages, and cite them.
- **Ingestion:** a manual script (`ingest.py`): fetch → parse PDF → chunk → embed → upsert keyed by item ID + content hash, so changed items get updated. Optional: a nightly schedule (GitHub Actions cron or Supabase pg_cron). Auto-ingested content must be marked "not yet reviewed" until verified.
- **Coding tool:** Claude Code (credit it in the README).

## 7. Open decisions (decide these first)
1. Product concept and the resident's entry point (address? topic? specific item? alerts? staff tool?)
2. Which 2–3 real Toronto agenda items to use. Ideally at least one still open for input and at least one already decided.
3. Frontend stack and hosting
4. Supabase vs. JSON/SQLite
5. LLM and embedding choice
6. How "who it leaves out" is addressed (offline/printable, translation, plain language, accessibility)
7. Team roles: builder(s), data/parsing, report + video owner, presenter

## 8. Suggested timeline
- **Thu night:** decide concept, pick agenda items, download datasets, repo + README skeleton, credits list started.
- **Fri morning:** core data pipeline on real items; bring scope to a mentor (10 AM–4 PM).
- **Fri afternoon:** working end-to-end flow; start the Readiness Report; UML/architecture doc.
- **Fri evening:** polish, accessibility pass, verify every claim against sources; record the demo video.
- **Sat before 10 AM:** final video, report PDF, Devpost description, final commit. Don't build new features Saturday morning.

## 9. How I want you (Claude Code) to work
- Plan before coding. Propose options and trade-offs; ask me before big decisions.
- Keep scope small enough to finish and demo by Friday night.
- After each major step, explain what you changed and why, so I can explain it to judges.
- Keep README credits and `docs/` up to date as we go.

## 10. Testing
- Run Python tests from pipeline/: cd pipeline; ..\.venv\Scripts\python -m pytest