# Methodology

Shared definitions used across Mammoth Central inquiries. Each inquiry README and audit file states any inquiry-specific scope, and those notes take precedence for that inquiry.

## Source and provenance

- Figures come from Mammoth Central's data layer, which is built from NHL official play-by-play, box scores, and shift charts.
- Where Mammoth Central responses record them, the audit files keep the query arguments, `as_of` / freshness timestamps, coverage status, and `computation_version` (for example `dig-computation-v1`).
- Snapshot tokens that appear in event ledgers identify a data snapshot for consistency checks. They are not credentials.
- Internal working paths are redacted from published audit files. Nothing else in the audit files is changed.

## Strength states

- **5v5** means five skaters per side with both goalies in net. It excludes 4v4, 3v3, power play, shorthanded, and empty-net or pulled-goalie states unless an inquiry says otherwise.
- **All even strength** means 5v5 + 4v4 + 3v3, excluding power play, shorthanded, empty-net, and shootout.
- Strength is decoded from the play-by-play situation code and oriented by which team is home or away.
- Shootouts are excluded from skater stats.

## Shot locations: slot + crease

Slot + crease uses the Mammoth Central location bins, normalized to the attacking direction:

- **Crease:** x >= 80 and |y| <= 8
- **Slot:** x >= 69 and |y| <= 22

**Slot + crease share of SOG** = (slot SOG + crease SOG) / SOG. SOG = shots on goal + goals. SH% = goals / SOG.

## Opponent strength and tiers

- **Points %** = PTS / (2 × GP). **Win %** = W / GP, which does not credit overtime or shootout losses.
- Opponent records are taken from completed regular-season results for the opponent's season.
- **Opponent strength on a player's points** is the average of the opponents' season Points % (or Win %), weighted by the player's points in those games. **Schedule average** is game-weighted across the team's games.
- **.500+ / sub-.500** splits opponents at Points % .500 unless the inquiry says Win %.
- **Top 8 / Middle 16 / Bottom 8** tiers follow season-specific standings order by Points %.
- Some inquiries use the deployed opponent-tier tool (`mc_get_player_opponent_tier_splits`), which can differ slightly from an earlier game-log computation. Where that happens, the inquiry audit records both and explains the difference.

## Thresholds

Minimum games, TOI, or shot thresholds are stated per inquiry when they apply. Cohort membership (for example a named peer cohort) is stated on the card and in the audit; a cohort is not a full NHL leaderboard unless the inquiry says so.

## Unknown is not zero

A missing, null, or unavailable value is reported as unknown or unavailable, not as zero. A zero is reported only when the underlying records are complete and show none. Capability gaps (for example assists by strength, or TOI by strength, when not published) are listed in the inquiry's coverage notes.

## Descriptive only

These analyses describe what the recorded data shows. They do not support causal claims and are not predictions.

## Independence

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.
