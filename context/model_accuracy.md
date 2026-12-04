# SIGNAL model accuracy (data through 2026-12-03, 248 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.83 | 11.2 | 9.48 | 65.3 |
| Book closing line | 14.14 | 10.59 | 9.03 | 67.3 |
| League average | 15.38 | 12.33 | 10.0 | - |
| Old own-median line | 16.3 | 12.47 | 10.32 | - |

SIGNAL vs the book when they disagree by 3+: totals 52-66, spreads 57-63.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.8% (n=468), rebounding +5.0% (n=367), assists +0.9% (n=188), minutes +4.9% (n=468)
- **three_in_four**: scoring +3.1% (n=670), rebounding +3.2% (n=541), assists +1.9% (n=267), minutes +3.0% (n=670)
- **to_bench**: scoring +2.7% (n=71), rebounding +8.7% (n=57), minutes -3.2% (n=71)
- **big_dog**: scoring +3.4% (n=248), rebounding +3.0% (n=219), minutes +2.9% (n=248), assists -0.7% (n=105)
- **teammate_out**: scoring +11.1% (n=1003), rebounding +6.2% (n=772), assists +11.5% (n=343), minutes +7.7% (n=1003)
- **new_starter**: scoring +8.1% (n=155), rebounding +10.6% (n=112), minutes +12.2% (n=155)
- **big_fav**: scoring +6.9% (n=263), rebounding +5.9% (n=239), assists +4.3% (n=157), minutes +2.3% (n=263)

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
