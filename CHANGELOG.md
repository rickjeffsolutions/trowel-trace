# Changelog

All notable changes to TrowelTrace are noted here. Versioning is roughly semver but I've bent the rules a couple times.

---

## [2.4.1] - 2026-05-30

- Hotfix for the UNESCO 1970 compliance checker throwing false positives on pre-Columbian ceramics when the excavation permit country code didn't match the artifact origin region — this was embarrassing, sorry (#1337)
- Fixed repatriation request PDFs not attaching the chain-of-custody hash correctly when more than 14 artifacts were bundled in a single submission
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added support for multi-jurisdiction repatriation workflows — you can now route a request through up to three signatory nations before it hits the museum acquisition queue, which was the whole point of #892 and took way longer than I expected
- Cryptographic provenance linking now uses a proper Merkle-style structure per artifact batch instead of the flat hash chain I bodged together in 1.x; existing records migrate automatically on first run but back up your DB first
- The artifact intake form finally validates IADAA provenance declaration fields inline instead of waiting until submission to tell you something's wrong
- Performance improvements

---

## [2.3.2] - 2026-02-08

- Patched an edge case where coins flagged under the Cultural Property Implementation Act review queue would lose their excavation permit linkage after a status update — reported in #441, honestly should have caught this in testing
- Improved the suspiciously-clean-pottery heuristic (yes, that's a real feature, no I'm not removing it) to weight acquisition date gaps more heavily relative to documented soil stratification data

---

## [2.2.0] - 2025-09-03

- First pass at the museum acquisition pipeline integration — TrowelTrace can now push finalized provenance records directly to a configurable acquisition endpoint with full UNESCO compliance metadata attached, no more exporting CSVs and emailing them like it's 2009
- Repatriation request dashboard got a significant overhaul; status tracking is actually readable now and you can see the full diplomatic correspondence thread alongside the artifact record without jumping between screens
- Added bulk import for legacy excavation permits going back to 1971, with best-effort mapping to the current provenance schema; anything it can't confidently map gets flagged for manual review instead of silently dropped
- Performance improvements