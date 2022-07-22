Firstly, we'll have to create a JSON file with the same name as the ability we want to create. For the purpose of this tutorial, we'll be making an ability called _Crusher_ that summons an anvil over a target entity. Once you've created the JSON file, you'll want to set the "name" property to "Crusher".

```
{
  "name": "Crusher"
}
```

Next, we'll want to set the type and subtype of our ability. We can select `ACTIVE` or `PASSIVE` for our main type, and `OFFENSIVE` or `DEFENSIVE` for our subtype. The main type and subtype typically don't have any bearing on the implementation of our ability but can be useful when deciding which activation type to choose. In this example, we'll select `ACTIVE` and `OFFENSIVE` as our main type and subtype respectively. 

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