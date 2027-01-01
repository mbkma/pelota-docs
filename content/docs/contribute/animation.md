---
title: Animation
weight: 3
---

Good animation makes the difference between a player who moves and one who *plays tennis*.
Read [how the animation system works](../../how-it-works/animation/) first; this page is the
practical guide.

## What the game needs

| Kind | Examples | Requirements |
|---|---|---|
| **Locomotion** | walk, jog, run, side shuffle, crossover step, backpedal, split step | A clean, looping step cycle, recorded in place or moving forward (the import removes the travel) |
| **Strokes** | forehand, backhand, slice, volleys, drop shots, serve | Starts and ends near the ready pose; one clear moment of contact |
| **Others** | celebrations, walking between points, toweling | Start and end in the idle pose |

## Strokes

Strokes are baked on the game rig in Blender (see
[Creating a player model](../art/#creating-a-player-model)) and exported as an **animation set**
with `tools/blender/export_player_assets.py`. The import keeps only the bones of the game's
skeleton profile, so a stroke plays on every player's body. Today there are forehands, backhands,
slices, volleys, drop shots and serves, most of them for low, normal and high balls; more
variety is very welcome. Each stroke needs:

{{% steps %}}

### An entry in the import list

`scenes/player/animations/base_animations_import.tres` lists the animations of the set the game
uses: the name in the exported file, the name in the game, whether it loops, and its markers.
Exporting again keeps all of this.

### Markers

- `hit`: the moment the racket meets the ball. The game times the swing so that this marker lines
  up with the ball.
- `swing`: the racket taken back the farthest, where the forward swing starts. The game prepares
  the stroke early, holds it here while the player gets in position, and starts the forward swing
  so it reaches `hit` with the ball.
- `toss` (serve only): the ball leaves the hand, with the tossing arm almost stretched. For the
  serve, `swing` is the trophy position, where it waits for the toss to fall.

Strokes that are blended with each other (for example *forehand down*, *forehand* and *forehand
up*) need the same markers.

### A stroke clip

In the player model (`scenes/player/model.tscn`), add a stroke clip to **Stroke Clips**: the
animation and the stroke types it plays. You do not place a contact point: the game works out
where the racket's sweet spot is at the `hit` marker, on each player's body. Clips of the same
stroke type are blended by the height of the ball.

A groundstroke clip also has a **Stance**: *Open* (the feet side by side to the net) or *Closed* (the
front foot stepped in toward the ball). The player hits closed when there is time to step in, and open
when it has to run wide or the ball is there too soon. A clip with the stance *Any* plays for both.

### A player's own strokes

Clips captured from a real player belong into a stroke style
(`scenes/player/resources/stroke_styles/`), which you select as **Stroke Style** in the player's data
(`scenes/player/resources/data/`). Its clips replace the model's clips of the same stroke type and stance;
all other strokes stay the model's, which are Djokovic's. Sinner and Zverev have their own clips for every stroke.

A serve of its own also needs a ball bounce of its own (**Serve Bounce**), which `build_player_animations.py` makes
along with the serve: it stands on the spots the serve starts on, so that the feet do not move in between. The game puts
the server's front foot right behind the baseline by itself.

A player can hit the same stroke in several ways. Give each clip of the second way the **Version** 1, of the third
one 2: the player picks one of them for every ball that comes, and never mixes two. A stroke with a single version is
always that one. The further versions of the serve have their ball bounces in **Version Bounces**. The top ten all have
at least two forehands, backhands and serves.

### A slot in the animation tree

Add the animation to both stroke selections (the *LowSelect* and *HighSelect* nodes) in
`scenes/player/animations/player_animation_tree.tres`.

{{% /steps %}}

## Looking at the animations

Start the game from the editor and pick **Debug → Animation Viewer** in the main menu (release builds do not have
this entry), or run `scenes/tools/animation_viewer/animation_viewer.tscn` on its own (F6). The list has the
general animations first, then those of each player, by kind of stroke. A new clip shows up by itself: it belongs
to a player if its name begins with the name of the player's file (`sinner_forehand`), and to a kind by the rest of
its name. The kinds are the **Categories** of `animation_browser.tscn`.

- **Search** (Ctrl+F) for any words of the animation, the player or the kind, such as "sinner forehand low". A
  player without clips of its own finds those it swings in matches.
- **Page Up / Page Down** go to the same stroke of another player, to compare them.
- **F** marks a favourite; the star next to the filter lists only those.
- **Clip** shows the bare clip and lets you scrub it, **Game** plays it the way a match does.

Tips:

- **Real timing matters.** A pro forehand takes about 0.15 to 0.25 s from the start of the forward
  swing (`swing`) to contact (`hit`). A slower forward swing looks sluggish, and the game has to
  speed it up whenever the player is late.
- **The preparation can be long.** Everything before `swing` can be held and sped up, so a full
  unit turn is welcome.
- **The legs may run.** While the player is moving, the legs of the running animation replace the
  stroke's, so the upper body has to work on a running player as well as on one who stands.

## Motion-captured footwork

The shuffle, the sideways run (`crossover`), the walk, the jog and the run are loops from Mixamo, the backpedals
strides of the CMU motion capture database (`gait_strides.py`). `tools/blender/build_footwork_animations.py` in the
`pelota-files` repository builds them all. To add or replace one:

{{% steps %}}

### Capture the motion

Follow *Motion capture from video* in the README of `pelota-files`; one clean step cycle is enough. Or download a loop
from Mixamo (FBX, 30 fps, not "In Place") and convert it with `tools/blender/mixamo_to_npz.py`.

### Enter it in the table

Add the gait to `GAITS` in the script: the motion file, the times the left foot touches down at, and the
direction it travels in. The script closes the cycle, keeps the feet still on the ground and the knees over
the toes, and prints the cycle time and the speed.

### Import it

Export the animations, and add the clip with its printed `cycle_time` and `travel_speed` to
`scenes/player/animations/between_points_import.tres`. Its markers `left_down`, `left_up`, `right_down` and
`right_up` (seconds of the one second long cycle) say when each foot comes down and leaves the ground; the game
keeps the foot in place in between.

### Place it in the blend space

Add the new clip to both locomotion blend spaces in `player_animation_tree.tres`, at its speed and
direction, and to the gaits of its direction in `player_animator.gd`. The speeds at which one gait changes into
the next are in `gait_clock.gd`. All cycles are one second long and start as the left foot touches down, so that
they blend in step.

{{% /steps %}}
