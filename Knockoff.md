# About
Knockoff is a gamemode where you have to eliminate everyone by knocking them off, last team/person standing wins

Source code is available here > https://github.com/Project-Crystalized/knockoff-game

# How to make a Knockoff map
Unlike other games, Knockoff maps need to made in a very specific way. <br>

For transparency; the platforms that players will be bridging across will be called sections <br>

In Java Edition, Make a superflat world with the void preset, this is so that vanilla terrian cant generate and mess with gameplay. <br>
Gameplay takes place at coords X=1000 Z=1000, so we will need to build the map near X=0 Z=0. <br>
To make building sections easier, its recommended to outline the sections in a border <br>

Below is an example of how maps should be built. `waxed_copper_block` is used as a border in this example, this will be specified in the config file so this wont be seen during gameplay. All the blocks inside the border that aren't waxed copper will be seen clearly during gameplay.
![image](https://github.com/user-attachments/assets/a10990e6-b1ed-4b6a-9b6d-3ada9fecd7e1)

For the Queue Spawn, its recommended to built that either above or next to the sections, make sure the Sections aren't visible.


# map_config.json

The map config is a JSON file in the world folder (you need to make this yourself, Knockoff doesn't generate it), Below is the following options you can change

`"map_name": ""` - Map name shown on the Queue Spawn's scoreboard, This supports the [MiniMessage](https://webui.advntr.dev/) format as well as Strings <br>
`"game": "Knockoff"` - Keep this Knockoff, setting this to anything else will crash the plugin. <br>
`"version": 2` - Keep this 2 for the same reason as above <br>

`"spawn": [x, y, z]` - Queue Spawn (yes queue is spelled wrong) <br>
`"sections_data: []"` - Section Data, This is an Array, meaning you can have multiple pieces of Data here. <br>
- `"from": [x, y, z]` - From Coords <br>
- `"to": [x, y, z]` - To Coords <br>
- `"remove_block": "string"` - What block to remove from the section, this should be the block bordering your section. Must be a valid Minecraft block <br>
- `"spawn_offset": 0` - Spawn offset <br>
- `"respawn_offset": 0` - Respawn platform offset <br>

Section Data example;
```
"section_data": [
		{
			"from": [2, 20, 2],
			"to": [-42, 0, -58],
			"remove_block":"waxed_copper_block",
			"spawn_offset": 0,
			"respawn_offset": 0
		},
		{
			"from": [-45, 20, 2],
			"to": [-93, 0, -44],
			"remove_block":"waxed_copper_block",
			"spawn_offset": 0,
			"respawn_offset": 0
		}
]
```


# config.yml
Default config; https://github.com/Project-Crystalized/knockoff-game/blob/main/src/main/resources/config.yml