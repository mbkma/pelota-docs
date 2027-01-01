---
title: Making mods
weight: 4
---

A mod is a folder with a few text files, and pictures and sounds if you like. You need a text editor,
but neither Godot nor any programming. When it is done, the game packs it into one `.zip` file that
anybody can add.

## Your first mod

{{% steps %}}

### Make the folder

In the game, open **Mods → Open Mods Folder**. Make a folder in it, for example `my-mod`, and in that a
file `mod.json`:

```json
{
	"id": "my-mod",
	"name": "My First Mod",
	"version": "1.0",
	"author": "Your name",
	"description": "Adds a player."
}
```

### Add something

Make a folder `players` in it, with a file `leo.json`:

```json
{
	"first_name": "Leo",
	"last_name": "Beispiel",
	"country": "Germany",
	"country_code": "GER",
	"age": 22,
	"height": 188,
	"rank": 30,
	"style": "aggressive",
	"racket": "head_speed",
	"strokes": "zverev"
}
```

### Try it

Open the **Mods** menu again. Your mod is in the list. If there is a mistake in it, the menu tells you the
file and what is wrong:

> players/leo.json: 'style' has to be one of: big_server, aggressive, baseliner, counterpuncher, all_court.

Otherwise turn it on and restart the game. Do the same after every change.

### Pass it on

Press **Pack**. The game makes `my-mod-1.0.zip` and shows you where it is. Upload that file wherever you
like; others [add it](../../play/mods/) as it is.

{{% /steps %}}

The [example mod](/downloads/example-mod.zip) has one of everything described here. Unpack it into the
mods folder and change it.

## What is in a mod

| File | What it is |
|---|---|
| `mod.json` | The name card of the mod. The only file every mod needs |
| `players/*.json` | New players, or changes to those of the game |
| `rackets/*.json` | Rackets |
| `venues/*.json` | Venues, each built on a stadium of the game |
| `tuning/*.json` | Numbers of the gameplay: courts, computer players, career |
| `translations/*.po` | Languages |
| `replace/…` | Pictures and sounds in place of the game's |

Name the JSON files with small letters, digits, `-` and `_`. Pictures (`.png`, `.jpg`) and sounds
(`.ogg` Vorbis, `.wav`) for your players, rackets and venues go in any folder you like, such as `images/`; write their
path in the mod, for example `"images/logo.png"`. `README.md` and `LICENSE` may be in it, too. Any other kind of file is
refused.

### mod.json

| Field | |
|---|---|
| `id` | 3 to 40 small letters, digits, `-` and `_`. Never change it: saved games and updates find the mod by it |
| `name`, `author`, `description` | Shown in the menu |
| `version` | Like `1.0` |
| `homepage` | Where the mod comes from, beginning with `https://` |
| `game_version` | The oldest version of the game it works with, like `0.3.0-alpha` |
| `format` | `1`, the format described here |

Only `id` and `name` are needed.

## Players

A file makes a new player, or changes one of the game:

- `"like": "alcaraz"` begins with a copy of that player. Give it a name and country of its own.
- `"replaces": "alcaraz"` changes the player itself. Write only what should be different.
- Without either, the game makes the player up from `rank` and `style`.

The names of the game's players are those of the files in
[`scenes/player/resources/data`](https://github.com/mbkma/pelota/tree/main/scenes/player/resources/data).

| Field | |
|---|---|
| `first_name`, `last_name`, `country`, `country_code` | The code has three capital letters, like `"GER"` |
| `age`, `height` | Height in cm |
| `hand` | `"right"` or `"left"` |
| `backhand` | `1` or `2` hands |
| `rank` | World ranking; `0` without one. Only ranked players are in tournaments |
| `is_retired` | `true` lists the player with the retired ones |
| `style` | `big_server`, `aggressive`, `baseliner`, `counterpuncher` or `all_court` |
| `stats` | Ratings from 1 to 100: `forehand`, `backhand`, `serve_power`, `serve_accuracy`, `return_skill`, `volley_skill`, `slice_skill`, `topspin_skill`, `accuracy`, `consistency`, `timing`, `acceleration`, `top_speed`, `agility`, `stamina`, `composure`, `focus`, `clutch`, `net_play` |
| `play_style` | How the computer plays the player, from 0 to 1: `aggression`, `shot_power`, `topspin`, `consistency`, `drop_shots`; `court_position` from -1 (inside the court) to 1 (far back) |
| `strokes` | Whose strokes the player swings, like `"federer"` |
| `return_style`, `first_return_depth`, `second_return_depth` | How and how far (m) behind the baseline the player waits for a serve |
| `racket` | One of the game, like `"head_speed"`, or the file name of one in your mod |
| `grip_color` | |
| `body` | `"generic_a"` to `"generic_l"`, or the body of a player |
| `look` | `skin`, `eyes` and `face` (a name or a picture), `hair_color`, `beard_color`, `skin_tint`, `muscle_definition`, `body_hair`, `sun_tan` |
| `outfits` | A list; the first is worn by day, the second at night |
| `more_outfits` | Outfits on top of those the player has |
| `name_call` | A sound of the umpire saying the name |
| `grunt` | `like` (a player) or `sound`, `pitch`, `share`, `serve_share`, `volume_db` |
| `fact` | A sentence shown before the match |

Colors are written like `"#1e90ff"`.

### Outfits

```json
"outfits": [
	{
		"display_name": "Atlantic",
		"shirt_pattern": "sash",
		"shirt_color": "#0b5d7a",
		"shirt_second_color": "#f2c14e",
		"shorts_color": "#ffffff",
		"wristbands": true,
		"logos": [{"picture": "images/wave.png", "place": "chest_left", "width": 0.05}]
	}
]
```

- `shirt_pattern`, `shorts_pattern` and `socks_pattern` are a name or a picture of your own. In the picture, green
  areas take the second color and blue areas the trim color.
- The colors are `shirt_color`, `shirt_second_color`, `shirt_trim_color`, the same three for the shorts,
  `socks_color`, `socks_stripe_color`, `shoes_color`, `shoes_sole_color`, `shoes_trim_color` and
  `accessory_color`.
- `headband`, `wristbands` and `collar_trimmed` are `true` or `false`.
- A logo is a picture on a transparent background with a `place`, a `width` in meters, a `color` and an
  `offset`. There can be four on each garment.

## Rackets

```json
{
	"like": "wilson_blade",
	"brand": "other",
	"model": "Atlantico",
	"shape": "aero",
	"frame": "images/frame.png"
}
```

`like` names the racket to begin with, `replaces` one to change. `shape` is `box`, `aero` or `isometric`; `frame`,
`strings` and `bag` are pictures. Paint over the
[pictures of the game](https://github.com/mbkma/pelota/tree/main/assets/models/racket/textures/designs) to
get the places right.

## Venues

```json
{
	"like": "berlin_cup",
	"display_name": "Praia Open",
	"court_name": "Court by the Sea",
	"surface": "hard",
	"drawn_court_color": "#1b7f9e",
	"drawn_surround_color": "#e0b56a",
	"boards": "images/boards.png"
}
```

`like` names the venue whose stadium it is: a
[Grand Slam](https://github.com/mbkma/pelota/tree/main/scenes/environments/venues) other than the US Open, or a
[smaller one](https://github.com/mbkma/pelota/tree/main/scenes/environments/venues/tour). You can pick it for a
match.

| Field | |
|---|---|
| `surface` | `hard`, `clay` or `grass` |
| `court_speed`, `court_bounce` | Compared with other courts of the surface: `1.0` is the same |
| `altitude`, `temperature`, `wind` | In m, °C and m/s |
| `crowd_share`, `press_share`, `light_clothes` | From 0 to 1 |
| `is_all_white` | Whether the players have to wear white |
| `drawn_court_color`, `drawn_surround_color`, `drawn_wall_color` | The paint of a hard court, and the court in the graphics |
| `seat_color`, `wall_color`, `trim_color`, `canvas_color`, `prop_color` | The stadium |
| `panel_color`, `panel_edge_color`, `caption_color` | The score panel |
| `boards` | The logos, laid out like [this picture](https://github.com/mbkma/pelota/blob/main/scenes/environments/venues/tour/boards/berlin_cup.png) |
| `towel` | A picture |

## Gameplay

```json
{
	"clay": {"speed_retention": 0.45},
	"cpu_hard": {"error_factor": 0.5},
	"career": {"start_money": 50000}
}
```

You can change every number of the three surfaces (`hard`, `clay`, `grass`), the computer players
(`cpu_beginner`, `cpu_easy`, `cpu_normal`, `cpu_hard`) and the `career`. What they mean is written beside them in
[`court_surface.gd`](https://github.com/mbkma/pelota/blob/main/scenes/court/surfaces/court_surface.gd),
[`ai_difficulty.gd`](https://github.com/mbkma/pelota/blob/main/scenes/player/ai/ai_difficulty.gd) and
[`career_rules.gd`](https://github.com/mbkma/pelota/blob/main/scenes/season/career/career_rules.gd).

## Languages

Copy one of the [language files](https://github.com/mbkma/pelota/tree/main/translations) to your language's code,
such as `translations/pt.po`, and translate the `msgstr` lines. Texts you leave empty stay English. The language is then
in the options. For a language the game has already, your texts go before the game's.
See [Translation](../translation/) for how to translate well. A finished language is very welcome in the
game itself.

## Replaced pictures and sounds

A file in `replace/` takes the place of the one with the same path in the
[game](https://github.com/mbkma/pelota). For example, `replace/scenes/environments/venues/tour/towel.png` is the towel of
the smaller tournaments. The name and the ending have to be the same.

## Limits

| | |
|---|---|
| Zip file | 256 MB, and 512 MB unpacked |
| One file | 64 MB, a JSON file 1 MB |
| Files | 2000 |
| Picture | 4096 × 4096 pixels, and 128 million pixels in all |

## Use what is yours

Only put things in a mod that you made or may pass on. Names, logos and pictures of real brands and
people may need permission.

## Why there are no scripts

Godot cannot lock a script in: a mod with code could read and delete your files. Its packs, scenes and resource
files can have code in them, too. So mods hold only data, which the game reads, checks and makes its own
objects from. If you want to change how the game works, [change the game](../code/): it is free
software.

{{< callout type="info" >}}
**In the code:** `scripts/core/mods/`. `mod_archive.gd` lets files in, `mod_fields.gd` and
`mod_reader.gd` check values, pictures and sounds, `mod_content.gd` makes the game's objects from them, and
`mods.gd` loads the mods at the start. The tests are in `tests/suites/test_mods.gd`.
{{< /callout >}}
