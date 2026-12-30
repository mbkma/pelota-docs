---
title: Career
weight: 4
---

In a **career** you live on the tour with one player, week by week and season by season. Choose
**New Career** under **Modes** in the main menu and pick your player. It is saved as you go;
**Continue Career** goes on where you stopped, also in the middle of a match.

## Your own player

**Create Your Own Player** in the player selection makes a new one: name, country, hand, backhand,
one of five ways to play, whose strokes to swing, racket and look. You start at the age of 17 outside
the top 100, so the first months are Challengers, small trophies and qualifying.

## Goals of the season

At the start of a season you agree on goals: careful, ambitious or daring ones. At its end they are
looked at. Goals reached raise your **reputation** and popularity, goals missed lower them. With a good
reputation sponsors pay more and better people want to work with you. **My Career** shows how far you
are.

The main view shows the calendar, the newspaper, your skills, the training of the week, your
finances and your team. **Next Week** plays out the week you planned; **On to the Next Tournament**
goes through the weeks up to it.

## The calendar

A season has 48 weeks, four in each month. Pick a week to plan it: enter a tournament, train, work
on your health or rest. You cannot play everything, and you should not: every match takes energy, and
every trip costs money.

| | Draw | Points for the title | Who can enter |
|---|---|---|---|
| **Grand Slam** | 128 players | 2000 | everyone; takes two weeks |
| **Masters** | 64 players | 1000 | the top 64 |
| **Cup** | 32 players | 500 | the top 90 |
| **Trophy** | 32 players | 250 | everyone |
| **Challenger** | 32 players | 125 | from rank 51 on |
| **Season Finals** | 8 players | 1500 | the best 8 of the season |

If your ranking is not enough, you may play the **qualifying** first: short matches of one set in the
same week. Whoever wins it is in the main draw. Whoever loses may still get in as a lucky loser. The
calendar marks these tournaments with a (Q).

Twice there is more at stake than points: the **Nations Cup** at the end of every season, in which
teams of three play for their country, and the **Olympic Tournament** every four years, for gold,
silver and bronze. Only the best of a country are picked. They bring no points and no prize money, but
a lot of popularity and reputation.

Every tournament has a **court of its own**, slower or faster and with a lower or higher bounce than others
of its surface, and its usual weather. The calendar shows both when you pick a week.

In your own country you get a wild card where your ranking is not enough. Play your tournament, or
simulate it.

**Play the key moments only** below the draw lets you step in when it counts: from a break, set or match
point to the end of the game, at the end of close sets, in tiebreaks and in the deciding set. The points
in between are simulated.

## Skills and training

Nine skills make up your player: serve, forehand, backhand, return, net game, control, movement,
endurance and mental strength. They count in your matches, played or simulated.

- **Train** one of them in a week without a tournament. The better you already are, the slower it
  goes, and young players learn faster. What you do not train slowly fades, and from 30 on the
  physical skills decline.
- **Train on court:** play the drill that belongs to the week's skill, on the surface of your next
  tournament. The better the medal, the more
  the week brings.
- **Invite a training partner.** A partner who is good at the skill makes the training better. They
  accept or say no: players ranked far above you rarely come, those you trained with before come
  more readily, and your rival hardly ever does. Whoever plays a tournament has no time.

## Energy, health and injuries

**Energy** goes down with matches and training and comes back with rest. Tired players play worse,
learn less and get injured more easily. **Health** wears off with matches; work on it to stay
fit. A doctor's bill comes with every injury.

With many injuries you can still play. Each one hurts something else: a sore shoulder the serve, a
twisted ankle the first step. It does not heal while you play with it, and it may get worse and keep you
out for longer. The training card switches between playing with it and resting it. Once per match a
**Medical Timeout** in the pause menu makes it bother you less.

You feel both on court. With low energy you start the match with heavy legs: you run slower, and your
shots get wilder as the match goes on. Trained strokes are faster and more precise: point at a skill to see its
pace, and what you gained this season. Before a match, **Scout Opponent** in the draw tells you what to
expect, where to attack, and how fit you are yourself.

## Tactics and the match plan

Instead of a skill you can learn a **tactic** in a week without a tournament: eight of them, from "Serve
Wide and Attack" to "Drop Shots". Before a match you choose one as your **plan**; with a coach you get
advice. Play as the plan says and you play better: a note after the points shows how well you keep to it
and what it brings. That depends on how well you have trained it, whom it suits, and whether the opponent
knows it already.

Opponents learn, too. Whoever has played you before knows where you like to serve and hit to, and is
waiting for a plan they have seen. Change it.

## Your team

Hire one person for each job, in three classes. The best only work for highly ranked players.

- The **coach** makes the training of your strokes better.
- The **fitness trainer** does the same for physical training and health work.
- The **physio** helps you recover and prevents injuries.
- The **mental coach** makes mental training better and keeps you in form.
- The **manager** gets you more money from sponsors, and more training partners.

They are people with a character and a field they know best. The demanding ones want to see work, the
caring ones hate to see you play hurt, the ambitious ones want titles. The bar beside each job shows
their **trust**. Those who trust you work better; those who do not work worse, and in the end leave,
perhaps for your rival.

They get their wages every week, and extra when they sign. If the money runs out, they leave.

## Money, sponsors and popularity

You earn prize money and what sponsors pay, and spend it on travel, training and your team. In the
first months of a season sponsors offer **contracts**, one for each kind of product: some pay well
every week, others little, but a high bonus if you reach their goal. **Popularity** grows with wins
and titles, and popular players are paid better.

Now and then a **decision** comes up between the weeks: an interview, a night out, a
sore shoulder. Each answer shows what it does before you choose it.

## Ranking, form and rival

- **Ranking points** count for a year. At each tournament you defend what you won there last
  season: win less, or stay away, and you fall in the world ranking.
- **Form** goes up with wins, most with wins over better players, and down with defeats. A player
  in form plays a little better, and that goes for your opponents too.
- Your **rival** is the player you meet most. The newspaper tells when you may meet, the broadcast
  begins with your story, and the **World Ranking** lists your meetings.
- **The tour changes.** Players get older and retire, and invented young talents take their places. Some of
  them make it to the top.

**My Career** shows your trophies, your way through the world ranking and all your seasons.

{{< callout type="info" >}}
**In the code:** `scenes/season/` (`season.gd`: the weeks, points, ranking and entries,
`calendar.tres`: the tournaments by week), `scenes/season/career/` (`career.gd`: the life of the
player, `career_rules.tres`: all numbers, skills, staff, injuries, sponsors and decisions, to edit in
the inspector) and `scenes/season/screen/` (the cards and windows). Tactics, personalities,
injuries and decisions are resources in `career/`, the names of invented players are in
`newcomers/name_pools.tres`, the events of the national teams in `national/`. The window for your own
player is in `scenes/menus/create_player/`. The tournaments are in
`scenes/tournament/` (`events/` and `categories/`). A new tournament is a new resource in
`events/` with its week, added to the calendar.
{{< /callout >}}
