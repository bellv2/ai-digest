# Failed run 2026-12-01

Nothing from this run was committed (DB changes and the generated digest were left uncommitted).

- `pip install --upgrade pip setuptools` failed: pip 24.0 is Debian-managed, so its RECORD file is missing and it can't be uninstalled.
- `pip install -r requirements.txt` reported success, but only feedparser, feedparser-sgmllib and youtube-transcript-api were installed.
- `python3 scripts/run_nightly.py` exited 1. Failed steps: News/RSS, YouTube, Narrative writeups, and Word report. All four failed with `ModuleNotFoundError` (`requests`, `docx`).
- Schema migration and Digest generation succeeded. The digest was generated from the existing 887 items in the trailing 7 days and has no fresh news or video data.
- Every stderr also shows a `_distutils_hack` .pth warning, which points to a broken Python environment.

Likely cause: the environment's Python packages are inconsistent. `requests` and `python-docx` were not installed, or were installed to a different interpreter. This is an environment problem, not a data problem. No fix was attempted.
