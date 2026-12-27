---
title: Translation
weight: 4
---

Pelota speaks English, German, Spanish and French. It should also speak your language, and speak
the ones it has well.

{{< callout type="info" >}}
**Current state:** the German, Spanish and French texts have not been checked by native speakers
who play tennis. Reading them in the game and correcting what sounds odd is a great first
contribution. The umpire and the TV commentators speak English in every language.
{{< /callout >}}

The language is that of your system, or the one picked in the options under **Interface**.

## How it works

Each language has a file in `translations/`, for example `translations/de.po`. It lists every
English text of the game with its translation:

```po
msgid "PERFECT!"
msgstr "PERFEKT!"
```

Edit it with any text editor, or with a program for `.po` files like
[Poedit](https://poedit.net).

## Translating

{{% steps %}}

### Correct a language

Change the `msgstr` lines, never the `msgid` lines. Keep the texts short: buttons and the shot
ratings have little room.

### Or add one

Copy one of the files to your language's code (`it.po`, `pt_BR.po`, …) and change the language in
its first lines. Then add the file in Godot under **Project Settings → Localization →
Translations**, the code to `LANGUAGES` in `scripts/core/ui_settings.gd`, and its name to the
language option in `scenes/menus/options_menu/interface/interface_options_menu.tscn`.

### Leave the placeholders

`%s`, `%d` and words in braces like `{action}` are filled in by the game. A translation needs
the same ones in the same order.

### Know the tennis words

Use the words your language's TV commentators use: *break point*, *ace*, *let*, *double
fault*, *deuce*, *advantage*. Many languages use the English word for some of them. When unsure,
say so in your pull request.

### Check it in the game

Look at every screen for texts that do not fit or read oddly. The
[tests](../testing/#automated-tests) named `translations` find missing texts, wrong placeholders
and letters the fonts do not have.

{{% /steps %}}

The files also hold what the TV commentators say. The game does not show it: it is there for
[voices](../art/) in other languages.

## Making texts translatable (programmers)

- Write the English text. Labels and buttons in scenes are translated by themselves; wrap texts
  built in code in `tr()`: `tr("Next: %s") % name`.
- Do not glue sentences together from pieces; word order differs between languages. Use one text
  with placeholders.
- Then add the new texts to all languages, and fill them in:

```bash
godot --headless --path . res://scenes/tools/translations/update_translations.tscn
```

- Do not edit the template's translations in `addons/`; its texts are in the game's own files.
