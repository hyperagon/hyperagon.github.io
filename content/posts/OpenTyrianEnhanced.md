+++
title = "OpenTyrian Enhanced"
summary = "A Mix of the best things."
date = 2026-12-15T08:10:34+01:00 
draft = true
tags = ['tyrian']
+++
[OpenTyrian Enhanced](https://github.com/Patm4nzzz/opentyrian-enhanced) is nice,
the only problem that I found was when you enable all **mods** and it replaces the *Shop* items instead of making the list longer.

It's very easy to modify save-files, just edit the *JSON* on the `userdata/saves/` folder.  
Here's my preferred load-out:
```
{
  ...
  "ship": "Gencore Maelstrom",
  "front_weapon": {
    "name": "Zica Laser",
    "power": 11
  },
  "rear_weapon": {
    "name": "Sonic Wave",
    "power": 11
  },
  "shield": "Gencore Solar Shield",
  "generator": "Gravitron Pulse-Wave",
  "left_sidekick": "Zica SuperCharger",
  "right_sidekick": "Zica Flamethrower",
  "special": "Repulsor",
  "initial_episode": 1,
  "secret_hint": 1
}

Not enough?}
```
{
  "format": "opentyrian-rewrite-campaign-save",
  "format_version": 2,
  "slot": 1,
  "name": "ULTIMATE",
  "saved_at": "2026-12-17T14:28:12",
  "players": 1,
  "episode": 5,
  "section": 17,
  "last_level": "STATION",
  "difficulty": "insanity",
  "initial_difficulty": "easy",
  "cash": 541745,
  "data_cubes": 0,
  "ship": "Prototype Stalker-C",
  "front_weapon": {
    "name": "Zica Laser",
    "power": 11
  },
  "rear_weapon": {
    "name": "Sonic Wave",
    "power": 11
  },
  "shield": "MicroCorp HXS Class C",
  "generator": "Gravitron Pulse-Wave",
  "left_sidekick": "Zica SuperCharger",
  "right_sidekick": "Zica SuperCharger",
  "special": "Repulsor",
  "initial_episode": 1,
  "secret_hint": 1
}
```

Not enough?
```
{
  "format": "opentyrian-rewrite-campaign-save",
  "format_version": 2,
  "slot": 1,
  "name": "ULTIMATE",
  "saved_at": "2026-12-17T14:28:12",
  "players": 1,
  "episode": 5,
  "section": 17,
  "last_level": "STATION",
  "difficulty": "insanity",
  "initial_difficulty": "easy",
  "cash": 541745,
  "data_cubes": 0,
  "ship": "Prototype Stalker-C",
  "front_weapon": {
    "name": "Zica Laser",
    "power": 11
  },
  "rear_weapon": {
    "name": "Sonic Wave",
    "power": 11
  },
  "shield": "MicroCorp HXS Class C",
  "generator": "Gravitron Pulse-Wave",
  "left_sidekick": "Zica SuperCharger",
  "right_sidekick": "Zica SuperCharger",
  "special": "Repulsor",
  "initial_episode": 1,
  "secret_hint": 1
}
}
```

Note that having a solar shield (no energy used) and the gravitron generator (infinite energy) is unnecessary but nice to know.
