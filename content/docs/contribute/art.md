---
title: Art and models
weight: 2
---

Everything you see in Pelota can use your help: the players, their clothes and rackets, the
court and the stadium. The source files (Blender files and textures) live in the
[pelota-files](https://github.com/mbkma/pelota-files) repository; the exported models and
textures go into the game.

{{< callout type="info" >}}
The game has a color palette for a consistent look: `assets/pelota_color_palette.gpl` (for GIMP,
Krita or Inkscape), also as `.png` and `.svg`.
{{< /callout >}}

## How a player's look is built

A player has a **body**: a rigged model with its meshes (body, eyes, eyebrows, eyelashes, hair and
the kit: shirt, shorts, socks, shoes, headband and wristbands, and for some a beard, a cap, a
polo collar or a chain). Bodies are generated in Blender
from presets, never modeled by hand, and they all share one skeleton, so every animation plays on
every body (see [Animation](../../how-it-works/animation/)). Players without a body of their own
get one of the generic bodies (`generic_a` to `generic_l`), the one about their height.

On top of the body, each player has an **appearance**: their skin tone, eye color and hair color,
and their **kit design**, the colors and patterns of everything they wear. Anything an appearance
leaves empty is taken from the **base appearance**, so a new player often only needs a few
colors.

| Part | Set by | Choices |
|---|---|---|
| Shape, face | the body's preset | anything MPFB can do |
| Hair style, brows, beard, headwear | `tools/blender/player_looks.py` in pelota-files | its tables of styles |
| Skin | appearance: skin texture and tint | `assets/textures/players/skin/` |
| Eyes | appearance: eye texture | `assets/textures/players/eyes/` |
| Hair, eyebrows, beard | appearance: hair color, beard color | any color |
| Shirt, shorts, socks | kit design: a pattern and up to three colors | `assets/textures/players/kit/<garment>_<pattern>.png`, or none for plain |
| Shoes | kit design: upper, sole and trim color | |
| Logos | kit design: a list of logos, each with its picture, place, color and width | `assets/textures/players/kit/logos/` |
| Headband, wristbands, cap | kit design: worn or not (a cap belongs to the body), and their color | |

A pattern is a mask: where it is green the garment takes the second color, where it is blue the
trim color, elsewhere the main color. A **logo** is printed on one of the places `KitLogo` knows (chest,
sleeves, back of the neck, shorts, cap, outsides of the shoes), at most four on a garment; its offset moves
it from there. The appearances are in
`scenes/player/resources/appearances/`; open one in Godot's inspector to see all fields. A
player's body is set in their player data (`scenes/player/resources/data/`). The materials all
players are drawn with are in `scenes/player/materials/`.

## The player pipeline

Everything runs in Blender with **MPFB**, the MakeHuman add-on, which builds realistic people.
The scripts are in the game's `tools/blender/` folder; their sources (presets and kit garments)
live in `player/` in [pelota-files](https://github.com/mbkma/pelota-files), checked out next to
the game.

{{% steps %}}

### Install Blender, MPFB and the asset packs

Install [Blender](https://www.blender.org/download/) (5.2 or newer). In Blender, open
**Edit → Preferences → Extensions**, search for **MPFB**, install and enable it. Download these
[MakeHuman asset packs](https://static.makehumancommunity.org/assets/assetpacks.html) and install
each in the MPFB side panel under **Settings → Assets** (no need to unpack them):
`makehuman_system_assets` (CC0), `hair01` (CC0) and `pants03` (CC BY).

### Build the kit (only when it changes)

```sh
blender -b --python tools/blender/make_player_kit.py
blender -b --python tools/blender/make_player_textures.py
```

The first script makes the kit garments as MPFB clothes in `pelota-files/player/kit/`: the shirt,
and shorts are adopted from the asset packs (see `ADOPTED` at the top of the script), the socks,
headband and wristbands are made from the body, and the shoes are built around its feet
(`shoe_builder.py`: sole, upper, tongue and laces). The second makes the textures: skin tones,
eye colors, the folds, seams and stitches of the cloth, and every garment's patterns (see `PATTERNS`; a new
pattern is a few lines there). `make_shoe_textures.py` paints the shoes, and `player/kit/make_kit_logos.py`
draws the logos.

### Make a preset

In Blender, create a human with MPFB (**New human**), shape them in the **Model** tab (body, face,
age, heritage) and give them eyelashes under **Apply assets**. For a real
player, work from photos of the front and the side. Save it with **Presets → Save human preset**
and copy the `.json` into `pelota-files/player/presets/` under the player's name. Only the shape
and the eyelashes count: the rig, the kit and all materials are the game's.

### Choose the hair, brows, beard and headwear

Add the player to `LOOKS` in `tools/blender/player_looks.py`: a hair style, the shape of the brows,
a beard, a headband or a cap, a polo collar. The top of the file explains every value. The hair is made
of cards with painted strands (`make_hair_textures.py`). Work from photos, for reference only: photos
do not go into the repositories.

### Generate the body

```sh
blender -b --python tools/blender/generate_players.py -- [--preview <folder>] <name>
```

This writes `assets/models/players/<name>/<name>.glb`. Without a name, every preset is generated;
`--preview` also renders a front and a face view. A new body gets the import settings of the
`default` one (the retarget bone map `scenes/player/rig/mpfb_bone_map.tres` and the import script
`scenes/player/rig/player_body_import.gd`).

### Give the player their body and look

Set the `.glb` as **Body** in the player's data, and set their appearance.

{{% /steps %}}

Share new presets and kit changes with a pull request on
[pelota-files](https://github.com/mbkma/pelota-files), with a few renders.

## Animations

Animations are made on the rig in `player/player_djokovic.blend` in pelota-files and exported
with `tools/blender/export_player_assets.py` (see [Animation](../animation/)).

## Rackets

All rackets share one model with two surfaces: the **frame** and the **strings**. A racket design
is textures painted on its UV layout: the frame's (once more for its back side, so that the lettering on the
face reads the right way from there) and the strings'. Start from `head_racket.png` and
`head_strings.png` in `assets/models/racket/textures/`. Each player's appearance names their two
racket textures; the player's racket and the spare rackets on their bench both show them.

## The stadium and props

The crowd models are Blender files in pelota-files. When you change
one, export it into the game's `assets/models/` folder (keeping the file name), bake the crowd
again (`scenes/environments/crowd/baker/crowd_baker.gd`, see the top of the file), then make its levels of detail and seat it
(`crowd_refiner.gd` next to it, with `make_crowd_levels.py` of pelota-files; a new person
also goes into `scenes/environments/crowd/spectators.tres`) and check it in the match scene: the TV camera view and a walk around the court with the free camera (press
<kbd>1</kbd> during a match to cycle cameras).

The stadium itself, Arthur Ashe Stadium, is built from code by
`scenes/environments/us_open/arthur_ashe/arthur_ashe_builder.gd`: its sizes, colors and shapes
are constants and functions there. Change them and run the builder again (see the top of the
file) to regenerate the stadium, its seats and the crowd's seating. The sponsors' logos are one
texture atlas, `scenes/environments/us_open/sponsor_logos.png`, listed in `us_open_logos.gd`
next to it. The court with its net (`scenes/court/court_model_builder.gd`), the umpire chair
(`scenes/match/umpire/umpire_chair_builder.gd`) and the TV cameras
(`scenes/environments/us_open/cameras/broadcast_camera_builder.gd`) are built from code the
same way.

The **other Grand Slam stadiums** are in `scenes/environments/venues/`, a folder each with a builder
(run it like Arthur Ashe's; `venue_builder.gd` has what they share), materials, meshes and the
baked light, and a `Venue` resource (`wimbledon.tres`...) that holds everything that belongs to the
place: surface, stadium, boards, paint, and the colors of the props, the score panel and the video
boards. Edit it in the inspector. Their boards are drawn by `pelota-files/logos/make_tour_logos.py`.
To add a stadium, add a folder, a builder and a resource, and list the resource in `venue.gd`.

The **smaller tournaments** have a `Venue` each in `venues/tour/`, which share the stadiums in
`club/`, `town/`, `ring/`, `arena/` and `hall/`. Give a tournament another look in the inspector: seat,
wall, trim and canvas color, the colors of a hard court, and how full it is. The speed and bounce of its court, its
altitude, usual temperature and wind are set there, too. For another stadium,
change its paths and the place of the floodlights. What stands around them (trees, houses, tents,
fences) is built by `venue_scenery.gd` from the materials in `venues/scenery/`, whose textures
`pelota-files/logos/make_scenery_textures.py` draws. The training ground is in `practice/`, with a
`Venue` per surface.

After a change to a stadium's meshes, bake its light again: put its `stadium.tscn` in the place of
`ArthurAshe` in a copy of `scenes/environments/us_open/stadium.tscn`, name the node `Venue`, and
bake the `LightmapGI` once by day and once by night into the stadium's `light/` folder.

The **props at court level** are scenes placed by hand in
`scenes/environments/us_open/stadium.tscn`, under `Courtside`: the benches (mat, box, chair),
towels, water bottles, tennis bags (pick the brand in the inspector) and the spare rackets, and
the cameras on the TV camera platforms (`PlatformCameras`). Select them in the editor to move,
turn, copy or delete them; rebuilding the stadium does not touch them. Their meshes come from
`scenes/environments/us_open/props/courtside_props_builder.gd` (see the top of the file). The
photographers' and the TV camera operators' places are **prop rows**: one node whose children
(markers) are the places, drawn as a single instanced mesh however many there are, and the crowd
seats a person at each. Move, copy or delete a marker and the photographer follows.

**Racket designs** in the look of current pro racquets (from Babolat, HEAD, Wilson, Yonex,
Tecnifibre, Dunlop and Diadem) are resources in `scenes/player/racket/designs/`: the brand, the
model and a frame and a strings texture (in `assets/models/racket/textures/designs/`). Every
player plays one (see [Updating the players](../code/#updating-the-players)); the player's bench
shows it, with a bag of its brand. The textures are painted by
`pelota-files/racket/make_racket_designs.py` onto the racket model's texture layout: change a
design's colors there, or add one, and run it again.

Keep an eye on **performance**: the stadium is on screen all the time, and the crowd has
thousands of people. Prefer fewer, larger textures, simple materials, and no hidden geometry.

## The umpire's voice

The umpire's calls are spoken by [Kokoro](https://github.com/hexgrad/kokoro), a text to speech
model: the scores, deuce, advantage, game, set and match, the tiebreak scores, let, and the
electronic "Fault" and "Out", plus every player's last name as its own clip. They are made by
`pelota-files/sounds/umpire/make_umpire_calls.py` (see the top of the file for how to run it),
which writes the clips into `assets/sounds/effects/umpire/` and the calls resource
`scenes/match/umpire/umpire_calls.tres`; after adding players, run it and then the roster builder,
which gives each player their name clip. A name said wrong can be respelled there. The voice
sounds like the stadium's speakers through the effects on the **Umpire** audio bus: a
loudspeaker's frequency range and a quiet, open-air reverb.

## The TV commentary

Two commentators talk about the match: one calls it, the other is a former player beside him. What
they say is in `pelota-files/sounds/commentary/commentary.txt`: remarks on what happens in the
match, and stories about the tournament and the players, which they tell during
the warm-up, after games and in set breaks. To add a line or a story, write it there and run `make_commentary.py` next to it (see
`pelota-files/README.md`): it speaks the new lines with
[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS), a text to speech model, into
`assets/sounds/commentary/` and writes the library `scenes/match/commentary/commentary_library.tres`.
Stories are about real people, so check your facts. How often the commentators speak and tell
stories is set in the inspector of `scenes/match/commentary/commentary.tscn`; their voices play on
the **Commentary** audio bus.

The TV graphic about a player in the warm-up shows the **Fact** of the player's resource in
`scenes/player/resources/data/`: one or two short sentences. Leave it empty for no fact.

## Adding a new player to the roster

Every player is a data file in `scenes/player/resources/data/` with their name, country, hand,
height and rank, plus three linked resources: their **stats**, **play style** and **appearance**.
Copy an existing player's files, change them, and the new player shows up in the menus
automatically, sorted by rank.
