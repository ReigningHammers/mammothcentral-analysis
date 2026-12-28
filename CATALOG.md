# Mammoth Central — Inquiry Catalog

Structured catalog of the four published inquiries in this archive. Every figure below is taken from the inquiry README or the audit file named in that README. Inquiry-specific notes take precedence over this catalog if they differ.

Shared definitions: [METHODOLOGY.md](METHODOLOGY.md). Term definitions: [GLOSSARY.md](GLOSSARY.md). Archive overview: [AI_OVERVIEW.md](AI_OVERVIEW.md).

---

## 2026-12-27-keller-vs-schmaltz

| Field | Value |
|---|---|
| Canonical inquiry ID | `2026-12-27-keller-vs-schmaltz` |
| Date | 2026-12-27 |
| Snapshot | 40 completed 2026-27 UTA regular-season games, 2026020013 (Oct 1) through 2026020610 (Dec 26, LAK 4, UTA 0) |
| Seasons covered | 2026-27 |
| Entities | #8 Nick Schmaltz; #9 Clayton Keller; UTA |
| Cards | 36 |
| Research question | Fans say #8 Nick Schmaltz and #9 Clayton Keller haven't been good at five-on-five and excel at five-on-four. Does that hold up? (Question as framed in the Card 36 companion script.) |

### Verified key findings

From the verified audit report and Card 36:

- **Schmaltz (27 GP):** 8 of his 11 goals came on the 5v4 power play — 8 G / 24 SOG, 33.3% SH%, 79.2% slot + crease (19/24). At 5v5: 3 G / 31 SOG, 9.7% SH%. Card 36 lists him #1 on UTA in PP goals (25.8% of UTA's 31 PP goals).
- **Keller (39 GP):** 5 of his 8 goals, and 56 of his 88 SOG, came at 5v5 — 5 G / 56 SOG, 8.9% SH%, 48.2% slot + crease (27/56) vs. the UTA 5v5 average of 38.6%. At 5v4: 2 G / 16 SOG, 12.5% SH%.
- **Dec 26 at LAK:** Schmaltz 0 G / 0 SOG; Keller 0 G / 1 SOG, all 5v5.
- Assists (Keller 31, Schmaltz 13) are not split by strength in Mammoth Central yet.
- Card 36: "Descriptive splits only. Not a causal claim."

Profiles (`mc_get_player_profile`, 20262027): Keller GP 39, 8 G, 31 A, 39 P, 88 SOG, 9.1%. Schmaltz GP 27, 11 G, 13 A, 24 P, 60 SOG, 18.3%.

### Caveats and reconciliation notes

- Assists and points by strength: the event ledger has no assist fields; profiles give season assists only.
- TOI by strength and total TOI: not available (profile `toi_seconds` is null; box-score TOI is game-level only and absent for 2026020588 and 2026020610).
- On-ice GF/GA, shot shares, and +/- by strength: not available.
- Keller did not dress 2026020370 (Nov 21 vs ANA). Schmaltz did not dress 2026020307 through 2026020474 (Nov 12 – Dec 5, 12 games).
- Zero rows are verified zeros: all 40 ledgers are complete.
- No executive brief (PDF) was produced for this inquiry. The written audit report is [audit/keller_schmaltz_splits_report.md](inquiries/2026-12-27-keller-vs-schmaltz/audit/keller_schmaltz_splits_report.md).

### Files

- [README.md](inquiries/2026-12-27-keller-vs-schmaltz/README.md)
- [cards/](inquiries/2026-12-27-keller-vs-schmaltz/cards/)
- Report: none
- [audit/](inquiries/2026-12-27-keller-vs-schmaltz/audit/)
- [audit/keller_schmaltz_splits_report.md](inquiries/2026-12-27-keller-vs-schmaltz/audit/keller_schmaltz_splits_report.md)

---

## 2026-12-27-auston-matthews-2yr

| Field | Value |
|---|---|
| Canonical inquiry ID | `2026-12-27-auston-matthews-2yr` |
| Date | 2026-12-27 |
| Snapshot | 2026-27 stats through Dec 27, 2026 |
| Seasons covered | 2023-24 trajectory context; combined 2025-26 + 2026-27; 2026-27 is a partial season (through Dec 27, 2026) |
| Entities | Auston Matthews; named peer cohort; William Nylander; Matthew Schaefer (Card 38) |
| Cards | 37, 38 |
| Research question | A reply to a post that floated a Nylander trade said of Matthews: "Not in the last two seasons he isn't" a top-ten NHL player. Does the data back that? (Question as framed in the Card 37 companion script.) |

### Verified key findings

From the cards and the audit summary (`audit/matthews_benchmark_summary.json`):

- **Trajectory (Card 37):** Matthews went from 69 G and 107 P in 2023-24 (81 GP) to 53 P in 2025-26 (60 GP). Combined 2025-26 + 2026-27: 100 GP, 45 G, 49 A, 94 P, 0.940 P/GP.
- **Peer cohort, 2025-26 + 2026-27 (audit):** in the cohort of Matthews plus 24 resolved peer stars, 22 peers have strictly more points and 22 have a strictly higher P/GP than Matthews (94 P, 0.94 P/GP). Card 37 states "≥ 22 NHL stars" ahead in points and a higher P/GP.
- **Card 38** states "23 verified NHL skaters ahead of Auston Matthews (94 P) in 2025-26 + 2026-27 combined points." Its table adds Matthew Schaefer (D, 95 P) at #23, a player not in the benchmark summary table. Both statements are kept as published; see Coverage & Omissions.
- **Nylander:** last two combined, Nylander 109 P (105 GP) vs. Matthews 94 P (100 GP). In 2026-27 alone, Matthews leads 41 P / 18 G vs. 30 P / 12 G.
- **Shot profile (Card 37):** slot + crease share of SOG 49.0% → 52.9% → 58.3%, while SOG/GP fell from 4.56 to 3.18 since 2023-24.
- Cohort = 24 peer stars, not a full NHL leaderboard. No defensive or all-around rank is claimed.

### Caveats and reconciliation notes

- The benchmark summary counts 22 cohort peers strictly ahead of Matthews in 2025-26 + 2026-27 points. Card 38 counts 23 verified skaters ahead, including Matthew Schaefer (95 P), whose profile pull is in `audit/raw/card38_qc_profiles_pull.json`. Reviewers should treat this as a cohort-membership difference to confirm.
- 2026-27 is a partial season (through Dec 27, 2026).
- Mammoth Central profiles do not carry a defensive/all-around player rank.
- No executive brief (PDF) was produced for this inquiry. There is no written markdown audit report either; the audit trail is JSON only.
- Cohort note in the audit: "Matthews plus 24 resolved peer stars, not a full NHL skater leaderboard."

### Files

- [README.md](inquiries/2026-12-27-auston-matthews-2yr/README.md)
- [cards/](inquiries/2026-12-27-auston-matthews-2yr/cards/)
- Report: none
- [audit/](inquiries/2026-12-27-auston-matthews-2yr/audit/)
- [audit/matthews_benchmark_summary.json](inquiries/2026-12-27-auston-matthews-2yr/audit/matthews_benchmark_summary.json)

---

## 2026-12-27-keller-5v5-opponent-strength

| Field | Value |
|---|---|
| Canonical inquiry ID | `2026-12-27-keller-5v5-opponent-strength` |
| Date | 2026-12-27 |
| Snapshot | Utah Mammoth era, 2025-26 and 2026-27 regular seasons, through Dec 27, 2026 |
| Seasons covered | 2025-26 and 2026-27. The 2024-25 Utah Hockey Club season is not included. |
| Entities | Clayton Keller; UTA; season-specific opponents |
| Cards | 39, 40, 41 |
| Research question | Does Clayton Keller score his 5v5 points against good teams? |

### Verified key findings

From the executive brief:

- Keller is not padding his 5v5 points against sub-.500 teams. His 5v5 rate is 0.559 P/GP against opponents at or above .500 Points % and 0.464 P/GP against sub-.500 opponents.
- The drop-off is specifically against the Top 8, at 0.303 P/GP, while 63.1% of his 5v5 points came against the Middle 16, at 0.745 P/GP.
- 65 five-on-five points (19 G, 46 A) in 121 GP dressed (122 UTA games). Opponent Points % on his 5v5 points: .5439, vs. UTA schedule average .5595.
- 80.0% of his 5v5 points (52 of 65) came against .500+ opponents.
- By raw Win %, the split reverses: ≥ .500 Win % 28 P (43.1%), < .500 Win % 37 P (56.9%), because overtime and shootout losses still award a standings point.
- Descriptive only; not a causal claim and not a prediction.

Parsed goal events reconcile exactly to `mc_get_player_strength_splits`: 49 five-on-five points in 2025-26 and 16 in 2026-27, 65 combined. Keller dressed in 121 of 122 Utah games and missed 2026020370 vs. ANA (Nov 21, 2026).

### Caveats and reconciliation notes

- Scope is the Utah Mammoth era (2025-26 and 2026-27). 2024-25 is not included.
- Opponent records derived from completed regular-season results (`mc_get_team_games`), because `mc_get_team_profile` does not publish W-L-OTL.
- Note: the later [Keller vs Top 10 NHL RWs](inquiries/2026-12-27-keller-vs-top-10-rws/README.md) inquiry uses the deployed opponent-tier tool, which reports Keller's .500+ split as 51 P in 92 GP (0.554) and sub-.500 as 14 P in 29 GP (0.483). That inquiry's audit explains the difference, which is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly.

### Files

- [README.md](inquiries/2026-12-27-keller-5v5-opponent-strength/README.md)
- [cards/](inquiries/2026-12-27-keller-5v5-opponent-strength/cards/)
- [report/](inquiries/2026-12-27-keller-5v5-opponent-strength/report/) — [Mammoth Central - Clayton Keller 5v5 Opponent Strength Report (2025-27).pdf](<inquiries/2026-12-27-keller-5v5-opponent-strength/report/Mammoth Central - Clayton Keller 5v5 Opponent Strength Report (2025-27).pdf>)
- [audit/](inquiries/2026-12-27-keller-5v5-opponent-strength/audit/)
- [audit/keller_opponent_strength.md](inquiries/2026-12-27-keller-5v5-opponent-strength/audit/keller_opponent_strength.md)

---

## 2026-12-27-keller-vs-top-10-rws

| Field | Value |
|---|---|
| Canonical inquiry ID | `2026-12-27-keller-vs-top-10-rws` |
| Date | 2026-12-27 |
| Snapshot | Utah Mammoth era, 2025-26 + 2026-27 regular seasons, through Dec 27, 2026 |
| Seasons covered | 2025-26 and 2026-27 |
| Entities | Clayton Keller; comparison group of the top 10 Mammoth Central RWs plus #11 Beckett Sennecke (10 peers) |
| Cards | 42, 43, 44 |
| Research question | How does Clayton Keller compare with the NHL's top right wingers, overall and by 5v5 opponent strength? |

### Verified key findings

From the audit (`audit/comparison.md`) and Cards 42–44:

- Keller is 3rd among Mammoth Central RWs by combined points (127), inside the top 10. The comparison group is the top 10 plus #11 Beckett Sennecke (10 peers). Card 42: ranked 3rd in points and assists, 6th in P/GP among these 11.
- Card 43: Keller is 11th of 11 vs. the Top 8 (0.303) and vs. the Bottom 8 (0.424), and 2nd of 11 vs. the Middle 16 (0.745), behind only Kucherov (0.860).
- Card 44: Keller's 5v5 points came against opponents at .543 Points %, vs. .560 on his schedule (delta −.017). His sub-.500 5v5 rate, 0.483 P/GP, is the lowest of these 11; his .500+ rate, 0.554, is 6th.
- Descriptive only.

Cohort: players listed RW (2026-27) or R (2025-26) on `mc_get_team_roster` for all 32 teams, ranked by combined regular-season points from `mc_get_player_profile`. Opponent tiers: `mc_get_player_opponent_tier_splits`, season=mammoth_era, strength=5v5, basis=current_standings, exclude_empty_net=true, team filter omitted.

### Caveats and reconciliation notes

- Keller 5v5 points reconcile to 65 (49 in 2025-26, 16 in 2026-27) and 121 dressed games.
- The deployed tier tool differs from the earlier game-log computation in [Keller 5v5 Opponent Strength](inquiries/2026-12-27-keller-5v5-opponent-strength/README.md) on the .500+ / sub-.500 split (tool: .500+ 51 P in 92 GP, 0.554; sub-.500 14 P in 29 GP, 0.483; earlier: 52 P in 93 GP, 0.559 and 13 P in 28 GP, 0.464). The difference is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly.
- Mark Stone: profile GP 95; tier-split dressed GP 96, including 1 unclassified 2025-26 game. Kucherov: profile GP 107, tier-split dressed GP 108.
- Catalog gap: `mc_get_player_profile` returned `season_statistics_not_in_catalog` for 2025-26 for Patrick Kane, Vladimir Tarasenko, and Eeli Tolvanen. Their 2025-26 points are unavailable and were not filled from outside sources. Unknown is not zero.
- Seth Jarvis is outside this comparison (listed RW on the 2026-27 CAR roster but C on 2025-26; 90 combined points).
- Coverage status complete for all 11; missing_event_games 0.
- No executive brief (PDF) was produced for this inquiry.

### Files

- [README.md](inquiries/2026-12-27-keller-vs-top-10-rws/README.md)
- [cards/](inquiries/2026-12-27-keller-vs-top-10-rws/cards/)
- Report: none
- [audit/](inquiries/2026-12-27-keller-vs-top-10-rws/audit/)
- [audit/comparison.md](inquiries/2026-12-27-keller-vs-top-10-rws/audit/comparison.md)

---

## Review

To challenge a figure, open a [Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md).

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. Licensed under [CC BY 4.0](LICENSE). Attribute Mammoth Central (https://mammothcentral.com).
