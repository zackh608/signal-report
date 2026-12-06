# SIGNAL model accuracy (data through 2026-12-05, 252 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.96 | 11.17 | 9.52 | 65.5 |
| Book closing line | 14.29 | 10.58 | 9.08 | 67.1 |
| League average | 15.48 | 12.32 | 10.03 | - |
| Old own-median line | 16.39 | 12.42 | 10.36 | - |

SIGNAL vs the book when they disagree by 3+: totals 54-67, spreads 57-64.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.8% (n=468), rebounding +4.9% (n=367), assists +0.8% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +2.9% (n=684), rebounding +3.1% (n=552), assists +2.1% (n=274), minutes +3.1% (n=684)
- **to_bench**: scoring +2.4% (n=72), rebounding +8.9% (n=58), minutes -2.9% (n=72)
- **big_dog**: scoring +3.6% (n=252), rebounding +3.0% (n=223), minutes +3.0% (n=252), assists +0.2% (n=107)
- **teammate_out**: scoring +10.8% (n=1037), rebounding +6.4% (n=798), assists +11.1% (n=357), minutes +7.8% (n=1037)
- **new_starter**: scoring +7.8% (n=156), rebounding +10.6% (n=112), minutes +12.1% (n=156)
- **big_fav**: scoring +7.1% (n=269), rebounding +5.5% (n=245), assists +4.6% (n=162), minutes +2.5% (n=269)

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
