# SIGNAL model accuracy (data through 2026-12-06, 254 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.92 | 11.19 | 9.5 | 65.7 |
| Book closing line | 14.29 | 10.59 | 9.08 | 67.3 |
| League average | 15.46 | 12.36 | 10.02 | - |
| Old own-median line | 16.37 | 12.46 | 10.34 | - |

SIGNAL vs the book when they disagree by 3+: totals 55-67, spreads 57-64.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.8% (n=468), rebounding +4.9% (n=367), assists +0.9% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +3.0% (n=684), rebounding +3.1% (n=552), assists +2.2% (n=274), minutes +3.1% (n=684)
- **to_bench**: scoring +2.2% (n=73), rebounding +8.2% (n=59), minutes -3.1% (n=73)
- **big_dog**: scoring +4.2% (n=256), rebounding +3.0% (n=227), minutes +3.1% (n=256), assists +0.9% (n=110)
- **teammate_out**: scoring +10.9% (n=1036), rebounding +6.2% (n=799), assists +11.2% (n=358), minutes +7.7% (n=1036)
- **new_starter**: scoring +7.8% (n=160), rebounding +11.1% (n=115), minutes +12.5% (n=160)
- **big_fav**: scoring +6.9% (n=275), rebounding +5.4% (n=250), assists +4.9% (n=166), minutes +2.2% (n=275)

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
