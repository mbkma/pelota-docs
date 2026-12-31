---
title: Stadium and broadcast
weight: 10
---

**Short version:** the match is filmed like a TV broadcast. The main camera behaves like the one
at a real tournament, the stadium shows a serve clock, serve speeds and the match time, and the
crowd cheers exciting points.

## The TV camera

The main camera stands on a platform in the stands behind one baseline, exactly where the main
camera of the US Open 2025 final stood: its position, angle and zoom were calibrated from the
broadcast by matching the court's lines in a frame of the final. The court level around it was
measured from the same frame, so the TV picture lines up with the real one:

- The match **opens** with a wider shot tilted up toward the crowd, then zooms in to the
  standard shot.
- **Before a serve**, if the returner is on the camera's end (standing far back), the camera
  widens a little to keep them in the picture, and settles back shortly after the serve.
- During rallies it **holds still**. Between points it now and then reframes slightly, as a
  camera operator would.

Press <kbd>1</kbd> during a match to cycle through the other cameras.

## The court level rail

"Court Level Rail" in the camera options is a low camera behind the player that rolls left and right
on a rail. It always looks straight down the court: instead of turning it follows the player
sideways, about two thirds of the way and a little late, with a top speed like a real dolly's. There
is one behind each baseline (`cameras/rail_camera.gd`), so it also works in split screen.

## High balls and small courts

The cameras behind the baselines tilt up when a lob or a smash ball would leave the picture, and come back
down with it (`cameras/high_ball_tilt.gd`). The practice courts have no stands to put cameras in, so they
bring their own places: `scenes/environments/venues/practice/cameras.tscn`. Move a camera there in the
editor, and its twin behind the other baseline follows. Any venue can have such a scene (`camera_places`).

## The player view

"Player View" shows the match through the player's eyes (`scenes/player/player_eyes.gd`). The camera sits at
the eyes of the final pose, without the small bobbing of the steps. It looks over the net at the opponent and
turns after the ball just as far as it needs to keep it in view, never so far that the court is lost. The
view angle is constant, so a ball that grows quickly really is a fast one. How far and how quickly the gaze
turns is set on the `FirstPersonCamera` node of `player.tscn`.

## The score panel

The score panel in the bottom left is the one of the US Open 2025 broadcast: a row per player
with their seed, name and country, the yellow swoosh at the server, the games of every set
(yellow for the set's winner) and the points in a white box. Points change at once, as on TV;
when a new set begins the panel widens. Between points it sometimes shows more:

- a **caption** on a yellow tab that slides up from behind the panel: "BREAK POINT", "SET
  POINT", "CHAMPIONSHIP POINT" or "DEUCE", numbered when it happens again in the game ("BREAK
  POINT #2"; championship points are counted over the match). At the start it names the
  stadium.
- now and then, when nothing is at stake, an **IBM statistic**: the scores wipe away, the panel
  widens, and the two players' values fade in under a title like "BREAK POINTS WON", "1ST SERVE
  IN", "ACES" or "LAST 10 POINTS". After six seconds it all reverses.

## Courtside cameras

Three TV cameras stand at court level next to the net, in the pit behind the ad boards on the
right of the main camera: one looks across the court, and two turn to follow the player on their
end. Like the real ones at the US Open, they are low on tripods and wrapped in boxy blue rain
covers, with only the lens hood, the viewfinder and the pan bars showing. Their front lens glass
is a small shader that reflects the stadium tinted by a lens coating, whose color shifts from
green to purple as you look at it from the side.

{{< fig src="images/screenshots/broadcast-camera-lens.jpg" caption="A courtside camera: the coated front lens reflects the sky and the stadium." width="560px" >}}

## Benches and the umpire chair

Each player's bench is a white chair and a navy box on a mat, next to the umpire chair, with
towels, evian bottles, a cooler, a bin and a racket bag; the spare rackets on it are the racket the player plays
with, and the bag is of its brand. The umpire sits
high on a navy chair with Polo and Chubb panels, a small desk with a microphone and a sunshade,
and follows the ball with the head.

{{< fig src="images/screenshots/bench-rackets.jpg" caption="Two benches, two players, two racket designs." >}}

## Arthur Ashe Stadium

The US Open and the other tournaments on hard court are played in a model of Arthur Ashe Stadium,
the US Open's center court, with almost 23,000 seats. At tournaments other than the US Open its
boards show the game's own name instead of the sponsors. Like the real one, it rises in rings
around the court:

- the **court**, as at the US Open: blue inside the lines and green around them, with the net
  a singles net between posts inside the doubles alleys (no singles sticks), Cadillac crests
  near its ends, and "The world's healthiest sport" painted beside the court;
- the **court level**: a tall blue wall behind each baseline, from stand to stand, with the
  sponsors' logos, the IBM serve speed panel, the Rolex clock showing the match time and the
  serve clocks in its top corners; and straight, low ad boards along the sides, ending short of
  the walls so people can walk through at the corners. On the left of the main camera the
  courtside seats begin right behind the board; on the right a pit runs at court level, where
  the photographers sit with their long lenses along the whole court and the TV cameras stand
  next to the net;
- the **lower bowl**: a first tier, a cross aisle, and a second tier behind a blue wall,
  with the TV camera platforms behind both baselines;
- two rings of **suites** with glass fronts and small balconies under blue fascias with the
  sponsors' logos and a glowing LED ribbon;
- the steep **upper bowl** up to the rim, and the brick facade outside;
- the **roof**: a fixed ring around the open middle, carried by trusses with lights, speakers,
  video boards and the flag hanging from them, and the two retractable roof panels, parked
  open over the long sides on four huge trusses.

Everything follows one shape: the court's rectangle with rounded corners, each corner made of
four straight facets. Rows, aisles, fascias and the roof are all placed by how far out they are
from the field wall, so they follow the bowl as it widens.

## The other Grand Slam stadiums

Wimbledon, Roland-Garros and the Australian Open have a stadium each, with its own court, colors,
light, crowd seating, score panel and video boards. They follow the character of the real center
courts, but are not measured models of them, and their boards show the tournament's name in plain
letters with an emblem of the game's own instead of the official logos and sponsors:

- **Centre Court**, Wimbledon: grass, dark green walls and seats, and a roof that covers the
  stands and leaves the court open; about 15,800 seats;
- **Court Philippe-Chatrier**, Roland-Garros: clay, a rectangular concrete bowl open to the sky,
  with timber slats outside and the roof's wings parked behind one end; about 18,000 seats;
- **Rod Laver Arena**, Australian Open: a blue hard court with a blue surround, under a
  roof whose two halves are slid open; about 18,400 seats.

The **smaller tournaments** share five stadiums, each painted in the colors of the tournament: seats,
walls, trim, canvas, hard court, score panel and boards, with made-up sponsors.

| | Seats | Played there |
|---|---|---|
| **Club** | 800 | Challengers: a few rows along the sides, tents, a club house and the other courts next door |
| **Town** | 3,800 | Trophies: a bowl on scaffolding with pennants and a canvas roof, among the houses of the town |
| **Ring** | 8,400 | Cups: two tiers and a narrow roof, in a park |
| **Arena** | 13,100 | Masters: three tiers with a ring of boxes and a wide roof |
| **Hall** | 9,900 | Indoor tournaments and the Season Finals: always under the lamps |

The smaller the tournament, the more seats stay empty: at a Challenger nearly half of them. Fewer
photographers and TV cameras come as well: one camera beside the court of a Challenger, three at a
big tournament.

You train on a **training ground**: a row of fenced courts among trees, on hard court, clay or
grass, without an audience or TV.

## Clay, grass and what they leave behind

Both surfaces are lit from scanned relief textures: clay has grains, the grooves of the drag net
and drifts of loose sand; the lawn has mowing stripes, blades that stand up near the camera, and
gets worn along the baselines as the match goes on. Balls, sliding shoes and steps leave marks
pressed into the clay until the court is swept between the sets; on grass only the shoes do, and
fainter. On
clay, bounces and slides throw up dust.

Players start to sweat after the first minute of the match. After two or three games it shows on
the skin and as dark patches on the shirt; on clay and grass the shoes, socks, legs and clothes get
dirty as well. In long matches both go on slowly. A soaked shirt sticks to the back and the chest, and
when the ends are changed the player puts on a dry one.

## The crowd

Every seat can hold a spectator: the crowd fills the stadium's seats, about nine in ten of them,
with spectators of nine different people in many clothes colors. Each section of seats is one
block, drawn with one draw call per person model, and far blocks automatically use simpler
models: each person has six levels of detail, from about 13,000 triangles down to 600, and the
graphics quality decides how early the simpler ones are used. Some wear a cap. Everybody sits with
their back at the seat's back and their feet on the floor. Most spectators follow the ball with their heads, turning them as far as a neck can;
between points they look at the court. Everybody cheers after a point: louder for long rallies
and big points.

{{< callout type="info" >}}
**In the code:** `scenes/environments/us_open/` (stadium, `arthur_ashe/arthur_ashe_builder.gd`
builds the stadium; cameras: `cameras/tv_camera.gd`,
`cameras/broadcast_camera.tscn`, `cameras/lens_glass.gdshader`), `scenes/environments/venues/`
(the other stadiums and what belongs to each, see `venue.gd`), `scenes/court/surfaces/` (surfaces,
marks, dust and blades), `scenes/player/exertion.gdshaderinc` (sweat and dirt), `scenes/environments/crowd/`
(crowd; heads turned in `crowd.gdshader`), `scenes/match/umpire/` (umpire and chair).
{{< /callout >}}
