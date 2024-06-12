In some cases, you might want to prevent certain mobs from being spawned with specific abilities. For example, you might not Creepers to spawn with the 'Cloaked' ability that renders them invisible. 

To do you, we'll have to create a new JSON file in `<your datapack folder>/data/eldritch_mobs/ability_blacklist` named after the ability that we want to blacklist certain mobs from being able to acquire. For the purposes of this tutorial, we'll be calling our file `cloaked.json`. After doing this, we'll want to set our `name` property to `"cloaked"`. 

```
{
 "name": "Cloaked"
}

```

Now to blacklist creepers from using this ability. To do this, we'll want to set the value of `entities` to a JSON array with `minecraft:creeper` inside it. 


```
{
 "name": "Cloaked",
 "entities": ["minecraft:creeper"] 
}

```

Now just add `cloaked.json` to `/data/eldritch_mobs/ability_blacklist` and creepers should no longer spawn with the Cloaked ability! 

