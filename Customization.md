### 
The mod is highly configurable and includes many ways to customize it. Here is explained how to do it

# Configs

* Almost every aspect of the mod can be toggled or disabled. This is mostly handled by configs.
* To edit these you can either do it manually with a text editor or install the mod Configured to do it from the ingame menu
* With configured installed you can access the config menu by pressing the "s" button in your esc menu (or turn it on in the configs if its disabled once you get there) or by typing `/supplementaries configured` in chat
* You will find 3 config files in your `/configs` directory, located in your installation folder: `supplementaries-common.toml`, `supplementaries-client.toml` and `supplementaries-registry.toml`

###  Client Configs
* Client contains settings that are client only and mainly related to visuals

### Common Configs
* Common contains most of the logic used by the mod and includes many optional features that are off by default like for example colored blackbords or xp bottling

### Registry Configs
* Registry is used to turn off single blocks and items rather than features


# Datapack

* The other way to configure things will be using datapacks. These two are not exclusive and should usually be used together since they both offer control over different aspects of the mod. This goes for all mods and even the base game.
* If you aren't familiar datapacks are a powerful Vanilla tool are a way of exposing in-game internals through an easy to use interface that allows players to change many aspects of the game through simple text (.json) files. Datapacks are the server side equivalent of resource packs
* Making simple datapacks is very easy and if you have never done it there are many tutorials online but in short it's just a matter of creating a folder and fill it up with text files in the right location.
* To view the base mod builtin datapack simply open the mod jar with WinRar and navigate do that data folder. You could then directly copy that and create your own datapack starting from it. Remember however to only keep the files you edited there.
* Here I'll point out the most important data entries that you might want to use to make a datapack for the mod. Note that there are many more

### Tags
* The mod contains many tags that control alot of its features.
* If you want to add entries to one simply include a new tag json file in your datapack with only the new entries. They will get merged. 
* If you want to remove entries you'll have to copy the existing file and set the `replace` property to true
 I'll list here some of the most popular ones and you can check out the entire list by viewing the mod builtin datapack
- `cage_catchable` and `jar_catchable` : determines which mob can go in cages and jars
- `eats_fodder` : a list of animals that will feed on fodder
- `has_way_sign` and `way_sign_destinations` : biomes that can spawn way signs and structures that they point too. Edit these to disable way sign from spawning

### Recipes and Loot Tables
* This one is obvious but if you've never seen them before just letting you know that recipes and loot tables (from any mod) can be added and configured with datapacks

### Map Markers
* This section allows one to register new custom map markers to the Custom Map Marker system that the mod adds
* To do so simply add a simple json file that contains a resource location id in the `map_markers` folder.
* Additionally you can add a block predicate to specify which block that marker belongs to
* If you for example would want to add a to TNT blocks you would add something like this:
`a
b
b
d`
> {
>   "id": "supplementaries:tnt",
>   "target_block": {
>     "block": "minecraft:tnt",
>     "predicate_type": "minecraft:block_match"
>   }
> }
* You will also have to provide a texture for it to use. This can be added in your resource pack under supplementaries/textures/map/[id], where id is the  id path that you previously used (in this example would be `tnt`)
* Once this is done clicking with a map on a tnt block will place that marker on it
