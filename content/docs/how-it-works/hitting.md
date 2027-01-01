---
title: Hitting the ball
weight: 3
---

**Short version:** every shot has a normal **rally speed** and an extra **attacking pace** on
top. Whether the attacking pace really comes through, and how precisely the ball lands, depends
on four things: **timing** (for a human player), **position** (was the ball in the racket's
sweet spot?), **readiness** (was the player set, and did the ball give them time?) and **how
early** the ball is taken.

{{< fig src="images/diagrams/hitting.svg" caption="What goes into a shot: two speeds, and what decides how much of them comes through." width="680px" >}}

## Pace and the limit of the ball (human player)

How long the button is held gives the **load**, from 0 for a tap to 1 after 0.8 s. The load alone sets the pace:

| | Tap | Full load |
|---|---|---|
| Share of the rally speed | 62% | 97% |
| Share of the attacking pace | none | 75% |
| Height over the net cord aimed for | 0.75 m | 0.1 m |

The aim keeps 0.7 m from the sidelines and 1.3 m from the baseline, whatever the load, and reaches up to
5.2 m from the net for short angles.

Whether that works depends on the ball. Each incoming ball has a hidden **limit**, and each shot a
**demand**. Within the limit a shot is reliable. Beyond it the landing area grows and the ball ends in the
net more often. It keeps its pace.

| | Number |
|---|---|
| Limit of a neutral ball, average stroke | 0.50 |
| Sits up (slow, short, above the net) | up to +0.65 |
| Deep / fast | up to −0.36 / −0.22 |
| Kicks up / low | up to −0.35 / −0.32 |
| On the run or wide | up to −0.50 |
| Demand: tap / half load / full load | 0.11 / 0.35 / 1.07 |
| Demand: played high, tap to full load | 0.08 to 0.45 |
| Demand: slice, tap to full load | 0 to 0.66 |
| Demand: lob | 0.05 |
| Change of direction | up to +0.55, more for a fast ball |
| Timing: clean / worst | −0.10 / +0.22 |
| Added to the limit by clean timing | +0.50 |

A low ball does not lower the limit of a slice. The CPU weighs its shots by the same limits: its high ball,
rally ball and attack stand for a fixed load each. All the numbers are in
`scenes/player/controllers/ball_limits.gd` and `scenes/player/controllers/hit_feel.tres`.

## Shot speed

| Stroke | Rally speed | Extra attacking pace |
|---|---|---|
| Forehand | 33–38 m/s (119–137 km/h) | 7–10 m/s |
| Backhand | 29–33.5 m/s (104–121 km/h) | 6–9 m/s |
| Slice | 22–26 m/s | 4 m/s |
| Drop shot | 9–13 m/s | none |
| Volley | 14–18 m/s plus 55% of the incoming ball's speed | 6 m/s on a high ball |

The ranges go from the weakest to the best player at that stroke. For example, a perfect
forehand of the best player reaches about 48 m/s (173 km/h). The rally speeds come from
Hawk-Eye tracking of the Australian Open: a pro's rally ball leaves the racket at about
125–130 km/h, crosses the net about 0.55 m above the cord and peaks at about 1.7 m. A backhand is about 14 km/h slower and has a third less topspin, as in the ATP's
tracking (see [Compared with real tennis](../ai/#compared-with-real-tennis)).

## Timing (human player)

The button is best let go 0.12 s before contact, as the racket comes forward. Around that moment the
timing is **clean** for 0.08 s to either side with an average player; the *timing* stat scales it from
half to 1.6 times as much. Outside it the error grows to its full size over 0.3 s when too early, and over
0.035 s when too late, so a button still held at contact is fully late.

{{< fig src="images/plots/timing.svg" caption="Left: the error of the timing by how long before contact the button was released. Right: where a right-hander's forehand goes, seen from above." >}}

The error does two things, and never changes the pace:

- **It turns the shot**, by up to 4°: too early pulls it across the body, too late pushes it out.
- **It adds to the demand**, so the same shot needs a better ball. Clean timing raises the
  limit instead, so that a neutral ball can be hit with nearly full pace.

Volleys, smashes and drop shots have no limit of the ball. Their landing area follows from the timing and the
player's touch, they turn half as far, and a volley counts as at least 70% well timed. The load sets their pace
too:

| | Tap | Full load |
|---|---|---|
| Volley, own punch (full after 0.4 s) | 60% | 130% |
| Smash | 78% | 110% |
| Drop shot | 85% | 130%, and up to 1.6 m longer |

A drop shot or drop volley lives from its timing: the worst one passes the net 2.2 m higher, goes 6 m longer
and has no backspin left.

A volley below the net cord takes less than half the load, one high above it all of it, and a smash from deep
in the court a good half. Beyond that the landing area grows up to 2.6 times.

A player who presses nothing just blocks the ball back: a weak shot the aimed way at 70–90 km/h, a quarter
less wide and shorter, landing 5–8 m behind the net (never deeper than the aim).

The **AI** has no button to time. Its precision comes from its stats and play style instead.

## Position: the sweet spot

Every stroke animation has a **contact point**: where the racket meets the ball in that swing.
The closer the real ball passes to it, the cleaner the hit.

Around contact the racket hand reaches out of the swing toward the ball, by up to 70 cm. The ball
is only hit if it then passes the strings: within 15 cm of the racket's sweet spot (plus the
ball's radius). So a ball more than about 88 cm from the swing's contact point is out of reach. A
player that cannot get there does not swing at it.

{{< fig src="images/plots/positioning.svg" caption="Within 15 cm of the contact point the hit is perfect; from 63 cm on it is the worst, a ball just reached at a stretch." width="560px" >}}

A ball met off the sweet spot loses **control**. Less control means less of the attacking pace,
a shorter, narrower and flatter ball (down to 55% of the planned depth, 75% of the planned
width and 35% of the spin), and a small random miss (up to 1.2 m): a stretched ball is weak, but
it still goes about the aimed way.

## Readiness

This section and the next two are about the CPU's groundstrokes. For a human player the limit of the ball
covers the same things.

The full attacking pace needs a **ready** player:

- **Set early:** the player was standing (moving slower than 1 m/s) for at least 0.5 s before
  contact.
- **Time from the ball:** a ball that reaches the player within 0.75 s of being hit (a hard
  drive or serve) leaves no time to attack; from 1.35 s on, there is plenty.

The worse of the two counts. So a hard ball can be returned, but not attacked.

## Deep balls

A ball bouncing near the baseline pushes the player back and rushes the shot. From 8 m behind
the net to the baseline the pressure rises from nothing to full. A fully deep ball takes away
35–60% of the control (less for players with good shot control) and all of the attacking pace.
For a serve, the same happens over the last 2.5 m before the service line.

## Fast balls

A fast ball is hard to control. A rally ball arrives at about 10–14 m/s; from 13 m/s on, the
pace takes away control, at 20 m/s (a hard first serve) 35–70% of it (less for precise players,
and on a return for good returners). So a big serve usually gets a weak return back: shorter,
slower and more scattered.

## Early or late: the contact window

After the bounce, the ball can be met anywhere in a **contact window**:

- the **early** end, on the rise at 0.8 m;
- the **standard** contact, as the ball drops through 1.1 m after the top of its bounce (or at
  the top, for a low bounce);
- the **late** end, as it drops to 0.5 m.

A player only moves back about a meter for a normal groundstroke, so the window ends where they
would have to move back further. A deep, high ball is then taken earlier and higher.

{{< fig src="images/plots/contact_window.svg" caption="Left: the player stands well behind the baseline and can take the ball early, standard or late. Right: the player stands near the baseline and a deep, high ball comes; the window ends 1 m behind them, so the ball is taken on the rise." >}}

The **earliness** of a contact is 1 at the early end, 0.5 at the standard contact and 0 at the
late end. It changes the shot:

| | Early | Late |
|---|---|---|
| Pace | borrows up to 15% of the incoming ball's speed | keeps only half of the attacking pace |
| Risk | up to 30% less control (half for the best timing) | none |

A human player chooses with the direction while the ball comes: forward for the early end, back for the
late one, and the standard contact otherwise. The AI chooses by its play style (see
[The AI opponent](../ai/)).

## Serves

A serve's speed depends on serve power, about 1 km/h per point: a flat first serve of an average tour
player (77) flies at about 187 km/h, one of the best servers (96) reaches 205 and a weak one (61) 170,
as in the ATP's tracking. A slice serve has 90% and a kick serve 82% of that speed, traded for spin. Second
serves are slower.

For a human player the load sets pace and risk: from 86% of the speed for a tap to 107% for a full load,
while the landing area grows from 0.7 to 2.3 m and the chance to hit the net from 2 to 30%. A medium serve
goes in about two times out of three. Held **high** it is slower and almost always in. A more precise server
misses less. The button pressed again at contact times it with the same window as a shot: too early sends
the ball up to 1.5 m long, too late adds up to 40% to the chance of the net.

{{< callout type="info" >}}
**In the code:** `scenes/player/player.gd` (contact: position, readiness, deep and fast balls, earliness),
`scenes/player/controllers/human_controller.gd` (buttons, aiming, running to the ball),
`scenes/player/controllers/human_shot.gd` (what comes of load and timing),
`scenes/player/contact_window.gd` (the contact window),
`scenes/player/controllers/controller.gd` (choosing the contact point),
`scenes/player/ai/shot_executor.gd` (the AI's shots).
{{< /callout >}}
