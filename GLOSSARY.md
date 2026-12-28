# Mammoth Central — Glossary

Terms used in this archive, aligned with [METHODOLOGY.md](METHODOLOGY.md) and the published inquiries. Inquiry-specific notes take precedence for that inquiry. Where a standard NHL analytics term is named here and is not a published figure in the four 2026-12-27 inquiries, the entry says so.

## Strength states

Strength is decoded from the play-by-play situation code and oriented by which team is home or away. Shootouts are excluded from skater stats.

| Term | Meaning in this archive |
|---|---|
| **5v5** | Five skaters per side with both goalies in net. Excludes 4v4, 3v3, power play, shorthanded, and empty-net or pulled-goalie states unless an inquiry says otherwise. |
| **4v4** | Four skaters per side. Counted in all even strength. Distinct from 5v5. |
| **3v3** | Three skaters per side. Counted in all even strength. Distinct from 5v5. |
| **All even strength** | 5v5 + 4v4 + 3v3, excluding power play, shorthanded, empty-net, and shootout. Audit labels also use `even_strength_5v5_4v4_3v3`. |
| **Power play** | The skater's team has more skaters than the opponent. Published splits include **5v4**, **5v3**, and **4v3**. Keller vs Schmaltz groups 5v3/4v3 as "Other PP (5v3/4v3)". |
| **Shorthanded** | The skater's team has fewer skaters than the opponent. Published splits include **4v5**, **3v5**, and **3v4**. Keller vs Schmaltz groups non-4v5 shorthanded states as "Other SH". |
| **5v4** | Power-play state with five attacking skaters and four defending skaters, both goalies in net. Card 36 compares 5v5 with 5v4. |
| **4v5** | Shorthanded state with four defending skaters and five attacking skaters. |
| **6v5 own goalie pull** | Extra-attacker state with the skater's own goalie pulled. Audit labels include `own_pull` and "UTA goalie pulled (6v5/6v4/5v5 delayed)". The deployed opponent-tier notes name this state `6v5_own_pull`. |
| **`opponent_empty_net`** | Opponent goalie pulled. Shot-matchup `empty_net` holds shots into an empty net. Extra-attacker shots with the player's own goalie pulled are a separate pulled-goalie state. |
| **All strengths** | Season totals across recorded strength states, including even strength, power play, shorthanded, and pulled-goalie states, with shootouts excluded from skater stats. |

Keller vs Schmaltz verified ledger even (5v5+4v4+3v3), power-play, and shorthanded SOG, goals, misses, and location bins against `mc_get_player_shot_matchup`. The shot-matchup `empty_net` bin holds only shots into an empty net (opponent goalie pulled). Extra-attacker shots with the player's own goalie pulled sit outside even, PP, SH, and `empty_net` in the shot matchup, and are counted in the season profile shot totals.

## Shot location and scoring

Slot + crease uses the Mammoth Central location bins, normalized to the attacking direction:

- **Crease:** x >= 80 and \|y\| <= 8
- **Slot:** x >= 69 and \|y\| <= 22

The shot-matchup geometry note records: Mammoth Central bins on attack-normalized feet. Slot excludes crease in the published location-bin definition (`x >= 69 and abs(y) <= 22, excluding crease`). Other published bins are `left_circle`, `right_circle`, `point`, and `other`.

**Slot + crease share of SOG** = (slot SOG + crease SOG) / SOG. **SOG** = shots on goal + goals. **SH%** = goals / SOG.

Mammoth Central location bins in this archive are crease, slot, left circle, right circle, point, and other. The four published inquiries report slot + crease share. They do not publish a separate "high-danger" or "perimeter" rate.

**SOG** counts shots on goal and goals. **Shot attempts** in broader NHL analytics usually add missed shots and blocked attempts (Corsi) or missed shots without blocked attempts (Fenwick). The four published inquiries report SOG, goals, and, in the Keller vs Schmaltz audit, missed shots. They do not publish Corsi or Fenwick rates.

## Rate and share metrics

| Term | Meaning in this archive |
|---|---|
| **GP** | Games played, or games dressed, as stated by the inquiry. Dressed GP and profile GP can differ; Keller vs Top 10 NHL RWs records that difference for Mark Stone and Nikita Kucherov. |
| **G, A, P** | Goals, assists, points. Points = goals + assists. |
| **P/GP** | Points per game. Used on Matthews cards and on Keller opponent-strength and RW comparison cards. |
| **G/GP** | Goals per game. Published on the Keller vs Top 10 NHL RWs overall scoring table. |
| **SOG/GP** | Shots on goal per game. Card 37: Matthews SOG/GP fell from 4.56 to 3.18 since 2023-24. |
| **P/60, G/60, A1/60** | Per-60-minute rates used in NHL analytics when ice time is published. The four published inquiries do not report P/60, G/60, or A1/60. Keller vs Schmaltz records that TOI by strength and total TOI are not available for that snapshot (profile `toi_seconds` is null). |
| **SH%** | Goals / SOG. |
| **Points %** | PTS / (2 × GP). |
| **Win %** | W / GP. Does not credit overtime or shootout losses. |
| **SF%, GF%** | On-ice shot-share and goal-share rates used in NHL analytics when on-ice events are published. Keller vs Schmaltz records that on-ice GF/GA, shot shares, and +/- by strength are not available. |
| **xGF%** | Expected-goals share. The deployed opponent-tier methodology note states that those splits are not xG, a forecast, or a causal claim. The four published inquiries do not report xGF or xGF%. |

When a rate is published, use the inquiry's rounding. Examples already published: Matthews combined 0.940 P/GP in the README trajectory line and 0.94 P/GP in the peer-cohort line; Keller 5v5 Opponent Strength uses 0.559 and 0.464 P/GP; the later tier-tool inquiry uses 0.554 and 0.483.

## Opponent strength and tiers

- Opponent records are taken from completed regular-season results for the opponent's season.
- **Opponent strength on a player's points** is the average of the opponents' season Points % (or Win %), weighted by the player's points in those games. **Schedule average** is game-weighted across the team's games. The deployed tier tool notes that team values are schedule-weighted over dressed games.
- **.500+ / sub-.500** splits opponents at Points % .500 unless the inquiry says Win %.
- **Top 8 / Middle 16 / Bottom 8** tiers follow season-specific standings order by Points %.
- Some inquiries use the deployed opponent-tier tool (`mc_get_player_opponent_tier_splits`), which can differ slightly from an earlier game-log computation. Where that happens, the inquiry audit records both and explains the difference.

### Current Standings and At Time of Game

- **Current Standings** (`basis=current_standings`): opponent tiers and .500 splits use the season standings snapshot recorded for that inquiry. Keller vs Top 10 NHL RWs uses `mc_get_player_opponent_tier_splits`, season=mammoth_era, strength=5v5, basis=current_standings, exclude_empty_net=true.
- **At Time of Game**: opponent strength taken from the opponent's record entering that game, rather than from the later current-standings snapshot. The four published inquiries do not publish an at-time-of-game basis. Keller vs Top 10 NHL RWs records one unclassified 2025-26 game for Mark Stone in which the opponent had 0 games played entering the contest, so Points % was undefined.

A club with 0 games played entering a contest has undefined points percentage and undefined standings rank. Those games stay unclassified and are excluded from the five opponent tiers. Missing is not zero.

### Keller `.500` split reconciliation

Keller 5v5 Opponent Strength (game-log computation): .500+ 52 P in 93 GP (0.559 P/GP) and sub-.500 13 P in 28 GP (0.464), with point-weighted opponent Points % .5439 and schedule .5595.

Keller vs Top 10 NHL RWs (deployed tier tool): .500+ 51 P in 92 GP (0.554) and sub-.500 14 P in 29 GP (0.483); point-weighted opponent Points % 0.543 and schedule 0.560. The difference is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly (10 / 41 / 14 P; 0.303 / 0.745 / 0.424).

## Club identity

| Label | Meaning in this archive |
|---|---|
| **UTA / Utah Mammoth** | Current club. Keller inquiries that use the Utah Mammoth era cover 2025-26 and 2026-27. |
| **Utah Hockey Club** | 2024-25 club identity. Keller 5v5 Opponent Strength states that the 2024-25 Utah Hockey Club season is not included. |
| **ARI / Arizona Coyotes** | Inactive predecessor club. Published lineage notes record franchise identifier `franchise:uta-ari` and state that franchise lineage is not the current club. |

Do not merge these identities into one season sample.

## Data-integrity terms

| Term | Meaning in this archive |
|---|---|
| **coverage: complete** | The inquiry or response records that the required records for that scope are complete. Keller vs Top 10 NHL RWs: coverage status complete for all 11; missing_event_games 0. Keller vs Schmaltz: all 40 ledgers are complete, so zero rows are verified zeros. |
| **coverage: partial** | Some required fields or records are missing or incomplete. A partial season (for example 2026-27 through Dec 27, 2026) is also described as partial in the Matthews inquiry. |
| **coverage: unavailable** | The value or season row is not published. Example: 2025-26 points for Patrick Kane, Vladimir Tarasenko, and Eeli Tolvanen after `season_statistics_not_in_catalog`. |
| **`unknown_is_not_zero`** | A missing, null, or unavailable value is reported as unknown or unavailable. A zero is reported only when the underlying records are complete and show none. |
| **observed** | A recorded count or result from play-by-play, box scores, shift charts, profiles, or completed-game results. Deployed tier-split responses label qualification as observation. |
| **derived** | A value computed from observed records, such as P/GP, SH%, slot + crease share, Points %, Win %, point-weighted opponent strength, or a tier split. |
| **as_of** | Freshness timestamp recorded on a Mammoth Central response, kept in audit files when the source recorded it. |
| **computation_version** | Computation label recorded on a Mammoth Central response (for example `dig-computation-v1`). |
| **cohort** | A named comparison set stated on the card and in the audit. A cohort is a full NHL leaderboard only when the inquiry says so. |

## Descriptive limit

These analyses describe what the recorded data shows. They do not support causal claims and are not predictions.

## Independence

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. Licensed under [CC BY 4.0](LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
