# SIGNAL model accuracy (data through 2026-12-04, 250 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.89 | 11.14 | 9.5 | 65.6 |
| Book closing line | 14.22 | 10.56 | 9.06 | 67.2 |
| League average | 15.44 | 12.29 | 10.01 | - |
| Old own-median line | 16.32 | 12.41 | 10.32 | - |

SIGNAL vs the book when they disagree by 3+: totals 53-66, spreads 57-63.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.8% (n=468), rebounding +5.0% (n=367), assists +1.0% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +3.0% (n=684), rebounding +3.2% (n=552), assists +2.2% (n=274), minutes +3.1% (n=684)
- **to_bench**: scoring +2.6% (n=71), rebounding +8.7% (n=57), minutes -3.1% (n=71)
- **big_dog**: scoring +3.7% (n=252), rebounding +3.1% (n=223), minutes +3.1% (n=252), assists +0.3% (n=107)
- **teammate_out**: scoring +11.0% (n=1016), rebounding +6.2% (n=781), assists +11.6% (n=349), minutes +7.8% (n=1016)
- **new_starter**: scoring +7.9% (n=156), rebounding +10.6% (n=112), minutes +12.1% (n=156)
- **big_fav**: scoring +7.1% (n=269), rebounding +5.6% (n=245), assists +4.7% (n=162), minutes +2.5% (n=269)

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
