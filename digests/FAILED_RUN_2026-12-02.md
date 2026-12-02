# Failed run 2026-12-02

Nothing from the run was committed. 4 of 6 steps failed, so the sanity check stopped it.

- Failed: News/RSS sourcing, YouTube sourcing, Gemini writeups, Word report.
- Cause: `ModuleNotFoundError: No module named 'requests'` (and `docx`). `pip install --upgrade pip setuptools` errored (Debian-managed pip, "Cannot uninstall pip 24.0"). `_distutils_hack` is also missing. `pip install -r requirements.txt` then installed only feedparser and youtube-transcript-api, so `requests` and `python-docx` were not available.
- OK: schema migration, digest generation. The digest used stale data with no new news or video items, so it was discarded.
- Also: `git pull` reported no upstream for the branch.
- Next step: fix the routine environment (use a venv or skip the pip/setuptools upgrade) and re-run.
