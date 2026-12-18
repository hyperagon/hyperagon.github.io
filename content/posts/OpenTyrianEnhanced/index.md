+++
title = "OpenTyrian Enhanced"
summary = "A Mix of the best things."
date = 2026-12-15T08:10:34+01:00 
draft = false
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
```
Note that having a solar shield (no energy used) and the gravitron generator (infinite energy) is unnecessary but nice to know.

Not enough, you want it maxed out?
```
{
  ...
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

Try it out by putting thee3 files in `OpenTyrian2000-Enhanced/userdata/saves/`:
- [Blaze (without mods)](slot_01.json)
- [Fam (without mods)](slot_02.json)
- [Fam2 (with mods)](slot_03.json)
