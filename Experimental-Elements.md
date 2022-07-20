Some elements in the mod do not have a Gui yet, because they are considered "experimental". Documentation for these elements are on this page.

Experimental Elements `element_folder`:
* Fluids `fluids`
* Entities `entities`
  * Entity Models `entities/models`
* Creative tabs `item_groups`
* Paintings `paintings`
* Recipes `recipes`
* Banner Patterns `banner_patterns` (1.19+)
* Cat Variants `cat_variants` (1.19+)

# Adding Experimental Elements

Each experimental element has its own values but the same basic method is used with all of them.

1. Locate your .minecraft folder (or the specified folder for your installation) by clicking on the folder button in the minecraft launcher beside your installation with the mod.
2. Go to the `config` folder, the `custom_blocks` folder within it, then to the folder of the mod element (and optionally any subfolders you choose to create).
3. Create a new file with a file extension of `.json`. If you can't see file extensions, look up how to see them on your computer.
4. Open the JSON file and paste [this](https://pastebin.com/6kNXahDp) template or the special template for the element type.
5. Modify the values as you see fit.
6. Make sure if the element requires 1 or more textures to put them in the specified place(s).
7. Save your file and (re)start Minecraft.

# Fluids

* Folder name: `fluids`
* Template: [here](https://pastebin.com/fwf02FRY)

Values:
* `display_name`: In-game name of fluid.
* `infinite`: Can the fluid create an infinite source (like water).
* `flow_speed`: Speed of the fluid flowing.
* `level_decrease_per_block`: The fluid level decrease per block while flowing.
* `tick_rate`: The amount of ticks between each fluid tick. Vanilla Examples: water: 5, lava (overworld/end): 30, lava (nether): 10
* `resistance`: The explosion resistance of the fluid.
* `luminance`: The light level the fluid produces.
* `texture_namespace`: The namespace the texture is from.
* `texture`: The name of the texture without the extension.
* `bucket_texture`: The name of the texture that the bucket uses.

Textures:
* `<minecraft directory>\config\custom_blocks\custom_block_resources\assets\<texture_namespace>\block\<texture>_still.png`: Fluid still texture
* `<minecraft directory>\config\custom_blocks\custom_block_resources\assets\<texture_namespace>\block\<texture>_flow.png`: Fluid flowing texture
* `<minecraft directory>\config\custom_blocks\custom_block_resources\assets\<texture_namespace>\item\<bucket_texture>.png`: Fluid bucket texture