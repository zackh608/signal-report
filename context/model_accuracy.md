# SIGNAL model accuracy (data through 2026-12-07, 258 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.91 | 11.26 | 9.5 | 65.5 |
| Book closing line | 14.29 | 10.65 | 9.09 | 67.4 |
| League average | 15.43 | 12.41 | 10.01 | - |
| Old own-median line | 16.36 | 12.54 | 10.36 | - |

SIGNAL vs the book when they disagree by 3+: totals 56-68, spreads 57-65.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.7% (n=468), rebounding +4.5% (n=367), assists +1.2% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +2.8% (n=684), rebounding +2.6% (n=552), assists +2.4% (n=274), minutes +3.2% (n=684)
- **to_bench**: scoring +2.2% (n=75), rebounding +7.6% (n=61), minutes -3.3% (n=75)
- **big_dog**: scoring +4.0% (n=256), rebounding +2.5% (n=227), minutes +3.2% (n=256), assists +1.1% (n=110)
- **teammate_out**: scoring +10.2% (n=1075), rebounding +5.4% (n=825), assists +11.3% (n=370), minutes +7.4% (n=1075)
- **new_starter**: scoring +7.5% (n=162), rebounding +10.6% (n=115), minutes +12.5% (n=162)
- **big_fav**: scoring +6.7% (n=275), rebounding +4.9% (n=250), assists +5.1% (n=166), minutes +2.3% (n=275)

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
