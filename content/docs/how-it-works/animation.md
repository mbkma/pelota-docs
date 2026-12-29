---
title: Animation
weight: 5
---

**Short version:** the players are moved by recorded motion: running and walking captured from
real people, and tennis strokes. All of them are **retargeted** onto one common skeleton, so they
play on every player's body. While running, several running animations are **blended** by speed
and direction, all kept in step so the feet never slide. A stroke plays **on top** of the
running: it is prepared early, held, and swung so that the racket arrives when the ball does,
and the arm reaches a little for a ball the swing would just miss.

{{< fig src="images/screenshots/run-cycle-side.jpg" caption="One running cycle, seen from the side. The arm swings like in the recorded run, while the racket stays in the hand and points forward." >}}

## The skeleton and retargeting

Every player's body is a humanoid rig, and each body may have its own proportions. On import,
Godot's **retargeting** maps the rig onto the game's **skeleton profile**
(`scenes/player/rig/pelota_skeleton_profile.tres`): the standard humanoid bones (hips, spine,
upper arm, …) plus a few more that matter for tennis: the bone in the right hand that holds the
racket (`RacketGrip`), the twist bones of arms and legs, and helper bones at the shoulders and
hips. Animations keep only the profile's bones, so every animation plays on every body.

Animations from elsewhere (for example the motion-captured locomotion) use other skeletons, with
other bone names and other rest poses; retargeting maps them onto the same profile. The import of
these animations then fixes what retargeting alone cannot:

{{< fig src="images/diagrams/animation_import.svg" caption="The import steps that turn a recorded animation into a game animation." >}}

- **Rest pose:** the recorded skeleton stands in a T-pose (arms straight out), the players in an
  A-pose (arms down at an angle). Copying rotations alone would put the arms through the body,
  so every bone is turned to *point the same way* as in the recording.
- **Root motion:** the recordings walk forward through space. The game removes that travel,
  because the game itself moves the player. The animation only makes the body *look* like it
  runs.
- **The racket hand:** the right hand keeps the grip from the tennis ready pose, with the fingers
  around the handle. Its wrist is turned so the racket points forward and slightly up at the
  middle of the arm swing, and it takes up half of the swing so the racket head stays clear of
  the legs.
- **The grip:** in every animation the right hand closes around the end of the handle, and the left hand
  takes hold of the racket whenever the animation brings it close: the handle for a two-handed backhand, the
  throat while waiting. A skeleton modifier (`scenes/player/rig/racket_grip_modifier.gd`) does this on top of
  the animation, with finger poses you can edit (`right_grip.tres`, `left_grip.tres`).

## The animation tree

{{< fig src="images/diagrams/animation_tree.svg" caption="The animation tree: the locomotion blends the running; a stroke plays on top." >}}

### Blending the running

The blend space places each running animation at the speed and direction it was recorded at. Side
steps and running look too different to be mixed: halfway between them, neither can be seen. So the
player always moves in one clean **gait**: ahead (walk, jog, run), to a side (shuffle, and faster a
sideways run) or backward. When it goes diagonally, the legs turn until the direction fits the
nearest gait, and the feet step the small rest of the angle.

### Keeping the feet in step

Mixing a walk and a run only works if both are at the same point of the step: left foot down in
one while the right foot is down in the other would look like a stumble. So every clip is cut
to exactly **one step cycle**, stretched to **1 second**, and starts at the moment the **left
foot touches down**. Played together in sync, all clips always agree on which foot is down.

{{< fig src="images/plots/gait_cycle.svg" caption="The walk took 1.03 s and the run 0.70 s per step cycle. Both are stored as 1 s cycles starting at the left foot's touchdown." >}}

One **gait clock** runs the step cycle of all clips. It turns exactly as fast as the player covers
ground. A player slower than the recording takes shorter steps as well as fewer, rather than fading
into the standing pose.

Players and the ball move in the fixed steps of the physics engine, 60 a second on every computer. The
pictures come at another rate, so Godot draws them in between two steps (*physics interpolation*), which
looks even at any frame rate. That shows them one step late; the strokes are timed to it, so that
the racket you see meets the ball you see.

### Feet that stay on the ground

Markers in each clip (`left_down`, `left_up`, `right_down`, `right_up`) say when a foot is on the
ground. While it is, the game holds it at the spot where it came down, and the leg follows; in the
air it swings on to the next step. Only the slides before a hit, which depend on the surface, are let
through.

## Strokes that meet the ball

Each stroke animation has a marker named **hit** at the moment the racket meets the ball, and a
marker named **swing** where the racket is taken back the farthest and the forward swing starts.
Where the racket meets the ball, the **contact point**, comes from the animation itself: the
game poses the player's skeleton at the hit marker and takes the middle of the strings. So it
fits every body and every version of the animation.

{{< fig src="images/screenshots/forehand-sequence.jpg" caption="The forehand: ready, backswing, just before contact, follow-through, finish, recovery." >}}

### Blending by height

There are several versions of a stroke for different heights (for example *forehand down*,
*forehand* and *forehand up*). The game blends the two whose contact points lie around the
ball's height, so the racket meets a ball at any height in between. Both animations play on a
common timeline: their markers are matched, and each plays at its own pace between them.

### Prepare, hold, swing

When the ball is coming, the game predicts when it reaches the contact point. Well before the
swing would have to start, the player **prepares**: turns and takes the racket back to the swing
marker, and **holds** it there while still running into position. When the ball is only as far
away as the forward swing takes, the swing starts and reaches the hit marker with the ball, at
its natural speed. If the ball comes faster, the preparation plays faster (up to 3 times) and
starts later in the animation, skipping its quiet start, so the turn and the forward swing are
always seen. Only a ball that leaves less time than the forward swing takes speeds the swing
itself up (up to 1.8 times), and only if even that is not enough does it start part of the way
through.

While the player runs during the preparation, the legs and hips keep running underneath, in
the direction the player runs; the spine takes over the turn of the stroke's hips, so the
shoulders stay turned as in the stroke. For the swing itself the whole body is the stroke's: over
the last half second or so before the hit the hips turn back to where the stroke has them and the legs
take its stance. A player at speed runs on a little longer and takes the stance as it brakes, but
always in time for the forward swing. To slide as little as possible, a late player still brakes when it
can stretch for the rest of the way (0.45 m), and only runs through a ball that is farther off.
After the follow-through the legs run again.

### From one movement into the next

A stroke fades in over the running within about a third of a second and out again after its follow-through.
When one stroke has to replace another at once, for example a volley the end of a groundstroke, the body does
not jump into the new pose: it goes on **from where it is and as fast as it moves**, and eases into the new
animation, which already plays (*inertialization*). The left hand closes around the racket and lets go of it
gradually too. Shortly before contact all this happens faster, so the racket is always where the ball is.

A stroke may end away from where it began: a server lands in the court. The player then goes on from there
instead of sliding back: while the stroke fades out, the player is moved on by as much as the body loses.

### The serve

The server holds the ball in the left hand. At the **toss** marker, with the arm almost
stretched, the ball leaves the hand: thrown so high that it falls 35 cm from its highest point
before the racket meets it. The serve waits in the trophy position (its **swing** marker) until
the falling ball is only one forward swing away.

### Reaching for the ball

The player rarely stands exactly where the swing meets the ball. Around contact, the racket arm
**reaches** for the ball: the elbow bends or stretches and the shoulder turns, by up to 45 cm,
so the strings meet the ball the swing alone would miss. How well the player stood still decides
how good the shot is; the reach only shows it. The head follows the ball all the time.

{{< callout type="info" >}}
**In the code:** `scenes/player/player_animator.gd` (blending, the stroke clock and its
markers), `scenes/player/gait_clock.gd` (gaits and steps), `scenes/player/rig/footwork_modifier.gd`
(feet on the ground), `scenes/player/swing_timer.gd` (preparing, holding and swinging), `scenes/player/model.gd`
(the body, contact points, height blends, reach and head), `scenes/player/rig/` (the skeleton
profile, the import scripts, the reach, and changes from one movement into another: `rotation_inertia.gd`), `tools/blender/export_player_assets.py` (the export
from Blender). [Animators](../../contribute/animation/) describes how to add new animations.
{{< /callout >}}
