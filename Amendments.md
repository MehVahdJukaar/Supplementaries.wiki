# Amendments

This section is dedicated to the **Amendments mod** (get it [here](https://legacy.curseforge.com/minecraft/mc-mods/amendments))
The reason why its wiki is being kept here is purely practical.

Following will be a list of features divided by block to which they have been added


## Lanterns

* Vanilla and modded lanterns can now be placed on walls!
* Wall lanterns are animated with actual physics and will swing if they are hit by an entity
* Animation and fancy renderer can be disabled and replaced with a static block model in the config. This could give a very slight fps boost (this option is also always on when looking at them at a certain distance)
* Lanterns will have a unique animation when in first or third person
* Works with any modded lantern and is controlled by a tag
* Ceiling lanterns can fall if their support is broken


## Cauldrons

* Can store ANY liquid
* Can be used to Mix Potions and Dyes
* When clicked on will attempt to craft the item in your hand with the liquid they contain
* Have improved animations with splash and bubble particles when falling on as well as missing sounds
* When holding water or a potion can Boil if they have a heat source below
* Boiling cauldrons can inflict boiling damage
* Stepping into a splash or lingering potion cauldron will apply that potion
* Improved model with Translucency and Ambient Occlusion
* Can be used to brew stews. Just throw the correct ingredients into a boiling water cauldron
* Water can be dyed bedrock style. Dyed water can be mixed too
* Will connect to fences
* Potion cauldrons have their own texture
* Dripstone fills lava cauldrons one layer at a time, like water (off by default)


## Lecterns

* When holding a Book and Quill will have a new GUI that adds a Quill button and an Ink Well button
* Click on the Ink Well to cycle between available font colors
* Click on the Quill to cycle between available fonts
* Can now interact with hoppers!
 

## Hanging Signs

* Can hold any item on both their faces
* Can also display a banner patterns (requires Supplementaries)
* When attached to walls will swing with physics!
* Will display a visual connection when attached to fence, walls or similar blocks
 

## Jukeboxes

* Now visually show the disc they are playing
* They come with new and improved model
* Disc show will also spin while it's playing
* Works with ANY disc, modded or not

## Carpets
* Can be placed on Slabs
* Can be placed on Stairs
* Same goes for moss carpets


## Cakes

* Can be stacked by placing two ontop of eachother. Works with ANY cake
* Vanilla cakes can also be rotated
* Can be eaten from any side
 

## Lilypads

* Can have any block placed on them
* This works by making them occupy the block below, turning them into a waterlogged block
* Will revert back when the block is removed
* Can be made to work with any lilypad (feedback needed)
 

## Mob Heads

* Can be stacked. Works with ANY skull in any combination
* Can have candles placed ontop
* Candle will leave a wax overlay on the skull
* You can put more than one candle on each
 

## Bell Chain Ringing

* One can now interact with a set of chains or ropes attached to the bottom of a bell. Doing so will ring the bell itself
* Bells will also visually connect to those chains and ropes.


## Brewing Stands

* Now will have their potion bottles colored according to what they are holding
 

## Banners &  Pots

* Can be placed on ceilings


## Tripwire Hook

* Can hold tools when you shift click on one

## Fire Charges

* Can be thrown! They also have gravity now
* Adds Dragon Charges, a dragon breath version of them
* Dispensers shoot these instead of blaze charges
* Fireballs have their own explosion particles and set stuff on fire on hit
* Can optionally be deflected by punching them

## Projectiles

* Snowballs, fireballs and charges render in 3D and tumble in the air
* Supplementaries slimeballs are 3D too
* Snowballs leave a trail of snowflakes
* Environmental mud balls can be 3D too (off by default)
* Ghast and dragon fireballs leave a particle trail
* Snowballs freeze entities they hit
* Dragon breath particles are now emissive
* Crossbows show the color of loaded tipped arrows

## Signs

* Have a pixel consistent model and texture. Also renders way faster since they are a block model now
* Sign text is a bit brighter so it's easier to read
* Fences, walls, panes and bars connect to wall signs attached to them

## Fences

* Connect to walls, panes and iron bars
* Wooden fences connect to nether brick fences

## Torches

* Set mobs on fire when you hit them with one
* Also works from the offhand when attacking with a sword (off by default)
* Held torches can show a little flame on top (off by default)
* Torches and lanterns have a unique holding animation. Same for Supplementaries candle holders

## Held Containers

* Picked up items go into the bundle, shulker box or modded container you hold in your offhand (configurable)
* Can be blacklisted with the `amendments:held_pickup_blacklist` tag

## Misc

* Hotbar selected slot animates to its new position
* Bubble columns go up through copper grates and similar blocks
* Treading water animationn when on the water surface, preveiting vanilla jump in water from surface jank
* Villager trade buttons style now matches other vanilla ones
* Campfire smoke stops if there's a solid block above it (off by default)
* Blocks can be dyed by clicking on them with dye (off by default)
* Riding entities don't suffocate (off by default)
* Experimental settings warning is skipped when creating or loading a world
* Pets following you teleport along with you right away (ender pearls, chorus fruit, /tp)
* Smart pickup despawn: mobs that pickup items will despawn and drop their item after a while. Can improve performance
* Axolotl buckets show the color of the axolotl inside. Turned off when Quark is installed since it does the same
