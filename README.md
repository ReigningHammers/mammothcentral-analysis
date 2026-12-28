# Mammoth Central — Analysis & Cards

Verified NHL analytics inquiries from [Mammoth Central](https://mammothcentral.com): the question asked, the bottom line, the social cards, any executive brief, and the audit trail behind the numbers.

Each inquiry lives in its own dated folder under [`inquiries/`](inquiries/) and carries:

- `README.md` — the question, the bottom line, inline card previews, data snapshot and provenance, coverage and omissions, and the independence disclaimer.
- `cards/` — the numbered social cards (PNG + SVG).
- `report/` — the executive brief (PDF), when one was produced.
- `audit/` — the verified JSON/markdown audit trail, with raw Mammoth Central responses under `audit/raw/` where they were kept.

Videos (MP4) are not stored in git.

## AI & Machine-Readable Index

- [llms.txt](llms.txt) — LLM discovery index with canonical links, inquiry takeaways, and citation rules.
- [AI_OVERVIEW.md](AI_OVERVIEW.md) — analytical framework, data-integrity principles, club identity, and how to verify a published number.
- [CATALOG.md](CATALOG.md) — structured catalog of the four published inquiries.
- [GLOSSARY.md](GLOSSARY.md) — strength states, shot locations, rates, opponent-strength splits, and coverage terms.

## Index

| Date | Inquiry | Key Question | Cards | PDF | Audit | Snapshot Date |
|---|---|---|---|---|---|---|
| 2026-12-27 | [Keller vs Schmaltz](inquiries/2026-12-27-keller-vs-schmaltz/) | Are #8 Nick Schmaltz and #9 Clayton Keller weak at 5v5 and strong at 5v4? | [36](<inquiries/2026-12-27-keller-vs-schmaltz/cards/Mammoth Central - 36-Keller-and-Schmaltz-Strength-Splits - Final.png>) | — | [audit](inquiries/2026-12-27-keller-vs-schmaltz/audit/) | 40 UTA GP through Dec 26, 2026 |
| 2026-12-27 | [Auston Matthews 2-Yr Analysis](inquiries/2026-12-27-auston-matthews-2yr/) | Has Auston Matthews been a top-10 NHL player over the last two seasons? | [37](<inquiries/2026-12-27-auston-matthews-2yr/cards/Mammoth Central - 37-Matthews-Two-Season-Top-10-Check - Final.png>), [38](<inquiries/2026-12-27-auston-matthews-2yr/cards/Mammoth Central - 38-What-Do-The-Numbers-Tell-Us-Matthews - Final.png>) | — | [audit](inquiries/2026-12-27-auston-matthews-2yr/audit/) | 2026-27 through Dec 27, 2026 |
| 2026-12-27 | [Keller 5v5 Opponent Strength](inquiries/2026-12-27-keller-5v5-opponent-strength/) | Does Clayton Keller score his 5v5 points against good teams? | [39](<inquiries/2026-12-27-keller-5v5-opponent-strength/cards/Mammoth Central - 39-Keller-5v5-Opponent-Strength-Headline - Final.png>), [40](<inquiries/2026-12-27-keller-5v5-opponent-strength/cards/Mammoth Central - 40-Keller-5v5-Tier-Split-Top8-Mid16-Bot8 - Final.png>), [41](<inquiries/2026-12-27-keller-5v5-opponent-strength/cards/Mammoth Central - 41-Keller-PointsPct-vs-WinPct-And-ES - Final.png>) | [Executive brief](<inquiries/2026-12-27-keller-5v5-opponent-strength/report/Mammoth Central - Clayton Keller 5v5 Opponent Strength Report (2025-27).pdf>) | [audit](inquiries/2026-12-27-keller-5v5-opponent-strength/audit/) | 2025-27 through Dec 27, 2026 |
| 2026-12-27 | [Keller vs Top 10 NHL RWs](inquiries/2026-12-27-keller-vs-top-10-rws/) | How does Clayton Keller compare with the NHL's top right wingers, overall and by opponent strength? | [42](<inquiries/2026-12-27-keller-vs-top-10-rws/cards/Mammoth Central - 42-Keller-vs-Top10-RW-Scoring - Final.png>), [43](<inquiries/2026-12-27-keller-vs-top-10-rws/cards/Mammoth Central - 43-Keller-vs-Top10-RW-5v5-Tiers - Final.png>), [44](<inquiries/2026-12-27-keller-vs-top-10-rws/cards/Mammoth Central - 44-Keller-vs-Top10-RW-Opp-Strength - Final.png>) | — | [audit](inquiries/2026-12-27-keller-vs-top-10-rws/audit/) | 2025-27 through Dec 27, 2026 |

## How to review or challenge the numbers

1. Open the inquiry README and follow its links to the cards, report, and audit files.
2. Check the definitions in [METHODOLOGY.md](METHODOLOGY.md) (5v5, slot + crease, opponent tiers, thresholds, "unknown is not zero").
3. Recompute from the audit files: the derived JSON/markdown plus the raw Mammoth Central responses they were built from, including query arguments, `as_of` timestamps, and `computation_version` where the source recorded them.
4. If a number looks wrong, or a definition is unclear, [open a Data / Methodology Challenge](https://github.com/ReigningHammers/mammothcentral-analysis/issues/new?template=data-challenge.md) and name the inquiry, the card or file, and the figure in question.

Corrections are recorded in the inquiry folder rather than silently overwritten.

## Shared files

- [METHODOLOGY.md](METHODOLOGY.md) — shared definitions and provenance.
- [llms.txt](llms.txt), [AI_OVERVIEW.md](AI_OVERVIEW.md), [CATALOG.md](CATALOG.md), [GLOSSARY.md](GLOSSARY.md) — AI and machine-readable index.
- [templates/inquiry-README.md](templates/inquiry-README.md) — template for new inquiries.
- [.github/ISSUE_TEMPLATE/data-challenge.md](.github/ISSUE_TEMPLATE/data-challenge.md) — challenge template.
- [LICENSE](LICENSE) — CC BY 4.0.

## License and attribution

The analysis, cards, and audit files in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). When you share or adapt them, credit **Mammoth Central (https://mammothcentral.com)** and note any changes.

Underlying NHL game data belongs to its rights holders; the license covers Mammoth Central's analysis and presentation.

## Independence

Mammoth Central is an independent fan site. It is not affiliated with, endorsed by, or sponsored by the NHL or the Utah Mammoth. AI-generated intelligence powered by Mammoth Central.
