# About
Litestrike is a Team v Team Gamemode, Placers must plant a bomb to a bombsite and Breakers must either break the bomb or kill all the Placers.

Source code is available here > https://github.com/Project-Crystalized/litestrike-game

# How to make a Litestrike map
Its best to build in Java Edition on a superflat world ideally (so that no vanilla terrian can generate when in spectator) <br>
Terracotta is the block Placers can place the bomb on, they can place the bomb sideways and upside down, be careful you dont accidentally make another bombsite that isn't intended <br>

For placing the border, Place a block that you dont use under the floor (for example, cherry planks), and specify that block in the map config. The border block will generate ontop of all cherry planks (or whatever block you set) <br>

Standered map has 2 bombsites (A and B) <br>
Usually the Breakers can reach bombsites faster than Placers can, its recommended to put the Breakers spawn near both bombsites <br>


# map_config.json
The Map config is a JSON file in the `world` folder (you need to make this yourself, Litestrike doesn't generate it), Below is the following options you can change

`"version": 3` - Keep this at `3`.

`"placer_spawn": [x, y, z],` - Placer Spawn coordinates <br>
`"breaker_spawn": [x, y, z]` - Breaker Spawn coordinates<br>
`"queue_spawn: [x, y, z]"` - Queue spawn coordinates, you will be teleported here once you join and wait for other people to join before the game starts <br>

`"border_marker": "string"` - Place this block under the floor to indicate where the border should spawn, must be a valid minecraft block. <br>
`"border_block_type": "string"` - This block will be used for the border itself, must be a valid minecraft block. <br>
`"border_height": 1` - How high the border should be, this will not destroy any blocks in the way of the border.

`"map_name": ""` - Map Name, seen in the Queue spawn's scoreboard

`"map_features": {}` - Enable the below features <br>
- `"launch_pad_block": "string"` - What block will be used for launch pads, must be a valid minecraft block. <br>
- `"levi_pad_block": "string"` - What block will be used for levitation pads, must be a valid minecraft block. <br>
- `"jump_pad-block": "string"` - What block will be used for jump pads, must be a valid minecraft block. <br>
- `"big_door": {}` - (unfinished) configuration for a big door
- `"can_plant_below": true` - if planting on the downside of a block is allowed
- `"can_plant_side": false` - if planting on the side of a block is allowed

# config.yml
[Here](https://github.com/Project-Crystalized/litestrike-game/blob/master/src/main/resources/config.yml) is a copy of the default config file that generates after starting the plugin for the first time. The comments on the file should explain the options well enough.
