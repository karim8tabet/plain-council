# Python pipeline

- Entry scripts: draft_item.py (read sources, draft and check), load_item.py (persist as unreviewed), recheck.py (detect changed source), set_staff.py, build_fsa_wards.py.
- civic/ source adapters and logic: tmmis.py, pdf.py, votes.py, report_log.py; drafting/checking: draft.py, checks.py; normalization/fingerprints: text.py, fingerprint.py.
- Tests and fixtures: pipeline/tests/; pytest.ini sets pythonpath = . and testpaths = tests. Use the repo .venv interpreter.
- Critical data boundary: public source documents may be sent to configured Groq model; resident data is not. Preserve citations/source passages, stage, and review status. Recheck fingerprints before treating a published card as current.
- Rules: `mem:conventions`; commands: `mem:suggested_commands`.