# SIGNAL model accuracy (data through 2026-12-01, 234 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.94 | 11.37 | 9.56 | 65.0 |
| Book closing line | 14.21 | 10.7 | 9.08 | 67.5 |
| League average | 15.4 | 12.54 | 10.05 | - |
| Old own-median line | 16.44 | 12.75 | 10.46 | - |

SIGNAL vs the book when they disagree by 3+: totals 49-63, spreads 54-61.

## Situations that move player output (% vs own average)
- **b2b**: scoring +7.2% (n=403), rebounding +3.9% (n=318), assists -0.2% (n=162), minutes +4.5% (n=403)
- **three_in_four**: scoring +3.3% (n=596), rebounding +4.0% (n=481), assists +2.1% (n=238), minutes +2.9% (n=596)
- **to_bench**: scoring +0.9% (n=66), rebounding +9.8% (n=52), minutes -4.1% (n=66)
- **big_dog**: scoring +3.6% (n=227), rebounding +2.6% (n=201), minutes +2.8% (n=227), assists +0.3% (n=97)
- **teammate_out**: scoring +11.9% (n=917), rebounding +6.0% (n=706), assists +13.1% (n=315), minutes +8.1% (n=917)
- **new_starter**: scoring +9.8% (n=144), rebounding +13.3% (n=103), minutes +13.2% (n=144)
- **big_fav**: scoring +7.8% (n=239), rebounding +6.0% (n=216), assists +4.1% (n=141), minutes +2.3% (n=239)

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
