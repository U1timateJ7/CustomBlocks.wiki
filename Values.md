A list of all of the custom values for blocks/items

# Blocks

(* = required)

* namespace* (like "minecraft" in "minecraft:stone")
* id* (like "stone" in "minecraft:stone")
* display name*
* material (some base properties. examples: stone, dirt, wood, leaves)
* hardness (how long it takes to break the block. example: stone is 3, obsidian is 50)
* resistance (how blast resistant the block is. example: stone is 3, obsidian is 1,200)
* slipperiness (how slippery the block is. default: 0.6)
* has gravity (does the block fall like sand or gravel)
* rotation type (how the block rotates. allowed values: none, axis (like logs), y_axis (like furnaces), y_axis_player (like y_axis but when you place it, it will be facing the opposite direction of the player), all (like pistons), all_player (like all but when you place it, it will be facing the opposite direction of the player, like dispensers))
* map_color (the color representing the block on a map. example: light_blue, red, clear, stone, grass)
* sounds (the sounds the block makes. example: stone, dirt, sand, nether_bricks, scaffolding)
* efficient tool (the tool that breaks it faster. allowed values: none, sword, pickaxe, axe, shovel, hoe, shears)
* harvest level (the tier of tool to mine the block with. only applicable if efficient tool is an actual tool. example: wooden and gold is 0, stone is 1, iron is 2, diamond is 3, netherite is 4)
* luminance (what level of light the block produces. allowed values: 0-15)
* max stack size (the maximum amount of the blocks item that can fit into one slot of any inventory or container)
* fireproof (is the block item immune to lava and fire like netherite)
* item group (the creative inventory tab the block item is found in)
* texture namespace (the namespace the textures are found in. to use minecraft textures, use "minecraft" as your texture namespace. defaults to the blocks namespace)

There are some experimental fields that are not found in the Gui, but can be put into the block JSON file. This can be found in the blocks folder in your .minecraft folder, or accessed by clicking the "Open Folder" button in the block maker menu.

* base (the type of block. allowed values: block, slab, stairs, fence, fence_gate, pane (like glass pane), wall, door, trapdoor. default: block. incompatible with rotation_type and will override it)
* drops (an array of JSON objects containing an "id" field (contains the namespaced id of an item like "minecraft:stone", "wooden_hoe" or "custom_block_namespace:custom_block_id"), a "count" field the amount of an item in the stack (optional)). defaults: this block. [Example](https://pastebin.com/aif6vYCg))
* render_type (how the block renders. allowed fields: solid, cutout (like glass), translucent (like ice). default: solid)
* custom_model (an override to the block and item models, and the blockstate file. each of those are a JSON object that are the file. Use this as an example: this. incompatible with base and will override it)
* shape (an array of JSON objects containing fields for min_x, min_y, min_z, max_x, max_y, max_z. default: 0, 0, 0, 16, 16, 16. Use this as an example: this. incompatible with base and will not work)
* randomly_ticks (sets if the block randomly ticks. allowed values: true/false, default: false) 
* tick_rate (type: integer, sets the amount of ticks between each block tick. Ignored if randomly_ticks is true. default: 10)
* events (type: JSON object, how to use: [here](https://github.com/U1timateJ7/CustomBlocks/wiki/Events))
* waterloggable (type: boolean, controls whether or not the block can be waterlogged. default: false)

# Items

(* = required)

* namespace* (like "minecraft" in "minecraft:apple")
* id* (like "apple" in "minecraft:apple")
* display name*
* max stack size (the maximum amount of the item that can fit into one slot of any inventory or container)
* fireproof (is the item immune to lava and fire like netherite)
* item group (the creative inventory tab the item is found in)
* texture namespace (the namespace the textures are found in. to use minecraft textures, use "minecraft" as your texture namespace. defaults to the items namespace)

There are some experimental fields that are not found in the Gui, but can be put into the item JSON file. This can be found in the items folder in your .minecraft folder, or accessed by clicking the "Open Folder" button in the item maker menu.

* compost_level (the chance of raising composter level. default: 0. range: 0 - 1)
* tool_type (allowed values: "none", "sword". default: "none")
* durability (the amount of durability the item has. default: 0. only used if tool_type is "sword")
* damage (the amount of damage the item deals. default: 1. only used if tool_type is "sword")
* attack_speed (the attack speed of the item. default: 1.6. only used if tool_type is "sword")
* harvest_level (the harvest level of the item. default: 2. only used if tool_type is "sword")
* enchantability (the chance of getting good enchantments. default 9. only used if tool_type is not "none")
* repair_ingredient (the item used for repairing the tool in an anvil. default: "none". allowed values: any identifier like "minecraft:apple". only used if tool_type is not "none")
* events (type: JSON object, how to use: [here](https://github.com/U1timateJ7/CustomBlocks/wiki/Events))