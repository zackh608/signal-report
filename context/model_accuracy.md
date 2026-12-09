# SIGNAL model accuracy (data through 2026-12-08, 259 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.89 | 11.26 | 9.49 | 65.6 |
| Book closing line | 14.27 | 10.64 | 9.07 | 67.6 |
| League average | 15.44 | 12.42 | 10.0 | - |
| Old own-median line | 16.35 | 12.57 | 10.35 | - |

SIGNAL vs the book when they disagree by 3+: totals 56-68, spreads 57-65.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.6% (n=468), rebounding +4.1% (n=367), assists +1.4% (n=188), minutes +4.7% (n=468)
- **three_in_four**: scoring +2.7% (n=684), rebounding +2.3% (n=552), assists +2.7% (n=274), minutes +3.0% (n=684)
- **to_bench**: scoring +2.1% (n=75), rebounding +7.3% (n=61), minutes -3.5% (n=75)
- **big_dog**: scoring +4.0% (n=256), rebounding +2.2% (n=227), minutes +3.0% (n=256), assists +1.3% (n=110)
- **teammate_out**: scoring +10.1% (n=1068), rebounding +4.9% (n=820), assists +11.5% (n=368), minutes +7.1% (n=1068)
- **new_starter**: scoring +7.4% (n=162), rebounding +10.3% (n=115), minutes +12.3% (n=162)
- **big_fav**: scoring +6.6% (n=275), rebounding +4.6% (n=250), assists +5.4% (n=166), minutes +2.1% (n=275)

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
