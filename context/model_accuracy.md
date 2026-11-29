# SIGNAL model accuracy (data through 2026-11-28, 212 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.98 | 11.33 | 9.6 | 67.9 |
| Book closing line | 14.3 | 10.71 | 9.12 | 69.3 |
| League average | 15.62 | 12.79 | 10.21 | - |
| Old own-median line | 16.58 | 12.84 | 10.54 | - |

SIGNAL vs the book when they disagree by 3+: totals 44-56, spreads 53-54.

## Situations that move player output (% vs own average)
- **b2b**: scoring +6.1% (n=355), rebounding +2.8% (n=277), assists -1.9% (n=144), minutes +4.1% (n=355)
- **three_in_four**: scoring +2.1% (n=563), rebounding +3.3% (n=453), assists +0.9% (n=228), minutes +2.5% (n=563)
- **to_bench**: scoring +2.5% (n=55), rebounding +19.0% (n=42), minutes -3.3% (n=55)
- **big_dog**: scoring +3.5% (n=212), rebounding +1.2% (n=188), minutes +2.6% (n=212), assists -2.3% (n=89)
- **teammate_out**: scoring +11.5% (n=772), rebounding +6.2% (n=588), assists +12.0% (n=266), minutes +8.1% (n=772)
- **new_starter**: scoring +13.0% (n=128), rebounding +18.9% (n=91), minutes +13.9% (n=128)
- **big_fav**: scoring +6.7% (n=225), rebounding +5.0% (n=203), assists +2.4% (n=134), minutes +1.5% (n=225)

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
