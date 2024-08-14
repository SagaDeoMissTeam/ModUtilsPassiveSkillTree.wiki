`import crafttweaker.api.entity.type.player.Player;`

```ts
Player.removeSkill(skillId as ResourceLocation) as void

myPlayer.removeSkill(<resource:minecraft:someid>);
```

***

```ts
Player.getPlayerSkills() as List<PassiveSkill>

myPlayer.getPlayerSkills();
```

| value        | isGetter | isSetter | type                 |    
|--------------|----------|----------|----------------------| 
| playerSkills | true     | false    | `List<PassiveSkill>` |

***

```ts
Player.getAllSkills() as List<ResourceLocation>

myPlayer.getAllSkills();
```

***

```ts
Player.getSkillPoints() as int

myPlayer.getSkillPoints();
```

```ts
Player.setSkillPoints(int count) as void

myPlayer.setSkillPoints(10);
```

| value       | isGetter | isSetter | type  |    
|-------------|----------|----------|-------| 
| skillPoints | true     | true     | `int` |

***

```ts
Player.isTreeReset() as bool

myPlayer.isTreeReset();
```

| value       | isGetter | isSetter | type   |    
|-------------|----------|----------|--------| 
| isTreeReset | true     | false    | `bool` |

***

```ts
Player.resetTree() as void

myPlayer.resetTree();
```

***

```ts
Player.setTreeReset(bool value) as void

myPlayer.setTreeReset(true);
```

| value     | isGetter | isSetter | type   |    
|-----------|----------|----------|--------| 
| treeReset | false    | true     | `bool` |

***