---
title: Ball physics
weight: 2
math: true
---

**Short version:** the ball is pulled down by gravity, slowed by the air and pushed up or down
by its spin. When it lands, it bounces back up with less speed; topspin makes it kick forward
and higher, backspin keeps it low. It can clip the net cord and dribble over, or run into the
net. The game computes all of this itself, step by step, so it can also **predict** where a
ball will go.

{{< fig src="images/plots/ball_trajectories.svg" caption="Three shots from the same spot, all landing 2.5 m inside the far baseline. The heavy topspin shot clears the net highest and still comes down in; after the bounce it kicks up highest. The slice flies slower and stays lower after the bounce." >}}

## Forces in flight

Every physics step (about 60 times per second, and 240 times per second when the game works out
how to aim a shot), the ball's velocity changes by:

- **Gravity**: 9.81 m/s² downward.
- **Spin**, which acts more on a fast ball than on a slow one:
  - **topspin** pushes the ball *down*, up to 15 m/s² at full spin, so it dips into the court;
  - **backspin** pushes it *up*, up to 12 m/s². This lift carries a slow slice: hit above the
    net it flies almost straight, hit below the net it is lifted over the cord, and it floats down
    as it slows;
  - **sidespin** curves the ball sideways, up to 8 m/s².
- **Air drag**, which slows the ball the more the faster it is.
- **Wind**: the drag acts on the ball's speed through the *moving* air, so the wind pushes the ball
  along (see [Wind, heat and altitude](#wind-heat-and-altitude)).

In formulas, with spin \(s\) between −1 and 1 and the speed factor \(f = \min(|v| / 40, 1)\):

$$
a_y = -g - s_y \, a_{\text{spin}} \, f
\qquad
v \leftarrow \frac{v}{1 + c_d \, |v| \, \Delta t}
$$

where \(a_{\text{spin}}\) is 15 m/s² for topspin and 12 m/s² for backspin, and \(c_d = 0.022\).

## The bounce

When the ball reaches the ground:

- It keeps **60–78%** of its downward speed on a hard court, going back up. A gentle impact keeps
  more than a hard one, like a real ball.
- It keeps **60%** of its forward speed (friction: a hard court grips the ball). With this the
  ball takes about as long from stroke to stroke as in Hawk-Eye tracking of the Australian Open
  (about 1.3 s), and comes up to about 1 m after the bounce.
- **Topspin** kicks it forward and a little higher; **backspin** holds it back and keeps it low;
  **sidespin** kicks it sideways.
- The ball keeps 60% of its spin.

The surface changes this:

| | Hard court | Clay | Grass |
|---|---|---|---|
| Downward speed kept | 60–78% | 61–79% | 55–70% |
| Forward speed kept | 60% | 50% | 70% |
| Topspin and sidespin | normal | jump more | jump less |

So clay is slow and high and makes for long rallies, and grass is fast and low and helps the
server. In matches between computer players a rally has about 7 shots on clay, 5 to 6 on hard
court and 4 on grass. Players also brake less well on clay and grass (they slide), the ball leaves
marks on clay, and the ball and the shoes sound different. The computer plays along: it stands
further back on clay and attacks more on grass. All of it is set in the resources in
`scenes/court/surfaces/` (`clay.tres`, `grass.tres`, `hard.tres`), which you can edit in Godot.

**Every tournament has its own court**, too. Its `Venue` makes the surface up to about 12% faster or slower
(`court_speed`) and the bounce up to 5% higher or lower (`court_bounce`): Shanghai is a fast hard court,
Miami a slow one. The faster the court, the more the computer attacks and the more points the server
wins, also in simulated matches; the higher the bounce, the farther back players wait for the
serve. The values are estimates of how the real courts play, not measurements.

A ball that lands very softly (slower than 0.6 m/s downward) does not bounce anymore. It rolls
and slows down.

## The net

The net cord hangs from 1.07 m at the posts of the singles net, inside the doubles alleys, to 0.914 m in the middle. When the ball crosses
the net:

- **Above the cord**: nothing happens.
- **Just touching the cord**: it pops up a little, loses about half its speed and dribbles over.
  On a serve that lands in, this is a *let* and the serve is replayed.
- **Into the net**: it drops back on the hitter's side.

## Wind, heat and altitude

Every match has its weather, drawn from what is usual at the tournament. Indoors there is no wind, at
night it is cooler and calmer, and training is always calm.

- **Wind** blows at up to 7 m/s. It changes a little in strength and direction from point to point, but
  stays the same within one, so that the flight can be judged. When they aim, players allow for 65% of
  it; the rest carries the ball off its target, for you and the computer alike. Aim farther inside
  the lines on a windy day.
- **Altitude and warmth** make the air thinner. Drag and spin then do less, so the ball flies faster and
  farther: in Gstaad, 1050 m up, the air has about 12% less density than at the sea.
- **Heat** above 25 °C tires the players (see [Stamina](../stamina-and-stats/#stamina)).

**Options → Gameplay → Weather** turns all of this off.

## Predicting the flight

Because the game runs the same steps for the real ball and for a prediction, the predicted
flight matches the real one to within a few centimeters. The prediction is a list of points, each with a position, a time and how many
times the ball has bounced since it was hit. Everything that needs to know the future uses it:

- the players, to find where and when to meet the ball;
- the swing, to start the animation so the racket arrives at the right moment;
- the AI, to judge how deep and how high a ball comes.

## Aiming: how a shot finds its target

A player decides *where* the ball should land and *how fast* it should go forward. The game then
finds the rest:

1. Guess a sideways and an upward speed.
2. Simulate the flight and see where the ball lands.
3. Correct the sideways speed by the sideways miss, and the upward speed by the depth miss.
4. Repeat until the ball lands within 3 cm of the target (at most 12 times).

Then it checks the **net**: if the ball would pass lower than the wanted clearance over the cord
(15 cm for groundstrokes, 3 cm for serves), the shot is hit 10% slower, which means a higher and
safer arc, and solved again. A real player does the same thing when a ball is too low to drive
flat.

{{< callout type="info" >}}
**In the code:** `scenes/ball/ball.gd`: flight (`_advance_velocity`), bounce (`_touch_ground`),
net (`_collide_with_net`), prediction (`predict_trajectory`) and aiming (`calculate_velocity`).
The plot above is drawn by `tools/plots/make_plots.py` in this documentation, which repeats the
same formulas. The weather is in `scenes/match/conditions/match_conditions.gd`, what is usual at a
tournament in its `Venue`.
{{< /callout >}}
