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
Now we have our very own custom ability! But how do we add it to our game? The process isn't actually that complicated. All we need to do is go to the datapacks folder of our Minecraft world and create a new data pack. In our new data pack, we'll want to place our `crusher.json` file in `<your datapack folder>/data/eldritch_mobs/ability`.

---

Here's a description of every key in Custom Ability JSON Format:

`name`, string: Name of the ability.

`type`, AbilityType: Primary type of an ability, there are two different types -
* `ACTIVE`: typically used when the ability has a target and/or a cooldown
* `PASSIVE`: when the ability is applied to the entity whenever they attack, take damage, give damage, die, and tick.

`subType`, AbilitySubType: Secondary type of the ability, can either be `OFFENSIVE` or `DEFENSIVE`

`activationType`, string: Determines when the ability will be used. There are six accepted values -
* `hasTarget`: activates when mob w/ the ability has a specific target and the ability is off cooldown
  * target selectors:
    * `{target}`: used when you want the ability execute at the target
    * `{self}`: used when you want the ability to execute at the ability's owner
* `onAttack`: activates when mob w/ the ability attacks an entity
  * target selectors:
    * `{target}`: used when you want the ability to execute at the mob being attacked
    * `{self}`: used when you want the ability to execute at the ability's owner
* `onDamage`: activates when mob w/ the ability is damaged
  * target selectors:
    * `{self}`: used when you want the ability to execute at the ability's owner
    * `{attacker}`: used when you want the ability to execute at the attacker
* `onDamageToTarget`: activates when mob w/ the ability damages another entity
  * target selectors:
    * `{self}`: used when you want the ability to execute at the ability's owner
    * `{target}`: used when you want the ability to execute at the entity that was just damaged
* `onDeath`: activates when mob w/ the ability dies
  * target selectors:
    * `{self}`: used when you want the ability to execute at the ability's owner
    * `{target}`: used when you want the ability to execute at the entity that was just damaged
* `tick`: activates every tick the mob w/ the ability is alive
  * target selectors:
    * `{self}`: used when you want the ability to execute at the ability's owner

`command`, string: command that will execute when the ability is activated, can use above target selectors in lieu of usual target selectors for greater precision.  

