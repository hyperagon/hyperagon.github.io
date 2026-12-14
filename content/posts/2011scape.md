+++
title = "2011scape/void"
summary = "A Mix of the best things."
date = 2026-12-02T08:10:34+01:00 
draft = false
tags = ['runescape']
+++
So I made two videos ([1](https://www.youtube.com/watch?v=2yJd3Scmprg), [2](https://www.youtube.com/watch?v=NI9xnfowR2g)) about [2011scape/void](https://greghib.github.io/void/).
No file this time, just snippets for your save-files.

To max out the skills (same as using the `master USERNAME` command):
```
experience = [140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000, 140000000]
blocked_skills = []
levels = [99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99, 99]
```

The items that you get from the tutorial:
```
[inventories]
inventory = [{id = "bronze_hatchet"}, {id = "tinderbox"}, {id = "small_fishing_net"}, {id = "shrimps"}, {id = "bucket"}, {id = "empty_pot"}, {id = "bread"}, {id = "bronze_pickaxe"}, {id = "bronze_dagger"}, {id = "bronze_sword"}, {id = "wooden_shield"}, {id = "shortbow"}, {id = "bronze_arrow",amount = 25}, ...]
```


To change quantities of items in your inventory change the number after each `amount=`:
```
[inventories]
inventory = [..., {id = "air_rune",amount = 9999}, {id = "mind_rune",amount = 9999}, {id = "water_rune",amount = 9999}, {id = "earth_rune",amount = 9999}, {id = "body_rune",amount = 9999}, ...]
```


If you wish to skip the tutorial, you can use (not the same as using the `tele lumbridge` command):
```
[tile]
x = 3222
y = 3218

[variables]
creation = 1796300739549
unlocked_music_1 = ["harmony"]
name_history = []
task_pinned = 3520
unlocked_music_11 = ["scape_hunter"]
unlocked_music_19 = ["the_mentor"]
unlocked_music_3 = ["scape_original", "scape_cave"]
unlocked_music_2 = ["newbie_melody"]
tutorial_complete = true
unlocked_music_16 = ["silence", "the_adventurer"]
xp_counter = -2147483648
auto_retaliate = true
task_pin_slot = 1
a_labour_of_loaf_task = true
unlocked_music_29 = ["destiny"]
unlocked_music_4 = ["scape_main", "ground_scape", "scape_scared", "scape_santa"]
giant_rat_aggressive = true
playtime = 2930
unlocked_music_18 = ["scape_summon"]
farming_offset_mins = 6
unlocked_music_22 = ["scape_theme"]
unlocked_music_10 = ["homescape"]
tolerance = 1796302402
on_the_run_task = true
home_teleport_timeout = 1796302550
task_reward_items = ["magic_staff"]
random_event_cooldown = 1796304689
lifetime_xp = -92999993053
tutorial_designed = true
unstable_foundations = "started"
click_your_heels_three_times_task = true
```

Make that character an *admin* if you want it to have more commands (like `god`):
```
[variables]
rights = "admin"
```

Get a list of some [commands on their website](https://greghib.github.io/void/docs/commands.html) or using the `commands` command.
