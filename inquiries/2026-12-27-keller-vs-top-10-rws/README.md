# Keller vs Top 10 NHL RWs

**Date:** 2026-12-27
**Snapshot:** Utah Mammoth era, 2025-26 + 2026-27 regular seasons, through Dec 27, 2026
**Cards:** 42, 43, 44

## Question

How does Clayton Keller compare with the NHL's top right wingers, overall and by 5v5 opponent strength?

## Bottom Line

From the audit (`audit/comparison.md`) and Cards 42–44:

- Keller is 3rd among Mammoth Central RWs by combined points (127), inside the top 10. The comparison group is the top 10 plus #11 Beckett Sennecke (10 peers). Card 42: ranked 3rd in points and assists, 6th in P/GP among these 11.
- Card 43: Keller is 11th of 11 vs. the Top 8 (0.303) and vs. the Bottom 8 (0.424), and 2nd of 11 vs. the Middle 16 (0.745), behind only Kucherov (0.860).
- Card 44: Keller's 5v5 points came against opponents at .543 Points %, vs. .560 on his schedule (delta −.017). His sub-.500 5v5 rate, 0.483 P/GP, is the lowest of these 11; his .500+ rate, 0.554, is 6th.
- Descriptive only.

## Cards

![Card 42 — Keller vs. the NHL's Top Right Wingers](<cards/Mammoth Central - 42-Keller-vs-Top10-RW-Scoring - Final.png>)

![Card 43 — 5v5 Points per Game by Opponent Tier](<cards/Mammoth Central - 43-Keller-vs-Top10-RW-5v5-Tiers - Final.png>)

![Card 44 — How Strong Were the Teams on His 5v5 Points?](<cards/Mammoth Central - 44-Keller-vs-Top10-RW-Opp-Strength - Final.png>)

| Card | PNG | SVG |
|---|---|---|
| 42 — RW Scoring | [PNG](<cards/Mammoth Central - 42-Keller-vs-Top10-RW-Scoring - Final.png>) | [SVG](<cards/Mammoth Central - 42-Keller-vs-Top10-RW-Scoring - Final.svg>) |
| 43 — 5v5 Tiers | [PNG](<cards/Mammoth Central - 43-Keller-vs-Top10-RW-5v5-Tiers - Final.png>) | [SVG](<cards/Mammoth Central - 43-Keller-vs-Top10-RW-5v5-Tiers - Final.svg>) |
| 44 — Opponent Strength | [PNG](<cards/Mammoth Central - 44-Keller-vs-Top10-RW-Opp-Strength - Final.png>) | [SVG](<cards/Mammoth Central - 44-Keller-vs-Top10-RW-Opp-Strength - Final.svg>) |

## Report

No executive brief (PDF) was produced for this inquiry.

## Data Snapshot & Provenance

- Source: Mammoth Central MCP only.
- Cohort: players listed RW (2026-27) or R (2025-26) on `mc_get_team_roster` for all 32 teams, ranked by combined regular-season points from `mc_get_player_profile`.
- Opponent tiers: `mc_get_player_opponent_tier_splits`, season=mammoth_era, strength=5v5, basis=current_standings, exclude_empty_net=true, team filter omitted.

Audit files:

- [audit/comparison.md](audit/comparison.md) — written comparison and notes
- [audit/comparison.json](audit/comparison.json) — derived comparison rows
- [audit/raw/](audit/raw/) — RW candidates, 5v5 tier splits, Keller tier data, RW profiles, UTA roster, all rosters

## Coverage & Omissions

- Keller 5v5 points reconcile to 65 (49 in 2025-26, 16 in 2026-27) and 121 dressed games.
- The deployed tier tool differs from the earlier game-log computation in [Keller 5v5 Opponent Strength](../2026-12-27-keller-5v5-opponent-strength/) on the .500+ / sub-.500 split (tool: .500+ 51 P in 92 GP, 0.554; sub-.500 14 P in 29 GP, 0.483; earlier: 52 P in 93 GP, 0.559 and 13 P in 28 GP, 0.464). The difference is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly.
- Mark Stone: profile GP 95; tier-split dressed GP 96, including 1 unclassified 2025-26 game. Kucherov: profile GP 107, tier-split dressed GP 108.
- Catalog gap: `mc_get_player_profile` returned `season_statistics_not_in_catalog` for 2025-26 for Patrick Kane, Vladimir Tarasenko, and Eeli Tolvanen. Their 2025-26 points are unavailable and were not filled from outside sources. Unknown is not zero.
- Seth Jarvis is outside this comparison (listed RW on the 2026-27 CAR roster but C on 2025-26; 90 combined points).
- Coverage status complete for all 11; missing_event_games 0.
- Not included in git: render scripts.

## Review

Definitions: [METHODOLOGY.md](../../METHODOLOGY.md). To challenge a figure, open a [Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md).

## Independence Disclaimer

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.

Licensed under [CC BY 4.0](../../LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
