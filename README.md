# SimpleThanks

A small, no-fuss addon for **WoW Forever** that thanks players who buff you. Someone gives you a buff, SimpleThanks says thanks for you: with the `/thank` emote, your own custom emote, or a whisper.

Inspired by ThanksForTheBuff and Manners, but deliberately simpler: one options window, a handful of settings, nothing else.

## Features

- **Three ways to say thanks**
  - The standard `/thank` emote, aimed at the player who buffed you
  - A custom emote with your own text
  - A whisper with your own text
- **Your own message**: use `%n` for the player's name and `%s` for the buff's name. Example: `Thanks for the %s, %n!`
- **Cooldown per player** (default 60 seconds), so a player who keeps rebuffing you doesn't get spammed
- **Ignore short buffs** (default: anything under 60 seconds), so heals and quick procs don't trigger a thank-you
- **Ignores totem buffs and auras** (Devotion Aura, Trueshot Aura, Leader of the Pack and the like), so you only thank real buffs. You can turn this off.
- **Ignore party/raid members** if you only want to thank strangers
- **Private chat note** showing who buffed you with what (only you see it)
- **Options window** with a Test button and a Defaults button

## Commands

| Command | What it does |
|---|---|
| `/simplethanks` or `/stb` | Open or close the options window |
| `/stb on` | Turn auto-thanks on |
| `/stb off` | Turn auto-thanks off |

You can also open the options from **Esc → Options → AddOns → SimpleThanks**, or from the addon button on the minimap.

## Install

1. Download the zip and unzip it into `World of Warcraft\_forever_\Interface\AddOns\`, so you end up with `...\AddOns\SimpleThanks\SimpleThanks.toc`.
2. **Fully quit and restart the game.** A `/reload` is not enough the first time, because the game only reads new addon folders on startup.
3. Type `/stb` to open the options.

## Author

Created by MythicAutopsy @ The Monsoon Brigade (Alliance PVE Server)

Interested in joining Singapore's Largest WoW Forever Community? Join our Discord here: https://discord.gg/WsKde39nX4
