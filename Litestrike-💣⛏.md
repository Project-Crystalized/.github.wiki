# About
Litestrike is a Team v Team Gamemode, Placers must plant a bomb to a bombsite and Breakers must either break the bomb or kill all the Placers.

Source code is available here > https://github.com/Project-Crystalized/litestrike-game

# How to make a Litestrike map
todo

# map_config.json
The Map config is a JSON file in the `world` folder (you need to make this yourself, Litestrike doesn't generate it), Below is the following options you can change

`"version"` - Keep this at `3`.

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
