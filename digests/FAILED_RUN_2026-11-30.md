# Failed nightly run 2026-11-30

Nothing from this run was committed (data/ and the generated digest were left out).

- Step 1: `pip install --upgrade pip` failed (Debian-managed pip, no RECORD file). `pip install -r requirements.txt` reported success, but `pip` (/usr/lib/python3/dist-packages, py3.13) is not the interpreter behind `python3` (/usr/local/bin/python3). `requests` and `docx` are not importable there.
- Step 2: `git pull` failed because the branch has no upstream tracking.
- Step 3: `scripts/run_nightly.py` exited 1.
  - OK: schema migration, digest generation (digests/2026-11-30.md, 905 items, 3 tables).
  - FAILED: news/RSS sourcing, YouTube sourcing (`ModuleNotFoundError: requests`), Gemini writeups (`requests`), Word report (`docx`).
- Because 4 of 5 steps failed, the sanity check says do not commit. No sqlite errors were seen.
- Likely fix: make dependencies install into the interpreter that runs the script (for example `python3 -m pip install -r requirements.txt --break-system-packages`).
