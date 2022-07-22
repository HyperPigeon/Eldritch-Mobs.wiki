Firstly, we'll have to create a JSON file with the same name as the ability we want to create. For the purpose of this tutorial, we'll be making an ability called _Crusher_ that summons an anvil over a target entity. Once you've created the JSON file, you'll want to set the "name" property to "Crusher".

```
{
  "name": "Crusher"
}
```

Next, we'll want to set the type and subtype of our ability. The main type and subtype typically don't have any bearing on the implementation of our ability but can be useful when deciding which activation type to choose. In this example, we'll select `ACTIVE` and `OFFENSIVE` as our main type and subtype respectively. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE"
}
```

Now we need to select which activation type we want our ability to use. Since we have an active ability that will be summoning an anvil over a target, we'll be using `"hasTarget"` as our activation type. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget"
}
```
Since we selected `"hasTarget"` as our activation type, we'll have to set a value for the `cooldown` property. Let's set it to 500 ticks. 

```
{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget",
  "cooldown": 500
}
```

Finally, it's time for us to add the command that will summon an anvil over a mob's target. We'll use `{target}` to signify that this command should be executed at the position of the entity currently being targeted by the mob that has this ability. 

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
