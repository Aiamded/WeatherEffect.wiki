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
## Particles
### enabled: true
### blockabovecheck: true
### aircheck: true
### blocktypes:
  - AIR
### types:
  - FALLING_DUST
### particledata: SAND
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