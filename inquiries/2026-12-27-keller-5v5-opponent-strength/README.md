# Keller 5v5 Opponent Strength

**Date:** 2026-12-27
**Snapshot:** Utah Mammoth era, 2025-26 and 2026-27 regular seasons, through Dec 27, 2026
**Cards:** 39, 40, 41

## Question

Does Clayton Keller score his 5v5 points against good teams?

## Bottom Line

From the executive brief:

- Keller is not padding his 5v5 points against sub-.500 teams. His 5v5 rate is 0.559 P/GP against opponents at or above .500 Points % and 0.464 P/GP against sub-.500 opponents.
- The drop-off is specifically against the Top 8, at 0.303 P/GP, while 63.1% of his 5v5 points came against the Middle 16, at 0.745 P/GP.
- 65 five-on-five points (19 G, 46 A) in 121 GP dressed (122 UTA games). Opponent Points % on his 5v5 points: .5439, vs. UTA schedule average .5595.
- 80.0% of his 5v5 points (52 of 65) came against .500+ opponents.
- By raw Win %, the split reverses: ≥ .500 Win % 28 P (43.1%), < .500 Win % 37 P (56.9%), because overtime and shootout losses still award a standings point.
- Descriptive only; not a causal claim and not a prediction.

Note: the later [Keller vs Top 10 NHL RWs](../2026-12-27-keller-vs-top-10-rws/) inquiry uses the deployed opponent-tier tool, which reports Keller's .500+ split as 51 P in 92 GP (0.554) and sub-.500 as 14 P in 29 GP (0.483). That inquiry's audit explains the difference, which is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly.

## Cards

![Card 39 — Does Keller Score Against Good Teams?](<cards/Mammoth Central - 39-Keller-5v5-Opponent-Strength-Headline - Final.png>)

![Card 40 — The Real Split: Top 8 vs. Middle 16](<cards/Mammoth Central - 40-Keller-5v5-Tier-Split-Top8-Mid16-Bot8 - Final.png>)

![Card 41 — Points % vs. Raw Win % and All Even Strength](<cards/Mammoth Central - 41-Keller-PointsPct-vs-WinPct-And-ES - Final.png>)

| Card | PNG | SVG |
|---|---|---|
| 39 — Opponent Strength Headline | [PNG](<cards/Mammoth Central - 39-Keller-5v5-Opponent-Strength-Headline - Final.png>) | [SVG](<cards/Mammoth Central - 39-Keller-5v5-Opponent-Strength-Headline - Final.svg>) |
| 40 — Tier Split Top 8 / Middle 16 / Bottom 8 | [PNG](<cards/Mammoth Central - 40-Keller-5v5-Tier-Split-Top8-Mid16-Bot8 - Final.png>) | [SVG](<cards/Mammoth Central - 40-Keller-5v5-Tier-Split-Top8-Mid16-Bot8 - Final.svg>) |
| 41 — Points % vs Win % and Even Strength | [PNG](<cards/Mammoth Central - 41-Keller-PointsPct-vs-WinPct-And-ES - Final.png>) | [SVG](<cards/Mammoth Central - 41-Keller-PointsPct-vs-WinPct-And-ES - Final.svg>) |

## Report

[Mammoth Central - Clayton Keller 5v5 Opponent Strength Report (2025-27).pdf](<report/Mammoth Central - Clayton Keller 5v5 Opponent Strength Report (2025-27).pdf>) — 2-page executive brief.

## Data Snapshot & Provenance

- Source: Mammoth Central only. Opponent records derived from completed regular-season results (`mc_get_team_games`), because `mc_get_team_profile` does not publish W-L-OTL.
- Parsed goal events reconcile exactly to `mc_get_player_strength_splits`: 49 five-on-five points in 2025-26 and 16 in 2026-27, 65 combined.
- Keller dressed in 121 of 122 Utah games and missed 2026020370 vs. ANA (Nov 21, 2026). The 2024-25 Utah Hockey Club season is not included.

Audit files:

- [audit/keller_opponent_strength.md](audit/keller_opponent_strength.md) — written audit report
- [audit/keller_opponent_strength.json](audit/keller_opponent_strength.json) — standings, reconciliation, scopes, games, Keller points
- [audit/keller_point_events.json](audit/keller_point_events.json) — Keller point events
- [audit/standings_from_team_games.json](audit/standings_from_team_games.json) — opponent standings derived from team games
- [audit/raw/raw_goal_events.json](audit/raw/raw_goal_events.json), [audit/raw/raw_team_games.json](audit/raw/raw_team_games.json) — raw Mammoth Central extracts

## Coverage & Omissions

- Scope is the Utah Mammoth era (2025-26 and 2026-27). 2024-25 is not included.
- Not included in git: the report HTML source, PDF page renders, and render scripts.

## Review

Definitions: [METHODOLOGY.md](../../METHODOLOGY.md). To challenge a figure, open a [Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md).

## Independence Disclaimer

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.

Licensed under [CC BY 4.0](../../LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
