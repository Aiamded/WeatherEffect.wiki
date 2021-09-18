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
> Check if there's a non-empty (impassable) block.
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
### delta-y: 2
### delta-z: 2
### speed: 0
### count: 4
### radius: 5
### force: true
### chances: 100

### enabled: true
### blockabovecheck: true
### types:
  - 2
  - 15
### duration: 60
### amplifier: 1
### isambient: false
### effectparticle: false
### chance: 100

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