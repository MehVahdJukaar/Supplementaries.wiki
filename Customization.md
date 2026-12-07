### 
The mod is highly configurable and includes many ways to customize it.
There are 2 main ways to configure this and any other mod and you should be familiar with both

* Configs
* Texturepacks/ Datapacks


Struggling? Try using [Nautilus Studio](https://www.curseforge.com/minecraft/mc-mods/packs-editor), an ingame IDE that allows you to create datapacks and resource packs.


 Here is explained how to do it

# Configs

* Almost every aspect of the mod can be toggled or disabled. This is mostly handled by configs.
* To edit these you can either do it manually with a text editor or install the mod _Configured_ to do it from the ingame menu
* All configs are commented with a description that explain what they do so I wont need to explain those here
* With _Configured_ installed you can access the config menu by pressing the "s" button in your esc menu (or turn it on in the configs if its disabled once you get there) or by typing `/supplementaries configured` in chat
* You will find 3 config files in your `/configs` directory, located in your installation folder: `supplementaries-common.toml`, `supplementaries-client.toml` and `supplementaries-registry.toml`. Note that the last 2 have been merged in verisons >1.19

###  Client Configs
* Client contains settings that are client only and mainly related to visuals

### Common Configs
* Common contains most of the logic used by the mod and includes many optional features that are off by default like for example colored blackbords or xp bottling

### Registry Configs
* Registry is used to turn off single blocks and items rather than features


# Texture Pack

As with any other mod you can change the mod textures and models with a texture pack. Here are listed a couple of things you can also do that might not seem obvious:

- Add new Soft Fluid textures in the /soft_fluid folder to then use for your custom fluids definitions that you can add with datapacks
- Add custom models for Wall Lanterns for any of your modded lanterns so that their wall stand will look just like you want. To do so you will simply have to add a model json file and a texture file in your resource pack `/blocks/wall_lanterns` folder. Note that the path of your model json has to match the id of the lantern you want to apply this model for so for example `byg:criptic_lantern` would be in `/blocks/wall_lanterns/byg/criptic_lantern.json`
- Add custom globe colors. To do so head to the `textures/entity/globes/palettes` folder and add a png palette for each
  dimension of your choice. The file name is the dimension id with "." instead of ":", for example
  `twilight_forest.twilight_forest.png`. The png is a strip of 13 colors, read left to right then top to bottom. See the
  `readme.txt` in that folder for what each color is used for

# Datapack

* If you aren't familiar datapacks are a powerful Vanilla tool are a way of exposing in-game internals through an easy to use interface that allows players to change many aspects of the game through simple text (.json) files. Datapacks are the server side equivalent of resource packs
* Making simple datapacks is very easy and if you have never done it there are many tutorials online but in short it's just a matter of creating a folder and fill it up with text files in the right location. Said folder structure can be viewed by looking at the mod builtin datapack. See below.
* The main resource for vanilla datapack is the [official minecraft wiki](https://minecraft.fandom.com/wiki/Data_pack)
* Common tools to add datapacks is either making folders manually and loading them by putting it in the world folder or by using mods such as openloader/global datapacks which allow to have datapacks be loaded per game instea of per world.
* An alternative tool to create datapacks is KubeJs or Craft tweaker. Note that these however only support vanilla objects
* To view the base mod builtin datapack simply open the mod jar with WinRar  and navigate do that data folder or check it out directly [here](https://github.com/MehVahdJukaar/Supplementaries/tree/master/common/src/main/resources/data) on github. You could then directly copy that and create your own datapack starting from it. Remember however to only keep the files you edited there.
* Remember that data files can only contain [a-z,0-9,-,_] characters in their name. Refer to mc wiki for more.
* Here I'll point out the most important data entries that you might want to use to make a datapack for the mod. Note that there are many more.
* Once again to alter any of the following sections you'll need to **make your own datapack**. Another quick way to get started with those is to just download a random one off curseforge and then clean its content.


Vanilla data objects (check official wiki for more in depth explanation):


### Tags
* The mod contains many tags that control alot of its features.
* Tags can be found under `/data/[mod_id]/tags/` in any mod or datapack data folder
* If you want to add entries to one simply include a new tag json file in your datapack with only the new entries. They will get merged. 
* If you want to remove entries you'll have to copy the existing file and set the `replace` property to true
 I'll list here some of the most popular ones and you can check out the entire list by viewing the mod builtin datapack
- `cage_catchable` and `jar_catchable` : determines which mob can go in cages and jars
- `eats_fodder` : a list of animals that will feed on fodder
- `has_way_sign` and `way_sign_destinations` : biomes that can spawn way signs and structures that they point too. Edit these to disable way sign from spawning
* Many other useful tags are available so please do check them out in the mods files

### Recipes and Loot Tables
* This one is obvious but if you've never seen them before just letting you know that recipes and loot tables (from any mod) can be added and configured with datapacks
* By overriding or changing a loot tables you can alter what mobs drops and what is found in chests including stuff
  added by supplementaries. Here to check `/data/[mod_id]/loot_table/` folder

### Worldgen Features
* This one is tricky and i heavily recommend checking out the official wikis. 
* The TLDR to disable a feature or strcture is the following: To disable it you could either overide the tag of biomes where they spawn, override the feature/structure json with a NO-OP one, add an always false forge/fabric load conditions to those jsons. 

Supplementaries unique data objects:

### Villager Trades

* Trades are vanilla data driven trades
* Each trade is a file in `data/[datapackname]/villager_trade/[profession]/[name].json`
* To add the trade to a villager, list it in a tag in `data/minecraft/tags/villager_trade/[profession]/level_[1-5].json`
* The wandering trader uses `data/minecraft/tags/villager_trade/wandering_trader/common.json`
* To remove a trade, remove it from the tag with a tag file that has `replace` set to true
* Take a look at the built-in pack for more examples

Example:

``` json
{
  "wants": {
    "id": "minecraft:emerald",
    "count": {
      "type": "minecraft:uniform",
      "min": 6,
      "max": 11
    }
  },
  "additional_wants": {
    "id": "minecraft:compass"
  },
  "gives": {
    "id": "minecraft:map"
  },
  "given_item_modifiers": [
    {
      "function": "supplementaries:random_adventurer_map"
    }
  ],
  "max_uses": 2,
  "reputation_discount": 0.2,
  "xp": 36
}
```

* `wants` is the item the villager asks for
* `additional_wants` is optional. A second item the villager asks for
* `gives` is the item the villager sells
* `given_item_modifiers` is optional. A list of loot functions applied to the sold item. Supplementaries adds
  `supplementaries:random_adventurer_map` and `supplementaries:wrap_in_present`
* `max_uses` is optional. Default is 4
* `reputation_discount` is optional. Default is 0
* `xp` is optional. Default is 1
* `merchant_predicate` is optional. A loot condition the villager must pass for the trade to show up
* `double_trade_price_enchantments` is optional. Enchantments that double the extra price of an enchanted book
* Maps to a structure use the vanilla `minecraft:exploration_map` loot function

### Trade Sets

* A trade set picks a number of random trades from a tag
* It goes in `data/[datapackname]/trade_set`
* The Red Merchant uses one

Example:

``` json
{
  "amount": 7,
  "random_sequence": "supplementaries:trade_set/red_merchant",
  "trades": "#supplementaries:red_merchant"
}
```

* `trades` is a villager trade tag. The tag goes in `data/[datapackname]/tags/villager_trade`
* `amount` is the number of trades that get picked
* `allow_duplicates` is optional. Default is false
* `random_sequence` is optional. The id of the random sequence used to pick them


### Custom placeable books

* Lets you make any item placeable as a book, and choose how it looks
* You need 2 files: a data file for the item and a resource pack file for the models
* The data file goes in `data/[datapackname]/supplementaries/placeable_books`
* The visuals file goes in `assets/[packname]/placeable_books_visuals`
* Take a look at the built-in pack for more examples

Data file example:

``` json
{
 "item": "minecraft:book",
 "horizontal": true,
 "enchant_power": 0.25,
 "book_visuals": "supplementaries:normal_book"
}
```

* `item` is the item that becomes placeable
* `book_visuals` is the name of the visuals file to use
* `horizontal` is optional. True makes the book lie flat in a pile, false makes it stand up. Default is false
* `enchant_power` is optional. How much the book counts as a bookshelf for enchanting tables. Default is 0

Visuals file example:

``` json
{
 "variants": [
  {
   "item_components": {
    "supplementaries:antique_ink": {}
   },
   "models": [
    {
     "model": "supplementaries:special_models/block/books/book_tattered",
     "color": "brown"
    }
   ]
  },
  {
   "models": [
    {
     "model": "supplementaries:special_models/block/books/book_written",
     "color": "brown"
    }
   ]
  }
 ]
}
```

* The first variant whose `item_components` match the item is used. Leave them out on the last one to catch everything
  else
* `has_components` is optional. A list of component ids the item must have, with any value, like `minecraft:dyed_color`.
  Unlike `item_components` it does not fail if a component does not exist, so it works for components of other mods
* `required_mods` is optional. A list of mod ids that must be loaded for the variant to be used
* `models` is a list. If it has more than one, one is picked for each book in the pile
* `model` is the model of the book
* `color` is optional. A dye color or a hex number. It is used to avoid putting clashing colors next to each other. Also
  the tint of quads with `tintindex` 0
* `color` can also be `{"dyeable_default": "red"}`. Then the tint is the `dyed_color` of the item, and this color if it
  has none
* `neighbor_hue_shift` is optional. How different the color of the book below can be. Lower is pickier. Default is 1
* `has_glint` is optional. Gives the book the enchantment glint

### Map Markers

* Adds custom markers to the map marker system of Moonlight
* The data file goes in `data/[datapackname]/moonlight/map_marker/[id].json`
* The texture goes in `assets/[packname]/textures/map/decorations/[id].png`, where id is the name of the json
* All fields are optional. A bare `{}` file works

``` json
{
  "target_block": {
    "block": "minecraft:tnt",
    "predicate_type": "minecraft:block_match"
  },
  "name": "some text",
  "rotation": 0.6,
  "target_structures": "#minecraft:village",
  "map_color": "0x2c292f"
}
```

* `target_block` is a rule test. Clicking a matching block with a map adds the marker to it
* `target_structures` is a structure, a structure list or a structure tag. The marker is used for maps that lead to
  those structures
* `map_color` is the color of the scribbles on a structure map that uses this marker. Default is 0
* `name` is the text shown for the marker
* `rotation` is how much the marker is rotated. Default is 0

### Soft Fluids

* Soft fluids are the system that Jars and Goblets use
* The data file goes in `data/[datapackname]/moonlight/soft_fluid/[id].json`. The file name is the fluid id
* They have no block form and are not in the fluid registry
* Their base unit is 1 bottle, not 1 bucket
* Take a look at the built-in pack for more examples

Example for a fluid that comes in a modded bottle and bucket:

``` json
{
  "still_texture": "minecraft:block/lava_still",
  "flowing_texture": "minecraft:block/lava_flow",
  "translation_key": "fluid.my_mod.my_soft_fluid",
  "luminosity": 7,
  "tint_method": "no_tint",
  "containers": [
    {
      "filled": [
        "my_mod:my_bottle"
      ],
      "empty": "minecraft:glass_bottle",
      "capacity": 1
    },
    {
      "filled": [
        "my_mod:my_bucket"
      ],
      "empty": "minecraft:bucket",
      "capacity": "BUCKET"
    }
  ],
  "equivalent_fluids": [
    "minecraft:lava"
  ],
  "food": {
    "divider": 1,
    "item": "minecraft:honey_bottle"
  }
}
```

* `still_texture` and `flowing_texture` are the textures of the fluid
* `translation_key` is optional. The name of the fluid
* `luminosity` is optional. Light level from 0 to 15. Default is 0
* `emissivity` is optional. How bright the fluid renders, from 0 to 15. Default is 0
* `color` is optional. The tint color, for example `#42a073`. Default is no color
* `tint_method` is optional. `no_tint`, `flowing` or `still_and_flowing`. `flowing` tints only the flowing texture and
  `still_and_flowing` tints both. They need gray textures. Default is `still_and_flowing`
* `use_texture_from` is optional. The id of a fluid to copy the textures from
* `containers` is optional. A list of items that hold this fluid
* `containers.filled` is a list of the full items
* `containers.empty` is the item left after emptying
* `containers.capacity` is how many units the container holds. It is a number or one of `BOTTLE`, `BOWL`, `BUCKET`,
  `BLOCK`
* `containers.fill_sound` and `containers.empty_sound` are optional sound events
* `equivalent_fluids` is optional. Fluids this converts to when it goes through a faucet into a tank or pipe
* `food` is optional. The item the fluid takes its food properties from. `divider` is how much those properties get
  divided per unit and is optional, default is 1
* `preserved_components_from_item` is optional. A list of item components that stay on the fluid when it is put in a
  container

### Hourglass Dusts

* Sets how the items in an hourglass behave
* The data file goes in `data/[datapackname]/hourglass_dusts`
* Take a look at the built-in pack for more examples

``` json
{
  "items": ["minecraft:blaze_powder"],
  "duration": 277,
  "light_level": 6,
  "texture": "supplementaries:block/hourglass_blaze"
}
```

* `items` is an item, a list of items or an item tag
* `duration` is how long the hourglass runs, in ticks. It must be positive
* `light_level` is optional. Light emitted by the hourglass, from 0 to 15. Default is 0
* `texture` is optional. The texture of the dust
* `ordering` is optional. The lowest value wins when an item is in more than one entry. Must be positive. Default is 0

### Faucet Interactions

* Lets a faucet take a fluid or an item from a block
* The data file goes in `data/[datapackname]/faucet_interactions`
* A file has either `fluid` or `item`

``` json
{
  "target": {
    "predicate_type": "minecraft:block_match",
    "block": "minecraft:bone_block"
  },
  "fluid": {
    "id": "moonlight:water",
    "count": 1
  },
  "replace_with": "minecraft:air"
}
```

* `target` is a rule test for the block the faucet takes from
* `fluid` is a soft fluid stack. Use `item` instead to give an item stack, for example
  `{"id": "minecraft:bone", "count": 1}`
* `fluid.id` is the soft fluid
* `fluid.count` is optional. Default is 1
* `fluid.components` is optional. Component changes for the fluid
* `replace_with` is optional. A block state that replaces the block after taking from it. Default is that the block
  stays

### Flute Songs

* The data files go in `data/[datapackname]/flute_songs`. They add songs to the flute song list. The built-in pack has
  all the existing songs
* To add new ones I advise against doing it manually and instead you can register your noteblocks contraptions ingame using the `/supplementaries record` command
* To do so just type `/supplementaries record start`. This one can also be followed by an instrument list to limit the recording to said instruments.
* Once the song has played just type `/supplementaries record stop [name]` where `[name]` is the file name you want to save it to. Here you also have an optional parameter to speed it up by a certain amount. 
* The recorded song will be saved into your `/recorded_songs` folder in your minecraft installation directory. You can also immediately preview it by playing a flute: after the command is used, they will only play that specific song but only until your reload your game.
* You can now open that file and edit the fields:
  * `name` is the id of the song
  * `notes` is the list of notes
  * `tempo` is optional. Default is 1
  * `credits` is optional. Default is empty
  * `weight` is optional. How often a flute picks the song. Default is 100
* Now the only thing left to do is to add that file to the `flute_songs` folder of your datapack.
* Addotionally you can also convert `MIDI` songs to this format using the `midi_converter.py` script located in that folder in the mod files. Note that the song already needs to have some reasonably sized quantized time interval to play at a reasonable speed ingame
 
### Captured Mobs Properties

* Sets how mobs look and behave when captured by cages and jars
* The data file goes in `data/[datapackname]/catchable_mobs_properties`
* The file named `generic_fish` applies to all fish mobs without their own file

``` json
{
  "owners": [
    "ecologics:firefly"
  ],
  "width_increment": 0.0,
  "height_increment": 0.0,
  "animation": "floating",
  "light_level": 9,
  "render_fluid": "moonlight:honey",
  "loot": {
    "loot_table": "test:my_table",
    "chance": 0.01
  },
  "allowed_in": {
    "cage": {
      "allow": true,
      "only_baby": false
    },
    "jar": {
      "allow": true,
      "only_baby": false
    }
  },
  "tick_mode": "client"
}
```

* `owners` is a list of mob ids. They can be from mods that are not installed
* `width_increment` and `height_increment` make the hitbox bigger inside a container, so the mob renders smaller. Use
  them for mobs whose hitbox does not match their model
* `light_level` is optional. Light emitted by containers with this mob. Default is 0
* `allowed_in` is optional. Allows or blocks the mob in cages and jars. Needs both `cage` and `jar`. Tags are the better
  way to do this
* `allowed_in.*.only_baby` is optional. Default is false
* `fish_index` is optional. If not 0, the mob renders as a 2d fish. The value is the texture index in the "fishies"
  texture. Default is 0
* `animation` is optional. `none`, `land`, `air`, `floating` or `builtin`. `land` and `air` force the mob to render on
  the ground or in the air. `floating` makes it bob up and down. `builtin` is for the hardcoded animations, like the
  slime. Default is `none`
* `tick_mode` is optional and experimental. Lets the mob tick inside containers. `none`, `client`, `server` or `both`.
  Default is `none`
* `render_fluid` is optional. A soft fluid that renders around the mob. Use it for mobs that live in a bucket
* `loot` is optional. Rolls the loot table every tick with that chance. `loot_table` is the id of the table. `chance`
  goes from 0 to 1

### Soap Cleaning

These are found inside `data/[pack namespace]/color_sets` and can define behavior of color sets. mostly used by soap.
Note that these are just overrides as the existing color set logic already groups most items and blocks correctly
automatically.

Example json:

```json
{
  "id": "suppsquared:sack",
  "colors": {
    "default": "supplementaries:sack"
  },
  "replace": false
}
``` 

### Mob Head Shaders

* Gives a screen shader to the player when they wear a mob head or spectate a mob
* The file goes in `assets/[packname]/mob_head_effects`. It is a resource pack folder, not a datapack one
* The shader itself is a post effect file in `assets/[packname]/post_effect`

``` json
{
  "items": [
    "minecraft:piglin_head"
  ],
  "entity_types": [
    "minecraft:piglin",
    "minecraft:piglin_brute"
  ],
  "shader": "supplementaries:glitter"
}
```

* `shader` is the id of the post effect
* `items` is optional. The items that apply the shader when worn. Can be a single item or a list
* `entity_types` is optional. The entities that apply the shader when the player spectates them

### Flower Box Models

* Adds custom models for plants in flower boxes
* The file goes in `assets/[packname]/flower_box_plants`. It is a resource pack folder, not a datapack one
* The item must also be in the tag `supplementaries:flower_box_plantable` or `supplementaries:flower_box_tall_plantable`

``` json
{
  "items": "minecraft:sugar_cane",
  "small_model": "supplementaries:special_models/plants/sugar_cane",
  "big_model": "supplementaries:special_models/plants/simple/sugar_cane"
}
```

* `items` is an item or a list of items
* `small_model` is optional. The model used in normal mode
* `big_model` is optional. The model used in simple mode, for tall plants
