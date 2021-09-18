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

### enabled: true
### blockabovecheck: true
### name: ENTITY_HORSE_BREATHE
### pitch: 0.25
### radius: 15
### volume: 0.2
### chance: 50

### enabled: false
### blockabovecheck: true
### entities-spawned-loggings: true
### entities:
  - ZOMBIE
  - SKELETON
### NBT:
  ### CanPickUpLoot:
    ### data: 1
    ### datatype: int
  ### NoAi: 0
### groundcheck:
  ### enabled: true
  ### depth: 10
### groundtypes:
  - SAND
  - RED_SAND
### aircheck:
  ### enabled: true
  ### height: 5
### blocktypes:
  - AIR
  - CAVE_AIR
### radius: 10
### chance: 1