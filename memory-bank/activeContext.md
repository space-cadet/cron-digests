# activeContext.md

## Current Status

T22 (Moltbook pipeline repair), T24 (primary deployment automation), and the T21 source-filter repair are **complete**. T23 (Backfill Missing Digests) remains complete. The scheduled pipelines were live at the last full audit on 2026-08-26; newest run status is recorded below:
- arXiv: 5 backfilled (2026-05-16, 05-23, 06-02, 07-04, 07-16) via API `submittedDate` queries
- Web Science: 2 backfilled (2026-07-03, 07-16) via Phys.org daily top pages
- Moltbook: the 2026-11-28 run has 12 validated posts; 13 contaminated historical files remain explicitly invalidated

The personal and research Moltbook jobs share `scripts/moltbook-client.mjs`. Research uses `/submolts/{name}/feed`, structured records, exact submolt and URL validation, deduplication, and explicit zero-item output. All three feed jobs invoke `scripts/deploy-live.sh`.

**Live at:** https://quantumofgravity.com/cron-digests/

**Primary:** self-hosted Apache deployment. **Backup:** GitHub Pages.

**Last full live verification (2026-08-26):** 241 digests; source filters showed arXiv 81, Web Science 78, Moltbook 82 in both calendar and list views.

## Recent Digest Runs — 2026-11-27–28

- Web Science 2026-11-27 contains 8 fallback items after CloakBrowser exited with code 137; deployment was reported verified and the commit pushed.
- arXiv 2026-11-28 contains 11 papers and was announced with the public viewer link; commit `ce40275` is present in the shared local/remote history.
- Moltbook 2026-11-28 contains 12 validated items. Local commit `e6425ec` and remote index rebuild `4179b23` were preserved together in merge commit `4a4a349`, pushed to `origin/main`.
- The merged JSON/SQLite indexes include the Nov 28 arXiv digest (11 items) and Moltbook digest (12 items); `node --check scripts/generate-web-science-cloak.mjs` passed. No browser integration test or primary-site deployment/live verification was performed.
- `scripts/generate-web-science-cloak.mjs` skips extraction after navigation failure and skips individual ScienceDaily articles whose navigation fails.

## Completed (2026-07-25)

### T23: Backfill Missing Digests ✅
1. Created `scripts/backfill-arxiv.py` — reusable script using arXiv API date-range queries
2. Backfilled 5 missing arXiv digests with API data
3. Backfilled 2 missing Web Science digests with Phys.org daily top pages
4. Created 9 Moltbook placeholder stubs (will regenerate when API fixed)
5. Updated all manifests, rebuilt viewer index, pushed to GitHub
6. Enabled Telegram notifications for all cron jobs (was `delivery.mode: "none"`)

### T21: Modularize + Calendar Redesign ✅
[...existing T21 content unchanged...]

## Next

- Monitor the scheduled feed and deployment jobs.
- Consider protected CI credentials for the self-hosted deployment path.

---
*Updated: 2026-11-28 14:44 UTC / 20:14 IST*
