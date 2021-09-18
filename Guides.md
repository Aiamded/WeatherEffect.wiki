# enabled-list:
> Anything keys below it are called effect name. You can put as many as you want!!
## sandstorm:
> This is the effect name it can be anything.
### ticks: 1
> How many ticks will these modules run at? The example above is every 1 tick. And 20 ticks is 1 second.
### attempts: 2
> This is how many times the modules will re-run. For example: On every one tick, all modules within this effect
### weathertypes:
  - rain
> When should all the modules in this effect run? Example above is when its raining. Valid values are: `rain` `clear` `thunder`
### biomescheck: true
> Valid values are: `true` `false`. Whether to check for biomes player is in.
### biomes:
  - minecraft:badlands
> List of biomes to let the modules run when player is in the specified biomes. You can press F3 in game and see the biome name. 

> Example: overworld:frozen_redwood_forest.
## particle:
> This is the particle module for this effect name. As states above we have sandstorm.
### enabled: true
> Whether to turn on this module?
### blockabovecheck: true
> Check if there's a non-empty (impassable) block. Wouldn't want to get to have sand particles inside your house... Just Saying!
### aircheck: true
> Whether to check whether particles spawning is inside a material specified below
### blocktypes:
  - AIR
> Particles can spawn in AIR, if you want it to spawn from leaves and create a falling blossom effect you can set it to leaves block.

> List of materials click this link [Materials Name](https://papermc.io/javadocs/paper/1.17/org/bukkit/Material.html)
### types: 
- FALLING_DUST
> Particles type you can find use this [particles name](https://papermc.io/javadocs/paper/1.17/org/bukkit/Particle.html)as your reference.

> Randomly select particle name from the list to spawn.
### particledata: SAND
> Extra Particle Data, use for particles like DUST, FALLING_DUST, VIBRATION, COLOR_TRANSITIION_DUST.

> Confirmed working with FALLING_DUST. For its particledata is [Materials Name](https://papermc.io/javadocs/paper/1.17/org/bukkit/Material.html).

> Leave it empty if you do use other particle types.
### delta-x: 2
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### delta-y: 2
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### delta-z: 2
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### speed: 0
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### count: 4
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### radius: 5
> Random spawn particles within radius from the player location. In this example 5 blocks.
### force: true
> [Particle Wiki](https://minecraft.fandom.com/wiki/Commands/particle#Arguments)
### chances: 100
> Chance of whether the particle spawn. Depending on skylight level 0-15. If skylight level is 15 and chance 100 the particle will spawn. Lower light level will decrease the chance by 1/15. 

> Only works when `aircheck: false`

## effect:
> This is the effect module for this effect name. As states above we have sandstorm.
### enabled: true
> Wether to enable this module
### blockabovecheck: true
> Check if there's a non-empty (impassable) block. Wouldn't want to get freezing inside your warm house... Would you?
### types:
  - 2
  - 15
> This is potion effect id you can find them [here.](https://mcreator.net/wiki/potion-effect-ids)

> It will randomly select from the list.
### duration: 60
> Self-Explainatory, effect duration...
### amplifier: 1
> Self-Explainatory, amplifier...
### isambient: false
> Just turn this off...
### effectparticle: false
> Whether the potion effect given to player show its particle?
### chance: 100
> Chance of players getting this effect.

## sound:
> Sound module for this effect name. As states above we have sandstorm.
### enabled: true
> Whether to enable this module.
### blockabovecheck: true
> Check if there's a non-empty (impassable) block. Wouldn't want to hear wind sound inside your house.
### name: ENTITY_HORSE_BREATHE
> Sound name you can find list [here.](https://papermc.io/javadocs/paper/1.17/org/bukkit/Sound.html)
### pitch: 0.25
> This is how fast or slow the sound plays at. So 1 is normal, 2 is twice faster. lower will be slower.
### radius: 15
> At how many radius will the sound play at a random location from the player.
### volume: 0.2
> How loud you want that sound to be...
### chance: 50
> Whether playing sound succeed or not.
## summon:
> Summoning Entities module for this effect name. As states above we have sandstorm.
### enabled: false
> Wether to enable this module or not.
### blockabovecheck: true
### entities-spawned-loggings: true
### entities:
  - ZOMBIE
  - SKELETON
> List of entities from which the module will randomly select from.

> You can find the name of the entities [here.](https://papermc.io/javadocs/paper/1.17/org/bukkit/entity/EntityType.html)
### NBT:
> Not enabled from config yet but you still need NBT API plugin to use this plugin.
  ### CanPickUpLoot:
> Example not yet implemented yet. Exist in config but does nothing and safely can be removed.
    ### data: 1
> Example not yet implemented yet. Exist in config but does nothing and safely can be removed.
    ### datatype: int
> Example not yet implemented yet. Exist in config but does nothing and safely can be removed.
  ### NoAi: 0
> Example not yet implemented yet. Exist in config but does nothing and safely can be removed.

### groundcheck:
> Should Entity Spawning find a ground to spawn at?
  ### enabled: true
> If ground checking should be enabled or not.
  ### depth: 10
> It select a random location within player radius. And from that location at how many blocks below should it find a ground?
### groundtypes:
  - SAND
  - RED_SAND
> What kind of material the entities can spawn on.
### aircheck:
> Whether to check for specified blocks above the location when it successfully finds a ground.
  ### enabled: true
> Whether checking for air is enabled.
  ### height: 5
> At how many blocks it needs to check above for materials specified below.
### blocktypes:
  - AIR
  - CAVE_AIR
> These materials inside this list will be counted as valid blocks for aircheck.

> You can set COB_WEB if you want entities to spawn inside the cobweb. 

> Or for Drowns you can put WATER into the blocktypes. So it can spawn inside the water only.
### radius: 10
> Spawning radius from the current player location.
### chance: 1
> Chance of spawning the entities.