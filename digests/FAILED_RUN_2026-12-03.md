# Failed nightly run, 2026-12-03

Nothing from this run was committed except this note.

## What happened
- Step 1: `pip install --upgrade pip setuptools` failed. pip 24.0 is a Debian package and has no RECORD file, so it can't be uninstalled. `pip install -r requirements.txt` then reported success for feedparser and youtube-transcript-api.
- Every Python process then printed `ModuleNotFoundError: No module named '_distutils_hack'`.
- `requests` and `python-docx` are not importable, even though they are in requirements.txt.
- `git pull` printed a "no tracking information" message: the working branch has no upstream.

## run_nightly.py results (exit 1)
- OK: schema migration
- FAILED: news/RSS sourcing
- FAILED: YouTube sourcing (`No module named 'requests'`)
- OK: digest generation (`digests/2026-12-03.md`, 915 items from the trailing 7 days, no new sourcing)
- FAILED: Gemini writeups (`requests` missing)
- FAILED: Word report (`docx` missing)

## Why nothing was committed
More than one sourcing step failed. The digest was built only from existing data. No sqlite errors appeared. The cause looks like the environment's Python packaging, not the code or the data. I did not try to fix it.
