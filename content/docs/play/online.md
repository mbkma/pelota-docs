---
title: Playing online
weight: 5
---

Play a match against a friend at another computer. The two computers connect directly with each other:
there is no account and no server in between. Both need the same version of Pelota.

## Host a match

1. Choose **Play Online** in the main menu, then **Host a Match**.
2. Tell your friend the code. **Over the internet** works from anywhere, **In the same network** for two
   computers at the same router.
3. Pick your player, the tournament, the number of sets and what you play with.
4. Once your friend is ready, press **Start Match**.

## Join a match

1. Choose **Play Online**, type the code of your friend and press **Join**. Capital letters and dashes
   do not matter.
2. Pick your player and what you play with, and press **Ready**. Your friend starts the match.

## In the match

- The match does not pause: it goes on while you are in the pause menu.
- You can skip the breaks. The next serve comes when both of you are ready.
- If one of you leaves, the match ends for both. It is not saved.

## If it does not connect

The host's router has to let the friend in. Most routers do so when the game asks them (over UPnP). If
yours does not, there is no code for the internet. Then:

- **Let your friend host.** Only the host's router matters.
- **Forward the port yourself.** In the settings of your router, forward the **UDP port 24870** to your
  computer, and tell your friend your public IP address. It can be typed in place of the code.
- **Use a VPN for games**, such as Tailscale or ZeroTier. Your friend types the address your computer has
  in it.

Some internet providers share one address between many customers (CGNAT or DS-Lite). Then nobody can
reach your computer from outside: let your friend host, or use a VPN.

Whoever knows your code knows your IP address. Only give it to people you trust.
