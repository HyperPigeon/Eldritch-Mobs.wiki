Firstly, we'll have to create a JSON file with the same name as the ability we want to create. For the purpose of this tutorial, we'll be making an ability called _Crusher_ that summons an anvil over a target entity. Once you've created the JSON file, you'll want to set the "name" property to "Crusher".

`{
  "name": "Crusher",
  "type": "ACTIVE",
  "subtype": "OFFENSIVE",
  "activationType": "hasTarget",
  "cooldown": 500,
  "command": "execute at {target} run setblock ~ ~10 ~ anvil replace"
}`
