# SIGNAL model accuracy (data through 2026-11-29, 219 games scored walk-forward)

| Method | Total miss | Margin miss | Team pts miss | Winner % |
|---|---|---|---|---|
| SIGNAL model | 14.95 | 11.44 | 9.59 | 66.2 |
| Book closing line | 14.2 | 10.8 | 9.11 | 68.0 |
| League average | 15.54 | 12.77 | 10.18 | - |
| Old own-median line | 16.52 | 12.81 | 10.51 | - |

SIGNAL vs the book when they disagree by 3+: totals 45-58, spreads 53-56.

## Situations that move player output (% vs own average)
- **b2b**: scoring +5.9% (n=363), rebounding +3.2% (n=285), assists -2.0% (n=148), minutes +4.1% (n=363)
- **three_in_four**: scoring +2.2% (n=563), rebounding +3.4% (n=453), assists +0.8% (n=228), minutes +2.6% (n=563)
- **to_bench**: scoring +1.8% (n=60), rebounding +14.2% (n=47), minutes -4.1% (n=60)
- **big_dog**: scoring +3.5% (n=218), rebounding +1.6% (n=194), minutes +2.6% (n=218), assists -2.4% (n=93)
- **teammate_out**: scoring +11.4% (n=811), rebounding +5.5% (n=619), assists +12.0% (n=279), minutes +8.0% (n=811)
- **new_starter**: scoring +12.3% (n=134), rebounding +17.2% (n=95), minutes +13.6% (n=134)
- **big_fav**: scoring +6.6% (n=230), rebounding +4.5% (n=207), assists +2.5% (n=136), minutes +1.7% (n=230)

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
