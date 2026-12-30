---
title: Online matches
weight: 11
---

**Short version:** both computers play the whole match. Each moves its own player without any delay and
tells the other what that player does. The ball flies a little slower on its way to the opponent, just
enough to hide the time the messages take.

## Who decides what

| What | Who decides |
|---|---|
| Where a player runs and when it swings | The computer the player is played on. It sends this 30 times a second |
| Whether a player hits the ball, and how the ball flies | The computer of the player who hits |
| Whether a ball is in or out, a let or a second bounce | The computer of the player the ball flies to |
| The score, the breaks, the umpire and the statistics | Both, by the same rules from the same decisions |
| Player, court, weather and gusts | Picked in the lobby and sent before the match |

Every decision follows from the one before, so both computers get them in the same order and count the
same score. Before each serve they wait for each other.

## Hiding the delay

A message takes some time, say 40 ms. When you hit the ball, your opponent sees it 40 ms later, and
you hear about the answer after another 40 ms. If the ball flew at its true speed on your screen, it
would reach your opponent 80 ms before you knew whether they hit it.

Instead, the ball flies **slower to the opponent**, by exactly the time a message takes there and back. A
ball that takes 1.2 s then takes 1.28 s, which is hard to see. It reaches the opponent's racket just as
the news of their stroke arrives.

The ball **to you** always flies at its true speed. Timing a shot online is the same as in a match at
home.

{{< callout type="info" >}}
**In the code:** `scripts/core/online/` (the connection, the codes and the lobby),
`scenes/match/online/online_link.gd` (what the computers tell each other),
`scenes/player/controllers/remote_controller.gd` (the opponent's player), and
`judge_opponent_bounce()` in `scenes/match/match_manager.gd`.
{{< /callout >}}
