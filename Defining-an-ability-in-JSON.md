Firstly, we'll have to create a JSON file with the same name as the ability we want to create. For the purpose of this tutorial, we'll be making an ability called _Crusher_ that summons an anvil over a target entity. Once you've created the JSON file, you'll want to set `name` to "Crusher".

```
{
  "name": "Crusher"
}
```

Next, we'll want to set the `type` and `subtype` of our ability. The main type and subtype typically don't have any bearing on the implementation of our ability but can be useful when deciding which activation type to choose. In this example, we'll select `ACTIVE` and `OFFENSIVE` as our `type` and `subtype` respectively. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE"
}
```

Now we need to select which `activationType` we want our ability to use. Since we have an active ability that will be summoning an anvil over a target, we'll be using `"hasTarget"` as our `activationType`. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget"
}
```
Since we selected `"hasTarget"` as our `activationType`, we'll have to set a value for the `cooldown` property. Let's set it to 500 ticks. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget",
  "cooldown": 500
}
```

Finally, it's time for us to set the command that will summon an anvil over a mob's target. We'll use `{target}` to signify that this command should be executed at the position of the entity currently being targeted by the mob that has this ability. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget",
  "cooldown": 500,
  "command": "execute at {target} run setblock ~ ~10 ~ anvil replace"
}
```
Now we have our very own custom ability! But how do we add it to our game? The process isn't actually that complicated. All we need to do is go to the datapacks folder of our Minecraft world and create a new data pack. In our new data pack, we'll want to place our `crusher.json` file in `data/eldritch_mobs/ability`.



---

