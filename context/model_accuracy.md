# SIGNAL model accuracy (data through 2026-12-02, 245 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.87 | 11.28 | 9.53 | 64.9 |
| Book closing line | 14.18 | 10.66 | 9.08 | 66.9 |
| League average | 15.46 | 12.38 | 10.03 | - |
| Old own-median line | 16.31 | 12.54 | 10.36 | - |

SIGNAL vs the book when they disagree by 3+: totals 52-65, spreads 56-63.

## Situations that move player output (% vs own average)
- **b2b**: scoring +8.0% (n=468), rebounding +5.4% (n=367), assists +1.4% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +3.3% (n=670), rebounding +3.5% (n=541), assists +2.3% (n=267), minutes +3.0% (n=670)
- **to_bench**: scoring +2.8% (n=71), rebounding +9.1% (n=57), minutes -3.1% (n=71)
- **big_dog**: scoring +3.5% (n=243), rebounding +3.6% (n=214), minutes +2.6% (n=243), assists +0.5% (n=103)
- **teammate_out**: scoring +11.6% (n=979), rebounding +6.3% (n=751), assists +12.9% (n=336), minutes +7.9% (n=979)
- **new_starter**: scoring +8.2% (n=155), rebounding +11.0% (n=112), minutes +12.2% (n=155)
- **big_fav**: scoring +7.1% (n=257), rebounding +5.6% (n=234), assists +4.7% (n=154), minutes +2.3% (n=257)

## Matchup signals that tested real
- PTS: pts, pace, pitp, fta
- REB: reb
- OREB: oreb
- DREB: dreb
- AST: ast
- 3PM: fg3a
- STL: stl
- TOV: tov
- FGM: fgm, pace
- FTM: fta
- PF: pf
- PRA: pts, pace
- PR: pts, pace, reb
- PA: pts, pace, ast
- RA: reb, ast
- S+B: stl
- BLK: blk
- 3PA: fg3a
- FGA: fga, pace
- FTA: fta

Grade bands: A+ 70%, A 65%, B 60%, C 55%, D 52%, F below. Break-even at -110 is 52.4%.
