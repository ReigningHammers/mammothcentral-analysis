# Auston Matthews 2-Yr Analysis

**Date:** 2026-12-27
**Snapshot:** 2026-27 stats through Dec 27, 2026
**Cards:** 37, 38

## Question

A reply to a post that floated a Nylander trade said of Matthews: "Not in the last two seasons he isn't" a top-ten NHL player. Does the data back that? (Question as framed in the Card 37 companion script.)

## Bottom Line

From the cards and the audit summary (`audit/matthews_benchmark_summary.json`):

- **Trajectory (Card 37):** Matthews went from 69 G and 107 P in 2023-24 (81 GP) to 53 P in 2025-26 (60 GP). Combined 2025-26 + 2026-27: 100 GP, 45 G, 49 A, 94 P, 0.940 P/GP.
- **Peer cohort, 2025-26 + 2026-27 (audit):** in the cohort of Matthews plus 24 resolved peer stars, 22 peers have strictly more points and 22 have a strictly higher P/GP than Matthews (94 P, 0.94 P/GP). Card 37 states "≥ 22 NHL stars" ahead in points and a higher P/GP.
- **Card 38** states "23 verified NHL skaters ahead of Auston Matthews (94 P) in 2025-26 + 2026-27 combined points." Its table adds Matthew Schaefer (D, 95 P) at #23, a player not in the benchmark summary table. Both statements are kept as published; see Coverage & Omissions.
- **Nylander:** last two combined, Nylander 109 P (105 GP) vs. Matthews 94 P (100 GP). In 2026-27 alone, Matthews leads 41 P / 18 G vs. 30 P / 12 G.
- **Shot profile (Card 37):** slot + crease share of SOG 49.0% → 52.9% → 58.3%, while SOG/GP fell from 4.56 to 3.18 since 2023-24.
- Cohort = 24 peer stars, not a full NHL leaderboard. No defensive or all-around rank is claimed.

## Cards

![Card 37 — Matthews: Last Two Seasons](<cards/Mammoth Central - 37-Matthews-Two-Season-Top-10-Check - Final.png>)

![Card 38 — What Do The Numbers Tell Us?](<cards/Mammoth Central - 38-What-Do-The-Numbers-Tell-Us-Matthews - Final.png>)

| Card | PNG | SVG |
|---|---|---|
| 37 — Matthews Two-Season Top-10 Check | [PNG](<cards/Mammoth Central - 37-Matthews-Two-Season-Top-10-Check - Final.png>) | [SVG](<cards/Mammoth Central - 37-Matthews-Two-Season-Top-10-Check - Final.svg>) |
| 38 — What Do The Numbers Tell Us (Matthews) | [PNG](<cards/Mammoth Central - 38-What-Do-The-Numbers-Tell-Us-Matthews - Final.png>) | [SVG](<cards/Mammoth Central - 38-What-Do-The-Numbers-Tell-Us-Matthews - Final.svg>) |

## Report

No executive brief (PDF) was produced for this inquiry. There is no written markdown audit report either; the audit trail is JSON only.

## Data Snapshot & Provenance

- Source: Mammoth Central MCP (NHL official play-by-play, box scores, shift charts).
- Cohort note in the audit: "Matthews plus 24 resolved peer stars, not a full NHL skater leaderboard."
- Raw responses in `audit/raw/` carry `as_of` timestamps and `computation_version` (for example `dig-computation-v1`) as returned by Mammoth Central.

Audit files:

- [audit/matthews_benchmark_summary.json](audit/matthews_benchmark_summary.json) — season lines, cohort windows and ranks, Nylander comparison, shot locations
- [audit/benchmark_windows.json](audit/benchmark_windows.json) — cohort windows
- [audit/all_player_season_rows.json](audit/all_player_season_rows.json), [audit/peer_profiles_rows.json](audit/peer_profiles_rows.json) — derived player-season rows
- [audit/raw/](audit/raw/) — raw Mammoth Central responses: Matthews profiles, peer profiles (and retry), peer search, Matthews search, Eichel 2026-27, Matthews shot matchups, TOR 2023-24, TOR team profiles, capability inventory, plus the Card 38 QC profile and goalie pulls

## Coverage & Omissions

- The benchmark summary counts 22 cohort peers strictly ahead of Matthews in 2025-26 + 2026-27 points. Card 38 counts 23 verified skaters ahead, including Matthew Schaefer (95 P), whose profile pull is in `audit/raw/card38_qc_profiles_pull.json`. Reviewers should treat this as a cohort-membership difference to confirm.
- 2026-27 is a partial season (through Dec 27, 2026).
- Mammoth Central profiles do not carry a defensive/all-around player rank.
- Not included in git: the MP4 companion videos, superseded card renders, QC crops, and render scripts.

## Review

Definitions: [METHODOLOGY.md](../../METHODOLOGY.md). To challenge a figure, open a [Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md).

## Independence Disclaimer

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.

Licensed under [CC BY 4.0](../../LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
