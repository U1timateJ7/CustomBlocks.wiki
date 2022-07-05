# How to Add Events
Events are experimental features so they are added differently then regular properties. In the root JSON object of a block or item, add a JSON object and name it based on the event you want to use. There is a list of block and item events below. This object holds all of the actions you want to call in the event. To add actions, create a new property and name it based on the action and assign it the element type based on the list below.

ex: `"on_usage_tick": {
  "command": "say hi"
}`

## List of Actions
* `command`: string or array. If this is a string, it will run the string as a command. Do not use /. If this is an array, it will run each element as a command, so make each element a string. Do not use /. ex: `"command": "say hi"`
* `function`: string or array. If this is a string, it will get the function and execute it. If this is an array, it will run multiple functions based on the elements in the array, so make each element a string. ex: `"function": "example:function"`
* `explode`: JSON object. It defaults to a TNT explosion, but if you add the number property `power`, it will change the power of the explosion. TNT power is 4, Creeper power is 3. If you add the boolean property `lights_fire`, you can choose if the explosion creates fire. ex: `"explode": {
  "power": 6,
  "lights_fire": true
}`
* `give_item_to_entity`: JSON object or array. Required dependencies: `entity`. If this is a JSON object, it will give the provided entity the item. This follows the JSON item format. If this is an array, it gives the player multiple item stacks based on the objects in the array. ex: `"give_item_to_entity": {
  "item": {
    "id": "egg"
  }
}`
* `play_sound`: JSON object. Plays a sound based on the `sound` parameter. `volume` and `pitch` parameters also exist. ex: `"play_sound": {
  "sound": "minecraft:entity.generic.burp"
}`
* `add_effect_to_entity`: JSON object or array. Required dependencies: `entity`. If this is a JSON object, it will give the provided entity the effect. The `duration` property is in ticks (20 ticks = 1 second). If this is an array, it gives the player multiple item stacks based on the objects in the array. ex: `"add_effect_to_entity": {
  "id": "minecraft:instant_health",
  "amplifier": 5,
  "duration": 3600
}`
* `spawn_entity`: JSON object or array. If this is a JSON object, it will spawn an entity using the `id` and the `nbt` (optional) parameters. If this is an array, it will spawn multiple entities using the `id` and the `nbt` (optional) parameters of the array elements. ex: `"spawn_entity": {
  "id": "minecraft:chicken"
}`

* `if`: JSON object. If an action object has the word `if` in the name, it will be treated as an if statement. ex: `"if": {
  "condition": {
    "id": "check_game_rule",
    "game_rule": "mobGriefing"
  },
  "if": {
    "explode": {
      "power": 5
    }
  },
  "else": {
    "command": "say BOOM BOOM BOOM WOW EXPLOSIONS EVERYWHERE!!!"
  }
}`
* `emit_game_event`: string. Emits the game event with the given id. ex: `"emit_game_event": "minecraft:ring_bell"`

## List of Block Events
* `on_use` When the block is right-clicked. Provides the `entity` dependency.
* `on_added` When the block is added to the world.
* `on_tick` Whenever the block ticks.
* `on_entity_collision` When an entity collides with the block. Provides the `entity` dependency.
* `on_broken` When the block is broken.
* `on_entity_landed` Whenever an entity lands on the block. Provides the `entity` dependency.
* `on_broken_by_player` When the block is broken by a player. Provides the `entity` dependency. Only in Fabric versions.
* `on_exploded` When the block is destroyed by an explosion.
* `on_entity_stepped` Whenever an entity steps on the block. Provides the `entity` dependency.

## List of Item Events
All provide the `entity` dependency.

* `on_use` When a player right-clicks with the item.
* `on_use_on_block` When a player right-clicks a block with the item.
* `on_craft` When the item is crafted.
* `on_destroyed` When the item entity is destroyed.
* `on_stopped_using` When you stop using the item.
* `on_inventory_tick` Whenever an entity ticks with the item in their inventory.
* `on_usage_tick` Whenever an entity ticks while using the item.
* `on_mine_block` Whenever an entity mines a block with the item.
* `on_hit` Whenever an entity is hit with the item.
* `on_eaten` Whenever an entity eats the item. Only exists with food items.