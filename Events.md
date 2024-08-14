# PSPlayerGrandSkillPointEvent

`import mods.modutils.passiveskilltree.events.PSPlayerGrandSkillPointEvent;`

```ts
event.getPlayerSkillPoints() as int
```

***

```ts
event.getGrandSillPoint() as int
```

***

```ts
event.setPlayerSkillPoints(int points) as void
```

***

```ts
event.setGrandSillPoint(int points) as void
```

| value             | isGetter | isSetter | type            |    
|-------------------|----------|----------|-----------------| 
| playerSkillPoints | true     | true     | `int`           |
| getGrandSillPoint | true     | true     | `int`           |
| player            | true     | false    | `player/entity` |

***

# PSPlayerLearnSkillEvent

`import mods.modutils.passiveskilltree.events.PSPlayerLearnSkillEvent;`

```ts
event.getPassiveSkill() as PassiveSkill
```

| value             | isGetter | isSetter | type            |    
|-------------------|----------|----------|-----------------| 
| passiveSkill      | true     | false    | `PassiveSkill`  |
| player            | true     | false    | `player/entity` |

***

# PSPlayerResetSkillEvent
`import mods.modutils.passiveskilltree.events.PSPlayerResetSkillEvent;`

| value             | isGetter | isSetter | type            |    
|-------------------|----------|----------|-----------------| 
| player            | true     | false    | `player/entity` |
