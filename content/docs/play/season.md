---
title: Season
weight: 4
---

In a **season** you play a year on the tour with one player: twelve tournaments from January to
November, on hard court, clay and grass. Choose **New Season** under **Modes** in the main menu and
pick your player. It is saved as you go; **Continue Season** goes on where you stopped, also in
the middle of a match.

## The calendar

| | Tournaments | Draw | Points for the title |
|---|---|---|---|
| **Grand Slam** | Australian Open, Roland-Garros, Wimbledon, US Open | 128 players | 2000 |
| **Masters** | Miami, Madrid, Toronto, Shanghai | 64 players | 1000 |
| **Cup** | Buenos Aires, Barcelona, Berlin | 32 players | 500 |
| **Season Finals** | November | the best 8 of the season | 1500 |

Play a tournament, or simulate it. Each Grand Slam has its own stadium; the
other tournaments are guests in the one with their surface.

## Ranking, form and rival

- **Ranking points** count for a year. At each tournament you defend what you won there last
  season: win less, and you fall in the world ranking. The calendar shows the points at stake.
- **Form** goes up with wins, most with wins over better players, and down with defeats. A player
  in form plays a little better, and that goes for your opponents too.
- Your **rival** is the player you meet most. The season keeps count of who leads.

After the season finals the next season begins, with this season's points to defend.

{{< callout type="info" >}}
**In the code:** `scenes/season/` (`season.gd`: points, ranking, form and rival,
`calendar.tres`: the tournaments in their order) and `scenes/tournament/` (`events/` and
`categories/`: each tournament and its points). A new tournament is a new resource in
`events/`, added to the calendar.
{{< /callout >}}
