# Keller (#9) and Schmaltz (#8): 2026-27 strength splits, last night, and top games

Source: Mammoth Central MCP only. 40 completed 2026-27 UTA regular-season games, 2026020013 (Oct 1) through 2026020610 (Dec 26, LAK 4, UTA 0). Team profile games_played = 40.

Coverage: 39 full ledgers reused from the cached 39-game ledger file `2026-12-26-uta-vs-tiers/uta_39_full_events_cached.json` (internal working path redacted); 2026020610 from postgame `page1.json` + `page2.json` (323/323 events). All 40 re-checked today with `mc_get_games_batch` (pairs of games): every snapshot token identical and every first-page event identical to the cache; every ledger has unique events equal to `total_events`. Shootouts excluded from stats.

Strength decoding: situation_code = [away goalie][away skaters][home skaters][home goalie]; oriented by UTA home/away in each game. Verified against `mc_get_player_shot_matchup`: ledger even (5v5+4v4+3v3), power_play, shorthanded SOG, goals, misses and every location bin match the shot-matchup totals exactly for both players.

Definitions: SOG = shot-on-goal + goal events. SH% = G/SOG. Slot+Crease uses the Mammoth Central location bins (crease x>=80 & |y|<=8; slot x>=69 & |y|<=22, attacking-direction normalized). "Blocks (by player)" = blocked-shot events credited to the player as the blocker. Missed = missed-shot events. Faceoff wins = faceoff events credited to the player (faceoff losses are not recorded per player). Penalties drawn from `mc_get_game_penalties` drawn_by_player_id (40 games).

Profiles (mc_get_player_profile, 20262027): Keller GP 39, 8 G, 31 A, 39 P, 88 SOG, 9.1%. Schmaltz GP 27, 11 G, 13 A, 24 P, 60 SOG, 18.3%. Ledger G/SOG match both profiles. Keller did not dress 2026020370 (Nov 21 vs ANA). Schmaltz did not dress 2026020307 through 2026020474 (Nov 12 - Dec 5, 12 games). Per-game averages use each player's GP.

## Season by strength

### #9 Clayton Keller (39 GP)

| Scenario | G | SOG | SH% | Missed | Slot SOG | Crease SOG | Slot+Crease SOG | Slot+Crease share of SOG | Slot+Crease G | Giveaways | Takeaways | Hits | Blocks (by player) | Pen taken | Pen drawn | FO wins |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5v5 | 5 | 56 | 8.9% | 38 | 16 | 11 | 27 | 48.2% | 3 | 43 | 9 | 12 | 21 | 7 | 10 | 0 |
| 5v4 PP | 2 | 16 | 12.5% | 11 | 3 | 1 | 4 | 25.0% | 1 | 8 | 2 | 1 | 14 | 6 | 0 | 0 |
| Other PP (5v3/4v3) | 0 | 1 | 0.0% | 0 | 0 | 0 | 0 | 0.0% | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 0 |
| All PP | 2 | 17 | 11.8% | 11 | 3 | 1 | 4 | 23.5% | 1 | 9 | 2 | 1 | 16 | 6 | 0 | 0 |
| 4v5 SH | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Other SH | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| All SH | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4v4 | 0 | 4 | 0.0% | 0 | 1 | 0 | 1 | 25.0% | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3v3 | 0 | 6 | 0.0% | 3 | 2 | 1 | 3 | 50.0% | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| UTA goalie pulled (6v5/6v4/5v5 delayed) | 0 | 4 | 0.0% | 2 | 0 | 2 | 2 | 50.0% | 0 | 2 | 0 | 0 | 4 | 0 | 2 | 0 |
| Opponent goalie pulled (empty net) | 1 | 1 | 100.0% | 0 | 0 | 0 | 0 | 0.0% | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| All strengths | 8 | 88 | 9.1% | 54 | 22 | 15 | 37 | 42.0% | 4 | 55 | 11 | 13 | 41 | 13 | 12 | 0 |

### #8 Nick Schmaltz (27 GP)

| Scenario | G | SOG | SH% | Missed | Slot SOG | Crease SOG | Slot+Crease SOG | Slot+Crease share of SOG | Slot+Crease G | Giveaways | Takeaways | Hits | Blocks (by player) | Pen taken | Pen drawn | FO wins |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5v5 | 3 | 31 | 9.7% | 10 | 10 | 3 | 13 | 41.9% | 2 | 18 | 11 | 9 | 14 | 2 | 4 | 71 |
| 5v4 PP | 8 | 24 | 33.3% | 5 | 9 | 10 | 19 | 79.2% | 8 | 5 | 0 | 1 | 2 | 0 | 0 | 20 |
| Other PP (5v3/4v3) | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |
| All PP | 8 | 24 | 33.3% | 5 | 9 | 10 | 19 | 79.2% | 8 | 5 | 0 | 1 | 2 | 0 | 0 | 21 |
| 4v5 SH | 0 | 2 | 0.0% | 0 | 1 | 1 | 2 | 100.0% | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| Other SH | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| All SH | 0 | 2 | 0.0% | 0 | 1 | 1 | 2 | 100.0% | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 4v4 | 0 | 2 | 0.0% | 0 | 2 | 0 | 2 | 100.0% | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 4 |
| 3v3 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| UTA goalie pulled (6v5/6v4/5v5 delayed) | 0 | 1 | 0.0% | 2 | 1 | 0 | 1 | 100.0% | 0 | 0 | 0 | 1 | 3 | 0 | 0 | 0 |
| Opponent goalie pulled (empty net) | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| All strengths | 11 | 60 | 18.3% | 17 | 23 | 14 | 37 | 61.7% | 10 | 24 | 11 | 11 | 20 | 3 | 4 | 98 |

### Combined #8 + #9

| Scenario | G | SOG | SH% | Missed | Slot SOG | Crease SOG | Slot+Crease SOG | Slot+Crease share of SOG | Slot+Crease G | Giveaways | Takeaways | Hits | Blocks (by player) | Pen taken | Pen drawn | FO wins |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5v5 | 8 | 87 | 9.2% | 48 | 26 | 14 | 40 | 46.0% | 5 | 61 | 20 | 21 | 35 | 9 | 14 | 71 |
| 5v4 PP | 10 | 40 | 25.0% | 16 | 12 | 11 | 23 | 57.5% | 9 | 13 | 2 | 2 | 16 | 6 | 0 | 20 |
| Other PP (5v3/4v3) | 0 | 1 | 0.0% | 0 | 0 | 0 | 0 | 0.0% | 0 | 1 | 0 | 0 | 2 | 0 | 0 | 1 |
| All PP | 10 | 41 | 24.4% | 16 | 12 | 11 | 23 | 56.1% | 9 | 14 | 2 | 2 | 18 | 6 | 0 | 21 |
| 4v5 SH | 0 | 2 | 0.0% | 0 | 1 | 1 | 2 | 100.0% | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| Other SH | 0 | 0 | n/a | 0 | 0 | 0 | 0 | n/a | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| All SH | 0 | 2 | 0.0% | 0 | 1 | 1 | 2 | 100.0% | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 2 |
| 4v4 | 0 | 6 | 0.0% | 0 | 3 | 0 | 3 | 50.0% | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 4 |
| 3v3 | 0 | 6 | 0.0% | 3 | 2 | 1 | 3 | 50.0% | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| UTA goalie pulled (6v5/6v4/5v5 delayed) | 0 | 5 | 0.0% | 4 | 1 | 2 | 3 | 60.0% | 0 | 2 | 0 | 1 | 7 | 0 | 2 | 0 |
| Opponent goalie pulled (empty net) | 1 | 1 | 100.0% | 0 | 0 | 0 | 0 | 0.0% | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| All strengths | 19 | 148 | 12.8% | 71 | 45 | 29 | 74 | 50.0% | 14 | 79 | 22 | 24 | 61 | 16 | 16 | 98 |

### Utah team totals (all UTA skaters)

| Scenario | G | SOG | SH% | Missed | Slot SOG | Crease SOG | Slot+Crease SOG | Slot+Crease share of SOG | Slot+Crease G | Giveaways | Takeaways | Hits | Blocks (by player) | Pen taken | Pen drawn | FO wins |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5v5 | 73 | 862 | 8.5% | 547 | 191 | 142 | 333 | 38.6% | 50 | 596 | 119 | 972 | 509 | 126 | 119 | 963 |
| 5v4 PP | 31 | 163 | 19.0% | 91 | 43 | 34 | 77 | 47.2% | 18 | 36 | 7 | 12 | 67 | 15 | 2 | 111 |
| Other PP (5v3/4v3) | 0 | 4 | 0.0% | 1 | 1 | 1 | 2 | 50.0% | 0 | 1 | 1 | 0 | 3 | 0 | 0 | 6 |
| All PP | 31 | 167 | 18.6% | 92 | 44 | 35 | 79 | 47.3% | 18 | 37 | 8 | 12 | 70 | 15 | 2 | 117 |
| 4v5 SH | 5 | 32 | 15.6% | 4 | 6 | 3 | 9 | 28.1% | 1 | 25 | 13 | 17 | 8 | 7 | 12 | 114 |
| Other SH | 0 | 1 | 0.0% | 0 | 0 | 0 | 0 | 0.0% | 0 | 1 | 2 | 0 | 0 | 0 | 0 | 3 |
| All SH | 5 | 33 | 15.2% | 4 | 6 | 3 | 9 | 27.3% | 1 | 26 | 15 | 17 | 8 | 7 | 12 | 117 |
| 4v4 | 0 | 19 | 0.0% | 11 | 6 | 1 | 7 | 36.8% | 0 | 5 | 1 | 8 | 5 | 3 | 2 | 24 |
| 3v3 | 4 | 21 | 19.0% | 10 | 7 | 2 | 9 | 42.9% | 3 | 2 | 2 | 5 | 3 | 0 | 1 | 15 |
| UTA goalie pulled (6v5/6v4/5v5 delayed) | 5 | 33 | 15.2% | 16 | 7 | 12 | 19 | 57.6% | 5 | 10 | 0 | 6 | 17 | 5 | 18 | 19 |
| Opponent goalie pulled (empty net) | 4 | 4 | 100.0% | 2 | 0 | 0 | 0 | 0.0% | 0 | 5 | 0 | 3 | 5 | 8 | 0 | 13 |
| All strengths | 122 | 1139 | 10.7% | 682 | 261 | 195 | 456 | 40.0% | 77 | 681 | 145 | 1023 | 617 | 164 | 154 | 1268 |

Zero rows are verified zeros: all 40 ledgers are complete. Keller has no recorded event of any type while UTA was shorthanded.

Team shares: 5v5 goals UTA 73 - Keller 5 (6.8%), Schmaltz 3 (4.1%), combined 8 (11.0%). 5v5 SOG UTA 862 - Keller 56 (6.5%), Schmaltz 31 (3.6%). 5v4 PP goals UTA 31 - Schmaltz 8 (25.8%), Keller 2 (6.5%), combined 10 (32.3%). 5v4 PP SOG UTA 163 - Schmaltz 24 (14.7%), Keller 16 (9.8%).

## Shot-matchup cross-check (mc_get_player_shot_matchup, team LAK, 20262027)

| Player | MC bin | MC SOG | MC G | MC missed | MC blocked attempts | Ledger SOG | Ledger G | Ledger missed |
|---|---|---|---|---|---|---|---|---|
| keller | even | 66 | 5 | 41 | 21 | 66 | 5 | 41 |
| keller | power_play | 17 | 2 | 11 | 16 | 17 | 2 | 11 |
| keller | shorthanded | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| keller | empty_net | 1 | 1 | 0 | 0 | 5 (all pulled-goalie states) | 1 | 2 |
| schmaltz | even | 33 | 3 | 10 | 14 | 33 | 3 | 10 |
| schmaltz | power_play | 24 | 8 | 5 | 2 | 24 | 8 | 5 |
| schmaltz | shorthanded | 2 | 0 | 0 | 0 | 2 | 0 | 0 |
| schmaltz | empty_net | 0 | 0 | 0 | 1 | 1 (all pulled-goalie states) | 0 | 2 |

Note: the shot-matchup `empty_net` bin holds only shots into an empty net (opponent goalie pulled). Keller: 1 SOG/1 G empty-net goal at EDM Oct 15. Extra-attacker shots with UTA's own goalie pulled (Keller 4 SOG; Schmaltz 1 SOG + 2 missed) are in neither even, PP, SH nor empty_net in the shot matchup, but are counted in the season profile shot totals (Keller 66+17+1+4 = 88; Schmaltz 33+24+2+1 = 60). Blocked attempts by the shooter are only available from the shot matchup, by MC bin (even/PP/SH/EN), not split 5v5 vs 4v4/3v3.

## UTA skater ranks (27 UTA skaters with recorded events; ties share rank)

**5v5**

| Player | Pos | G | G rank | SOG | SOG rank |
|---|---|---|---|---|---|
| L. Cooley | C | 8 | 1 | 42 | 10 |
| A. Lee | L | 7 | 2 | 64 | 1 |
| L. Crouse | L | 6 | 3 | 59 | 4 |
| C. Keller | R | 5 | 4 | 56 | 5 |
| D. Guenther | R | 5 | 4 | 49 | 7 |
| D. Simashev | D | 5 | 4 | 46 | 8 |
| A. Peeke | D | 4 | 7 | 37 | 11 |
| J. McBain | C | 4 | 7 | 33 | 13 |
| B. Hayton | C | 3 | 9 | 62 | 2 |
| V. Trocheck | C | 3 | 9 | 51 | 6 |
| N. Schmaltz | C | 3 | 9 | 31 | 15 |

**5v4 PP**

| Player | Pos | G | G rank | SOG | SOG rank |
|---|---|---|---|---|---|
| N. Schmaltz | C | 8 | 1 | 24 | 2 |
| D. Guenther | R | 5 | 2 | 34 | 1 |
| L. Cooley | C | 5 | 2 | 13 | 5 |
| M. Sergachev | D | 3 | 4 | 19 | 3 |
| V. Trocheck | C | 3 | 4 | 12 | 6 |
| C. Keller | R | 2 | 6 | 16 | 4 |
| B. Hayton | C | 2 | 6 | 9 | 7 |
| D. Simashev | D | 2 | 6 | 5 | 11 |
| J. Marino | D | 1 | 9 | 2 | 14 |
| A. Lee | L | 0 | 10 | 7 | 8 |

**4v5 SH**

| Player | Pos | G | G rank | SOG | SOG rank |
|---|---|---|---|---|---|
| V. Trocheck | C | 2 | 1 | 5 | 2 |
| L. Crouse | L | 1 | 2 | 6 | 1 |
| K. Stenlund | C | 1 | 2 | 5 | 2 |
| D. Simashev | D | 1 | 2 | 2 | 5 |
| M. Sergachev | D | 0 | 5 | 3 | 4 |
| N. Schmaltz | C | 0 | 5 | 2 | 5 |
| K. Yamamoto | R | 0 | 5 | 2 | 5 |
| B. Hayton | C | 0 | 5 | 2 | 5 |
| J. McBain | C | 0 | 5 | 2 | 5 |
| N. Schmidt | D | 0 | 5 | 1 | 10 |
| C. Keller | R | 0 | 5 | 0 | 13 |

**All strengths**

| Player | Pos | G | G rank | SOG | SOG rank |
|---|---|---|---|---|---|
| L. Cooley | C | 18 | 1 | 66 | 9 |
| D. Guenther | R | 11 | 2 | 89 | 1 |
| N. Schmaltz | C | 11 | 2 | 60 | 10 |
| V. Trocheck | C | 10 | 4 | 77 | 3 |
| D. Simashev | D | 9 | 5 | 57 | 11 |
| C. Keller | R | 8 | 6 | 88 | 2 |
| A. Lee | L | 7 | 7 | 76 | 4 |
| M. Sergachev | D | 7 | 7 | 75 | 6 |
| L. Crouse | L | 7 | 7 | 72 | 7 |
| B. Hayton | C | 5 | 10 | 76 | 4 |

## Last night: 2026020610, Dec 26, 2026, UTA at LAK, LAK 4, UTA 0

| Player | Scenario | Last night G/SOG | Season G/SOG | Season per GP G | Season per GP SOG | Last night missed | Season missed/GP |
|---|---|---|---|---|---|---|---|
| keller | 5v5 | 0/1 | 5/56 | 0.13 | 1.44 | 2 | 0.97 |
| keller | 5v4 PP | 0/0 | 2/16 | 0.05 | 0.41 | 0 | 0.28 |
| keller | 4v5 SH | 0/0 | 0/0 | 0.00 | 0.00 | 0 | 0.00 |
| keller | 4v4 | 0/0 | 0/4 | 0.00 | 0.10 | 0 | 0.00 |
| keller | 3v3 | 0/0 | 0/6 | 0.00 | 0.15 | 0 | 0.08 |
| keller | UTA goalie pulled | 0/0 | 0/4 | 0.00 | 0.10 | 0 | 0.05 |
| keller | Opp goalie pulled | 0/0 | 1/1 | 0.03 | 0.03 | 0 | 0.00 |
| keller | All | 0/1 | 8/88 | 0.21 | 2.26 | 2 | 1.38 |
| schmaltz | 5v5 | 0/0 | 3/31 | 0.11 | 1.15 | 0 | 0.37 |
| schmaltz | 5v4 PP | 0/0 | 8/24 | 0.30 | 0.89 | 0 | 0.19 |
| schmaltz | 4v5 SH | 0/0 | 0/2 | 0.00 | 0.07 | 0 | 0.00 |
| schmaltz | 4v4 | 0/0 | 0/2 | 0.00 | 0.07 | 0 | 0.00 |
| schmaltz | 3v3 | 0/0 | 0/0 | 0.00 | 0.00 | 0 | 0.00 |
| schmaltz | UTA goalie pulled | 0/0 | 0/1 | 0.00 | 0.04 | 1 | 0.07 |
| schmaltz | Opp goalie pulled | 0/0 | 0/0 | 0.00 | 0.00 | 0 | 0.00 |
| schmaltz | All | 0/0 | 11/60 | 0.41 | 2.22 | 1 | 0.63 |

Last-night events: Keller P1 01:54 blocked a shot (5v5, D zone; Keller as blocker), P1 08:39 missed shot (5v5, point), P2 18:43 missed shot (5v5, slot), P3 19:02 shot on goal (5v5, slot); drew 1 penalty (LAK hooking, P1 01:57). Schmaltz: 4 faceoff wins (all 5v5: P2 01:08, P2 15:22, P3 04:47, P3 04:57), P2 01:35 blocked a shot (5v5), P2 01:40 takeaway (5v5, O zone), P3 14:41 missed shot (UTA goalie pulled, slot). Neither recorded a PP, SH, 4v4 or 3v3 shot event last night.

## Top games (ranked by goals, then SOG, within the listed strength)

**#9 Clayton Keller - 5v5**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020447 | 2026-12-02 | vs WPG | UTA 6-5 W | 2/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/1 | 0/0 | 0/0 | 2/3 | 1 |
| 2026020269 | 2026-11-07 | at OTT | UTA 2-4 L | 1/4 | 0/0 | 0/0 | 0/0 | 0/1 | 0/0 | 0/1 | 0/0 | 1/6 | 3 |
| 2026020402 | 2026-11-27 | at NSH | UTA 6-5 W | 1/3 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 1 |
| 2026020140 | 2026-10-19 | vs PIT | UTA 5-4 W | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 | 1 |
| 2026020013 | 2026-10-01 | vs CHI | UTA 6-0 W | 0/4 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/4 | 3 |
| 2026020229 | 2026-11-01 | at PHI | UTA 3-6 L | 0/4 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/4 | 2 |

**#9 Clayton Keller - 5v4 PP**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020047 | 2026-10-06 | at NJD | UTA 5-3 W | 0/0 | 1/3 | 1/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 1 |
| 2026020117 | 2026-10-15 | at EDM | UTA 4-2 W | 0/2 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 | 2/4 | 1 |
| 2026020056 | 2026-10-08 | at BOS | UTA 1-6 L | 0/1 | 0/3 | 0/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/4 | 1 |
| 2026020236 | 2026-11-03 | at TOR | UTA 3-2 W | 0/2 | 0/3 | 0/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/5 | 2 |
| 2026020435 | 2026-11-30 | vs MTL | UTA 1-0 W | 0/2 | 0/2 | 0/2 | 0/0 | 0/0 | 0/1 | 0/0 | 0/0 | 0/5 | 0 |
| 2026020402 | 2026-11-27 | at NSH | UTA 6-5 W | 1/3 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 1 |

**#9 Clayton Keller - Overall (all strengths)**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020117 | 2026-10-15 | at EDM | UTA 4-2 W | 0/2 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 | 2/4 | 1 |
| 2026020447 | 2026-12-02 | vs WPG | UTA 6-5 W | 2/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/1 | 0/0 | 0/0 | 2/3 | 1 |
| 2026020269 | 2026-11-07 | at OTT | UTA 2-4 L | 1/4 | 0/0 | 0/0 | 0/0 | 0/1 | 0/0 | 0/1 | 0/0 | 1/6 | 3 |
| 2026020402 | 2026-11-27 | at NSH | UTA 6-5 W | 1/3 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 1 |
| 2026020047 | 2026-10-06 | at NJD | UTA 5-3 W | 0/0 | 1/3 | 1/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 1 |
| 2026020140 | 2026-10-19 | vs PIT | UTA 5-4 W | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/1 | 1 |

**#8 Nick Schmaltz - 5v5**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020027 | 2026-10-03 | at CBJ | UTA 4-1 W | 1/3 | 1/4 | 1/4 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 2/8 | 5 |
| 2026020545 | 2026-12-15 | vs NYI | UTA 2-3 OTL | 1/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 2 |
| 2026020013 | 2026-10-01 | vs CHI | UTA 6-0 W | 1/1 | 0/0 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 1/2 | 2 |
| 2026020074 | 2026-10-10 | at BUF | UTA 4-1 W | 0/3 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 4 |
| 2026020056 | 2026-10-08 | at BOS | UTA 1-6 L | 0/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/3 | 0 |
| 2026020205 | 2026-10-29 | at PIT | UTA 4-3 W | 0/3 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 0/3 | 2 |

**#8 Nick Schmaltz - 5v4 PP**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020027 | 2026-10-03 | at CBJ | UTA 4-1 W | 1/3 | 1/4 | 1/4 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 2/8 | 5 |
| 2026020047 | 2026-10-06 | at NJD | UTA 5-3 W | 0/2 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 2 |
| 2026020236 | 2026-11-03 | at TOR | UTA 3-2 W | 0/1 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 3 |
| 2026020251 | 2026-11-05 | at MTL | UTA 4-5 OTL | 0/1 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 2 |
| 2026020507 | 2026-12-10 | vs STL | UTA 3-1 W | 0/1 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 3 |
| 2026020036 | 2026-10-04 | at NYR | UTA 2-4 L | 0/1 | 1/1 | 1/1 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 1/3 | 3 |

**#8 Nick Schmaltz - Overall (all strengths)**

| Game | 5v5 G/SOG | 5v4 PP G/SOG | All PP G/SOG | SH G/SOG | 4v4 | 3v3 | UTA EN pulled | Opp EN | All G/SOG | Slot+Crease SOG |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026020027 | 2026-10-03 | at CBJ | UTA 4-1 W | 1/3 | 1/4 | 1/4 | 0/1 | 0/0 | 0/0 | 0/0 | 0/0 | 2/8 | 5 |
| 2026020047 | 2026-10-06 | at NJD | UTA 5-3 W | 0/2 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 2 |
| 2026020074 | 2026-10-10 | at BUF | UTA 4-1 W | 0/3 | 1/1 | 1/1 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/4 | 4 |
| 2026020036 | 2026-10-04 | at NYR | UTA 2-4 L | 0/1 | 1/1 | 1/1 | 0/0 | 0/1 | 0/0 | 0/0 | 0/0 | 1/3 | 3 |
| 2026020236 | 2026-11-03 | at TOR | UTA 3-2 W | 0/1 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 3 |
| 2026020251 | 2026-11-05 | at MTL | UTA 4-5 OTL | 0/1 | 1/2 | 1/2 | 0/0 | 0/0 | 0/0 | 0/0 | 0/0 | 1/3 | 2 |

**Combined #8 + #9**

- 5v5: 2026020447 2026-12-02 vs WPG UTA 6-5 W (2G/2SOG); 2026020013 2026-10-01 vs CHI UTA 6-0 W (1G/5SOG); 2026020027 2026-10-03 at CBJ UTA 4-1 W (1G/5SOG); 2026020269 2026-11-07 at OTT UTA 2-4 L (1G/4SOG)
- all_PP: 2026020047 2026-10-06 at NJD UTA 5-3 W (2G/5SOG); 2026020236 2026-11-03 at TOR UTA 3-2 W (1G/5SOG); 2026020027 2026-10-03 at CBJ UTA 4-1 W (1G/4SOG); 2026020036 2026-10-04 at NYR UTA 2-4 L (1G/2SOG)
- ALL: 2026020027 2026-10-03 at CBJ UTA 4-1 W (2G/10SOG); 2026020047 2026-10-06 at NJD UTA 5-3 W (2G/7SOG); 2026020117 2026-10-15 at EDM UTA 4-2 W (2G/5SOG); 2026020140 2026-10-19 vs PIT UTA 5-4 W (2G/3SOG)

## Shorthanded

Keller: no recorded event of any type while UTA was shorthanded in 2026-27. Schmaltz: 2 SOG at 4v5 (Oct 1 vs CHI, crease; Oct 3 at CBJ, slot), 0 G, 1 giveaway, 2 faceoff wins. Ice time by strength is not available, so PK deployment cannot be measured directly.

## Capability gaps

- Assists and points by strength: event ledger has no assist fields; profiles give season assists only.
- TOI by strength (and total TOI): profile toi_seconds is null; game box-score TOI is game-level only and absent for 2026020588 and 2026020610.
- On-ice GF/GA, on-ice shot shares, +/- by strength: not available; events do not list players on ice.
- Faceoff losses per player: only the winning player is recorded on faceoff events.
- Blocked shot attempts by shooter: not attributable in the event ledger (player_id is the blocker); available only via shot matchup by MC bin.
- Shot matchup has no separate 5v5 / 4v4 / 3v3 bins (all under even) and its empty_net bin excludes extra-attacker shots with own goalie pulled.
- Per-game player participation for 2026020588 and 2026020610: box score has no dressed list; participation inferred from recorded events (both players recorded events in both games).
