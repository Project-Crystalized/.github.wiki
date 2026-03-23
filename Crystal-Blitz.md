# About
Crystal Blitz is a team gamemode where you must defend your Nexus from being destroyed, Last team/person standing wins

# How to make a Crystal Blitz map
Note the following: <br>
White Glazed Terracotta;
- Facing East is Blue Team's Nexus
- Facing North is Cyan Team's Nexus
- Facing South is Green Team's Nexus

Light Gray Glazed Terracotta;
- Facing East is Lime Team's Nexus
- Facing North is Maganeta Team's Nexus

Gray Glazed Terracotta;
- Facing North is Red Team's Nexus
- Facing West is Yellow Team's Nexus
- Facing South is White Team's Nexus

The other nexus block varients (Orange, Peach, Purple and Lemon) aren't included in Crystal Blitz and are used in Knockoff only, you shouldn't include these blocks other than for Nexuses anyways.

Black Glazed Terracotta;
- Facing East is a Weak shard block, Dead Brain Coral Fan is the node that will take seconds to regenerate.
- Facing North is a Strong shard block, Amethyst Cluster is the node that will take seconds to regenerate.

Other than that, Making a Crystal Blitz map should be straight forward now that you have these in mind.

# map_config.json
`"version": 2` - Keep this 2 <br>
`"map_name": ""` - Name of the map, visible in the Queue Spawn's scoreboard <br>
`"game": "crystalblitz"` - Keep this crystalblitz, otherwise the plugin will crash <br>

`"queue_spawn": [x, y, z]` - Queue spawn <br>
`"spectator_spawn": [x, y, z]` - Spectator Spawn <br>
`"death_y_coord": 0` - This Y coordinate will kill the player instantly via void damage (recommended to configure to prevent out of bounds bugs in your map) <br>
`"build_limit_y_coord": 0` - Players cant build above this Y coord <br>
`"border_mid": [x, z]` - The middle of the border that will close in, this will eventually be the single block that the border closes on late game <br>
`"border_size": 0` - Size of the border (from the middle of map to the edge, multiplied by 2) <br>

`"teams: {}"` - Team info
 - `"blue": {}` - team name (valid ones are `blue`, `cyan`, `green`, `lime`, `magenta`, `red`, `yellow`, `white`). You'll need to specify this and values below inside this for every team
   - `"nexus": [x, y, z]` - The Team's Nexus (bottom block) <br>
   - `"shop": [x, y, z]` - The Team's Shop Location <br>
   - `"spawn": [x, y, z]` - The Team's spawn <br>
   - `"staleshard": [x, y, z]` - The Team's Stale Shard Location (center/main block) <br>

`"blue_nexus": [x, y, z]` - Blue Team's Nexus (bottom block) <br>
`"blue_shop": [x, y, z]` - Blue Team's Villager shop <br>
`"blue_spawn": [x, y, z]` - Blue Team's Spawn <br>

`"cyan_nexus": [x, y, z]` - Cyan Team's Nexus (bottom block) <br>
`"cyan_shop": [x, y, z]` - Cyan Team's Villager shop <br>
`"cyan_spawn": [x, y, z]` - Cyan Team's Spawn <br>

`"green_nexus": [x, y, z]` - Green Team's Nexus (bottom block) <br>
`"green_shop": [x, y, z]` - Green Team's Villager shop <br>
`"green_spawn": [x, y, z]` - Green Team's Spawn <br>

`"lime_nexus": [x, y, z]` - Lime Team's Nexus (bottom block) <br>
`"lime_shop": [x, y, z]` - Lime Team's Villager shop <br>
`"lime_spawn": [x, y, z]` - Lime Team's Spawn <br>

`"magenta_nexus": [x, y, z]` - Magenta Team's Nexus (bottom block) <br>
`"magenta_shop": [x, y, z]` - Magenta Team's Villager shop <br>
`"magenta_spawn": [x, y, z]` - Magenta Team's Spawn <br>

`"red_nexus": [x, y, z]` - Red Team's Nexus (bottom block) <br>
`"red_shop": [x, y, z]` - Red Team's Villager shop <br>
`"red_spawn": [x, y, z]` - Red Team's Spawn <br>

`"yellow_nexus": [x, y, z]` - Yellow Team's Nexus (bottom block) <br>
`"yellow_shop": [x, y, z]` - Yellow Team's Villager shop <br>
`"yellow_spawn": [x, y, z]` - Yellow Team's Spawn <br>

`"white_nexus": [x, y, z]` - White Team's Nexus (bottom block) <br>
`"white_shop": [x, y, z]` - White Team's Villager shop <br>
`"white_spawn": [x, y, z]` - White Team's Spawn <br>

# config.yml
Default config > https://github.com/Project-Crystalized/crystalblitz-game/blob/main/src/main/resources/config.yml