## Adding an entity type to the group of allowed entities

Not all mobs are buffable by default. In order for it to be possible for a mob to become Elite/Ultra/Eldritch, we'll need to overwrite `allowed.json` in `<your datapack folder>/data/eldritch_mobs/tags/entity_types/allowed.json`

You can copy the default version of `allowed.json` below and add your desired entity types to the list of values. 

```
{
  "values": [
    "minecraft:zombie",
    "minecraft:skeleton",
    "minecraft:creeper",
    "minecraft:blaze",
    "minecraft:drowned",
    "minecraft:elder_guardian",
    "minecraft:endermite",
    "minecraft:evoker",
    "minecraft:ghast",
    "minecraft:guardian",
    "minecraft:husk",
    "minecraft:illusioner",
    "minecraft:magma_cube",
    "minecraft:ravager",
    "minecraft:shulker",
    "minecraft:silverfish",
    "minecraft:slime",
    "minecraft:stray",
    "minecraft:vex",
    "minecraft:vindicator",
    "minecraft:witch",
    "minecraft:wither_skeleton",
    "minecraft:zombie_villager",
    "minecraft:hoglin",
    "minecraft:zoglin",
    "minecraft:wolf",
    "minecraft:fox",
    "minecraft:iron_golem",
    "minecraft:snow_golem",
    "minecraft:enderman",
    "minecraft:spider",
    "minecraft:cave_spider",
    "minecraft:piglin",
    "minecraft:zombified_piglin",
    "minecraft:polar_bear",
    "minecraft:llama",
    "minecraft:bee",
    "minecraft:panda",
    "minecraft:ender_dragon",
    "minecraft:wither",
    "minecraft:piglin_brute",
    "minecraft:pillager",
    "minecraft:phantom",
    "minecraft:zombie_villager",
    "minecraft:axolotl",
    "minecraft:warden"
  ]
}
```
## Adding an entity type to the group of blacklisted entities

If you want to prevent a specific entity type from becoming an Elite/Ultra/Eldritch mob, we'll need to overwrite `blacklist.json` in `<your datapack folder>/data/eldritch_mobs/tags/entity_types/blacklist.json`.

You can copy the default version of `blacklist.json` below and add your undesired entity types to the list of values. 

```
{
  "values": [

  ]
}
```