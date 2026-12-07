# Failed nightly run — 2026-12-07

- Schema migration, news sourcing, YouTube sourcing: OK
- **Digest generation: FAILED** (exit 1) — `scripts/generate_digest.py` line 76, `build_digest`:
  `TypeError: '<' not supported between instances of 'str' and 'int'` while sorting by `substance_score`
  (a string value, likely a non-numeric/"pending" score, is mixed with ints).
- No digest file was generated for 2026-12-07; writeups and docx were skipped (0 items).
- Per routine rules, nothing else was committed. `data/ai_digest.db` changes from this run were left uncommitted.
- Note: `git pull` had no upstream configured; HEAD was already level with origin/main.
