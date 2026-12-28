# Mammoth Central — AI Overview

This file is the machine-readable overview of the Mammoth Central analysis archive. Definitions in [METHODOLOGY.md](METHODOLOGY.md) take precedence for shared terms. Each inquiry README and audit file states any inquiry-specific scope, and those notes take precedence for that inquiry.

## What this archive is

Mammoth Central ([https://mammothcentral.com](https://mammothcentral.com)) is an independent NHL hockey analytics platform. This repository publishes verified inquiries: the question asked, the bottom line, the social cards, any executive brief, and the audit trail behind the numbers.

Each inquiry lives in its own dated folder under [`inquiries/`](inquiries/) and carries:

- `README.md` — the question, the bottom line, inline card previews, data snapshot and provenance, coverage and omissions, and the independence disclaimer.
- `cards/` — the numbered social cards (PNG + SVG).
- `report/` — the executive brief (PDF), when one was produced.
- `audit/` — the verified JSON/markdown audit trail, with raw Mammoth Central responses under `audit/raw/` where they were kept.

Videos (MP4) are not stored in git.

The four inquiries currently published are dated 2026-12-27. Their catalog entries are in [CATALOG.md](CATALOG.md). Metric and entity terms are in [GLOSSARY.md](GLOSSARY.md).

## Source and provenance

- Figures come from Mammoth Central's data layer, which is built from NHL official play-by-play, box scores, and shift charts.
- Where Mammoth Central responses record them, the audit files keep the query arguments, `as_of` / freshness timestamps, coverage status, and `computation_version` (for example `dig-computation-v1`).
- Snapshot tokens that appear in event ledgers identify a data snapshot for consistency checks. They are not credentials.
- Internal working paths are redacted from published audit files. Nothing else in the audit files is changed.

Inquiry READMEs name the public query surfaces used for that inquiry (for example player profiles, shot matchups, games batches, team games, team rosters, and opponent-tier splits). Recompute from the audit files rather than from a secondary summary.

## Data-integrity principles

### Unknown is not zero

A missing, null, or unavailable value is reported as unknown or unavailable. A zero is reported only when the underlying records are complete and show none. Capability gaps (for example assists by strength, or TOI by strength, when not published) are listed in the inquiry's coverage notes.

Published examples of this rule:

- Keller vs Schmaltz: assists and points by strength are unavailable because the event ledger has no assist fields; profiles give season assists only. TOI by strength and total TOI are not available (profile `toi_seconds` is null). Zero rows in that inquiry are verified zeros because all 40 ledgers are complete.
- Keller vs Top 10 NHL RWs: `mc_get_player_profile` returned `season_statistics_not_in_catalog` for 2025-26 for Patrick Kane, Vladimir Tarasenko, and Eeli Tolvanen. Their 2025-26 points are unavailable and were not filled from outside sources.

### Thresholds and cohorts

Minimum games, TOI, or shot thresholds are stated per inquiry when they apply. Cohort membership (for example a named peer cohort) is stated on the card and in the audit. A cohort is a named comparison set. A full NHL leaderboard is claimed only when the inquiry says so.

Published examples:

- Auston Matthews 2-Yr Analysis: "Matthews plus 24 resolved peer stars, not a full NHL skater leaderboard." No defensive or all-around rank is claimed.
- Keller vs Top 10 NHL RWs: the comparison group is the top 10 plus #11 Beckett Sennecke (10 peers). Seth Jarvis is outside this comparison.

### Coverage and omissions

Each inquiry README lists coverage and omissions: unavailable fields, excluded games, catalog gaps, and files not stored in git. Coverage status recorded in audit responses includes `complete` and `partial`. Unavailable season rows stay unavailable.

### Observed and derived

Observed values are counts and records taken from official play-by-play, box scores, shift charts, profiles, and completed-game results (goals, assists, points, SOG, games played, wins, standings points). Derived values are computed from those records (P/GP, SH%, slot + crease share of SOG, Points %, Win %, point-weighted opponent strength, tier splits).

Where a deployed tool and an earlier game-log computation differ, the inquiry audit records both and explains the difference. See the Keller `.500` split reconciliation in [CATALOG.md](CATALOG.md).

### Descriptive only

These analyses describe what the recorded data shows. They do not support causal claims and are not predictions. Cards and inquiry READMEs repeat that limit where it applies.

## Canonical club identity

Published Mammoth Central identity notes for the current Utah club state:

- Current club is Utah Mammoth (`UTA`).
- The 2024-25 Utah Hockey Club is a distinct season identity.
- Arizona Coyotes (`ARI`) is the inactive predecessor. Published lineage notes record franchise identifier `franchise:uta-ari`.
- Franchise lineage is not the current club.

Inquiry scope follows those identities:

- Keller vs Schmaltz uses 40 completed 2026-27 UTA regular-season games, 2026020013 (Oct 1) through 2026020610 (Dec 26, LAK 4, UTA 0).
- Keller 5v5 Opponent Strength and Keller vs Top 10 NHL RWs cover the Utah Mammoth era, 2025-26 and 2026-27 regular seasons, through Dec 27, 2026. The 2024-25 Utah Hockey Club season is not included.

Do not treat Arizona Coyotes, Utah Hockey Club, and Utah Mammoth as interchangeable labels for the same season sample.

## How the archive is organized

| Path | Role |
|---|---|
| [README.md](README.md) | Human index of inquiries |
| [llms.txt](llms.txt) | LLM discovery index |
| [AI_OVERVIEW.md](AI_OVERVIEW.md) | This overview |
| [CATALOG.md](CATALOG.md) | Inquiry catalog with verified findings |
| [GLOSSARY.md](GLOSSARY.md) | Metric and entity glossary |
| [METHODOLOGY.md](METHODOLOGY.md) | Shared definitions and provenance |
| [LICENSE](LICENSE) | CC BY 4.0 |
| [`inquiries/`](inquiries/) | One dated folder per inquiry |
| [`templates/inquiry-README.md`](templates/inquiry-README.md) | Inquiry README template |
| [`.github/ISSUE_TEMPLATE/data-challenge.md`](.github/ISSUE_TEMPLATE/data-challenge.md) | Challenge template |

## How to verify or challenge a published number

1. Open the inquiry README and follow its links to the cards, report, and audit files.
2. Check the definitions in [METHODOLOGY.md](METHODOLOGY.md) (5v5, slot + crease, opponent tiers, thresholds, "unknown is not zero").
3. Recompute from the audit files: the derived JSON/markdown plus the raw Mammoth Central responses they were built from, including query arguments, `as_of` timestamps, and `computation_version` where the source recorded them.
4. If a number looks wrong, or a definition is unclear, [open a Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md) and name the inquiry, the card or file, and the figure in question. The issue form is [`.github/ISSUE_TEMPLATE/data-challenge.md`](.github/ISSUE_TEMPLATE/data-challenge.md).

Corrections are recorded in the inquiry folder rather than silently overwritten.

When two published statements differ, keep both and read the inquiry's Coverage & Omissions. Two documented cases:

- Matthews peer count: the benchmark summary counts 22 cohort peers strictly ahead of Matthews in 2025-26 + 2026-27 points. Card 38 counts 23 verified skaters ahead, including Matthew Schaefer (95 P). Reviewers should treat this as a cohort-membership difference to confirm.
- Keller `.500` split: Keller 5v5 Opponent Strength reports 0.559 P/GP against .500+ opponents and 0.464 P/GP against sub-.500 opponents. The later Keller vs Top 10 NHL RWs inquiry uses the deployed opponent-tier tool, which reports Keller's .500+ split as 51 P in 92 GP (0.554) and sub-.500 as 14 P in 29 GP (0.483). That inquiry's audit explains the difference, which is entirely in 2026-27. Top 8 / Middle 16 / Bottom 8 match exactly.

## Citation

Credit **Mammoth Central (https://mammothcentral.com)** and note any changes. The analysis, cards, and audit files are licensed under [CC BY 4.0](LICENSE). Underlying NHL game data belongs to its rights holders; the license covers Mammoth Central's analysis and presentation.

## Independence

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.
