# Failed nightly run 2026-12-06

- Dependencies installed (pip self-upgrade failed on Debian-managed pip; requirements installed OK).
- `git pull` failed (no upstream on branch); HEAD equals origin/main (249a2d9), so data was current.
- `scripts/run_nightly.py` exit 1: Digest generation FAILED, others OK.
- Error: `TypeError: '<' not supported between instances of 'str' and 'int'` in the sort by
  `(substance_score, trend_score)` in the digest script (a score field holds a string value in some rows).
- No digest generated for 2026-12-06 (1082 items pulled from trailing 7 days). Nothing else committed.
- Needs human fix of the digest script/data; no fix attempted.
