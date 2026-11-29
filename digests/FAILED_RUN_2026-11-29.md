# Failed nightly run 2026-11-29

No data or digest committed. Four of six steps failed, exceeding the allowed threshold.

- OK: schema migration, digest generation (digests/2026-11-29.md was written locally, not committed)
- FAILED: News/RSS sourcing, YouTube sourcing, Gemini writeups, Word report

Cause: ModuleNotFoundError for `requests` and `docx` (python-docx). Step 1 `pip install --upgrade pip setuptools` failed
("Cannot uninstall pip 24.0, RECORD file not found" - Debian-managed pip), and the following
`pip install -r requirements.txt` only installed feedparser, feedparser-sgmllib and youtube-transcript-api, so `requests`
and `python-docx` were not importable. Python also logs a `_distutils_hack` .pth error at startup.

No sqlite errors were observed. Suggested fix: make the environment setup install requirements reliably
(e.g. a venv or `--ignore-installed pip`), then rerun.
