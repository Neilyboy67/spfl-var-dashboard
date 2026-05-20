# SPFL VAR & KMI — Interactive Dashboard

Every panel-reviewed Key Match Incident (KMI) from the **2024/25** and **2025/26** Scottish Premiership / League Cup / Scottish Cup seasons, with cross-referenced match metadata, referee assignments, and final standings.

**Live dashboard:** https://neilyboy67.github.io/spfl-var-dashboard/

## What's in the dashboard

- **Headline numbers** per season (panel-reviewed KMIs, VAR-intervention rate, on-field correctness, PDFs published)
- **753 incidents** — every panel-reviewed KMI from 73 weekly SFA PDFs (35 in 2024/25, 38 in 2025/26 through May 2026)
- **322 unique matches** cross-referenced to football-data.co.uk (date, score, referee, cards)
- **24 referees**, **36 club-season** rows, **final standings** joined to per-club VAR exposure
- Filters: Season · Club · Referee · VAR Y/N · On-field correct/incorrect · Incident type · Free-text search
- Quick filters: On-field incorrect · VAR overturned · Split-vote (panel disagreed) · Penalty · Red card · Goal / offside
- 6 live charts — click bars/slices to drill in
- Per-incident **modal** with full panel notes + a direct link to the source SFA panel PDF
- 7 sortable tables — Incidents · Matches · Clubs · Referees · Standings + VAR · Categories · Sources (PDFs)

## Data sources

| Source | Used for |
|---|---|
| [Scottish FA — KMI Panel Outcomes](https://www.scottishfa.co.uk/scottish-fa/referees/key-match-incident-review-panel-outcomes/) | Every panel-reviewed incident, votes, panel notes |
| [football-data.co.uk](https://www.football-data.co.uk/scotlandm.php) | Premiership match dates, scores, match referees, cards |
| Wikipedia | 2024/25 and 2025/26 final standings |

## Caveats

- The panel only reviews a **selected subset** of contested calls — silent VAR checks are not in this dataset. The on-field-correctness % here is the panel-reviewed rate, not the all-decisions rate (the SFA reports the latter at &gt;97% with VAR).
- League Cup and Scottish Cup incidents have KMI data but no match metadata (football-data feeds are Premiership-only) — those rows show blank Date / Score / Referee.
- Category labels in the dashboard are derived from incident text by keyword. The SFA's own labels (Penalty foul/challenge, Penalty handball, Red card, Offside, Goal validity, etc.) are preserved in the **Categories** tab.

## Re-generating the dashboard

The dashboard is a single self-contained HTML file. Source repo lives at `personal/spfl-var/` in the author's working tree.

```bash
python3 generate_dashboard.py
# writes output/dashboard.html
```

The generator reads from these CSVs in `output/`:
`kmi_incidents_enriched.csv`, `agg_clubs.csv`, `agg_referees.csv`, `match_var_summary.csv`, `var_vs_standings.csv`, `agg_summary.csv`, `agg_intervention_type.csv`.

## License

Data belongs to the Scottish FA, football-data.co.uk, and Wikipedia respectively. This dashboard is an unofficial visualization — not affiliated with the SFA or SPFL.
