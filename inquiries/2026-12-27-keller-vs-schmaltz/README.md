# Keller vs Schmaltz — 2026-27 strength splits

**Date:** 2026-12-27
**Snapshot:** 40 completed 2026-27 UTA regular-season games, 2026020013 (Oct 1) through 2026020610 (Dec 26, LAK 4, UTA 0)
**Cards:** 36

## Question

Fans say #8 Nick Schmaltz and #9 Clayton Keller haven't been good at five-on-five and excel at five-on-four. Does that hold up? (Question as framed in the Card 36 companion script.)

## Bottom Line

From the verified audit report and Card 36:

- **Schmaltz (27 GP):** 8 of his 11 goals came on the 5v4 power play — 8 G / 24 SOG, 33.3% SH%, 79.2% slot + crease (19/24). At 5v5: 3 G / 31 SOG, 9.7% SH%. Card 36 lists him #1 on UTA in PP goals (25.8% of UTA's 31 PP goals).
- **Keller (39 GP):** 5 of his 8 goals, and 56 of his 88 SOG, came at 5v5 — 5 G / 56 SOG, 8.9% SH%, 48.2% slot + crease (27/56) vs. the UTA 5v5 average of 38.6%. At 5v4: 2 G / 16 SOG, 12.5% SH%.
- **Dec 26 at LAK:** Schmaltz 0 G / 0 SOG; Keller 0 G / 1 SOG, all 5v5.
- Assists (Keller 31, Schmaltz 13) are not split by strength in Mammoth Central yet.
- Card 36: "Descriptive splits only. Not a causal claim."

## Cards

![Card 36 — #8 & #9: 5v5 vs. 5v4](<cards/Mammoth Central - 36-Keller-and-Schmaltz-Strength-Splits - Final.png>)

| Card | PNG | SVG |
|---|---|---|
| 36 — Keller and Schmaltz Strength Splits | [PNG](<cards/Mammoth Central - 36-Keller-and-Schmaltz-Strength-Splits - Final.png>) | [SVG](<cards/Mammoth Central - 36-Keller-and-Schmaltz-Strength-Splits - Final.svg>) |

## Report

No executive brief (PDF) was produced for this inquiry. The written audit report is [audit/keller_schmaltz_splits_report.md](audit/keller_schmaltz_splits_report.md).

## Data Snapshot & Provenance

- Source: Mammoth Central only (NHL official play-by-play, box scores, shift charts).
- Coverage: 39 full ledgers reused from a cached ledger file, plus 2026020610; all 40 re-checked on Dec 27 with `mc_get_games_batch`, with every snapshot token identical to the cache. Shootouts excluded.
- Ledger strength splits were verified against `mc_get_player_shot_matchup`: even, power-play, and shorthanded SOG, goals, misses, and location bins match exactly for both players.
- Profiles (`mc_get_player_profile`, 20262027): Keller GP 39, 8 G, 31 A, 39 P, 88 SOG, 9.1%. Schmaltz GP 27, 11 G, 13 A, 24 P, 60 SOG, 18.3%.

Audit files:

- [audit/keller_schmaltz_splits_report.md](audit/keller_schmaltz_splits_report.md) — written audit report (one internal working path redacted; no numbers changed)
- [audit/keller_schmaltz_splits.json](audit/keller_schmaltz_splits.json) — derived splits, reconciliation, ranks, per-game rows
- [audit/combined_per_game.json](audit/combined_per_game.json) — combined #8 + #9 per-game rows
- [audit/peer_context.json](audit/peer_context.json) — UTA teammate context
- [audit/uta_skater_event_rows.json](audit/uta_skater_event_rows.json) — UTA skater event rows
- [audit/raw/](audit/raw/) — raw Mammoth Central responses: shot matchups by strength for both players, player profiles, team profile, penalties for 2026020610, schedule pressure

## Coverage & Omissions

- Assists and points by strength: the event ledger has no assist fields; profiles give season assists only.
- TOI by strength and total TOI: not available (profile `toi_seconds` is null; box-score TOI is game-level only and absent for 2026020588 and 2026020610).
- On-ice GF/GA, shot shares, and +/- by strength: not available.
- Keller did not dress 2026020370 (Nov 21 vs ANA). Schmaltz did not dress 2026020307 through 2026020474 (Nov 12 – Dec 5, 12 games).
- Not included in git: the 4.7 MB cached 40-game event ledger and the batch re-check payloads (intermediate working files), the MP4 companion videos, and the render scripts.
- Zero rows are verified zeros: all 40 ledgers are complete.

## Review

Definitions: [METHODOLOGY.md](../../METHODOLOGY.md). To challenge a figure, open a [Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md).

## Independence Disclaimer

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.

Licensed under [CC BY 4.0](../../LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
