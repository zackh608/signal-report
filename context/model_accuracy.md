# SIGNAL model accuracy (data through 2026-11-30, 226 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.92 | 11.41 | 9.56 | 66.4 |
| Book closing line | 14.13 | 10.74 | 9.05 | 68.6 |
| League average | 15.45 | 12.71 | 10.12 | - |
| Old own-median line | 16.46 | 12.82 | 10.48 | - |

SIGNAL vs the book when they disagree by 3+: totals 46-61, spreads 53-58.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.1% (n=396), rebounding +4.1% (n=313), assists -0.6% (n=158), minutes +4.5% (n=396)
- **three_in_four**: scoring +3.2% (n=596), rebounding +4.2% (n=481), assists +1.9% (n=238), minutes +3.0% (n=596)
- **to_bench**: scoring +2.5% (n=64), rebounding +12.9% (n=50), minutes -3.9% (n=64)
- **big_dog**: scoring +3.5% (n=227), rebounding +2.8% (n=201), minutes +2.8% (n=227), assists +0.1% (n=97)
- **teammate_out**: scoring +12.2% (n=857), rebounding +6.7% (n=657), assists +13.0% (n=293), minutes +8.3% (n=857)
- **new_starter**: scoring +11.1% (n=139), rebounding +15.6% (n=98), minutes +13.8% (n=139)
- **big_fav**: scoring +7.7% (n=239), rebounding +6.2% (n=216), assists +3.9% (n=141), minutes +2.4% (n=239)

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
