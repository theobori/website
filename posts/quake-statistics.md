---
title: Archiving my Quake 1 games
date: "2026-12-13"
---

## Introduction

I often play Quake 1 with many different mods and maps. I use the [vkQuake engine](https://github.com/Novum/vkQuake), but it doesn't provide statistics or even logs of the maps and mods I've played.

At first, I considered solutions that might be independent of vkQuake, such as analyzing demo files, but they didn't contain all the information I was looking for, and they weren't precise enough. So I figured it might be worth modifying vkQuake directly.

## My objectives

The idea is to keep a record of my games, including data such as the difficulty level, the number of monsters killed, whether the map was completed, etc., along with an associated demo.

I want to be able to start a singleplayer game and have the demo recording begin automatically when I spawn. And I want the demo to stop automatically at the end, with the statistics exported outside the vkQuake environment, ideally as JSON files, so they can be easily used by other applications.

Finally, I want to view these statistics in a simple and intuitive way, but also be able to publish them publicly if I feel like it. A static website seems like the ideal solution to me.

## Statistics

Data will be produced by my fork of vkQuake and consumed by another application.

### Production

Ultimately, the best solution was to modify the vkQuake source code to implement these features. If you'd like more technical details, I recommend reading the changes and/or the documentation directly on my [GitHub repository](https://github.com/theobori/my-vkQuake).

Below is an example of the statistics generated for a game.

```json
{
  "killed_monsters": 6,
  "total_monsters": 10,
  "found_secrets": 0,
  "total_secrets": 6,
  "mapname": "e1m1",
  "levelname": "the Slipgate Complex",
  "gamename": "id1",
  "map_time": 47.000000,
  "current_skill": 0,
  "demoname": "fdf8b8ff-4532-4352-81b2-594afb3d8395.dem",
  "timestamp": 1795465472,
  "engine_name_and_ver": "vkQuake 1.37.1",
  "statistics_ver": "1.0",
  "is_finished": true,
  "is_automatically_produced": true,
  "deaths": 2,
  "is_shotgun_start": false,
  "inputs_counters": {
    "jump": 74,
    "forward": 60,
    "moveleft": 69,
    "moveright": 72,
    "back": 10,
    "attack": 32
  }
}
```

For each game, there is a list of JSON objects like the one above that corresponds to a map. This allows you to see the progression, play frequency, and so on. The `demoname` field contains the name of the demo file associated with the JSON object; all data is consistent with the game's demo.

### Consumption

Once all these statistics were written to my file system, I had some fun writing a static website generator named [qhistory](https://github.com/theobori/qhistory), it processes the data produced by vkQuake and generates a minimalist website. This website allows me to view and interact with the statistics. Thanks to it, I can easily see which maps I've completed and which ones I haven't.

### Public display

I publicly expose my website built with qhistory via [https://qhistory.theobori.cafe](https://qhistory.theobori.cafe).

## Conclusion

It was pretty fun to dig into the vkQuake source code to add my statistics features and a few other things unrelated to statistics. I plan to continue maintaining the project and maybe add new modifications in the future.
