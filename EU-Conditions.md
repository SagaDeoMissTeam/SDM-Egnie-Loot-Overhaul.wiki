Conditions. This is the main tool in the implementation of your ideas. There are a huge number of them and this list will be updated in the future.
### side
A parameter that many conditions have. Through whom the condition will be checked.
If there are several values
```md
entity - Fulfills a condition on the part of the entity.
player - Fulfills the condition on the part of the player.
function - Use functional conditions. (And, Or, Not)
```
So that you can more easily understand what it is for. For example, the damage condition.
If you want to check the damage to the mob, then use `entity`
If you want to check the damage to the player, then use `player`

## And (Side only Function)
The `and` condition. The condition will be true only if all the conditions containing it are met

```javascript
{
    side: "function"
    type: "And"
    conditions: [
        {
            side: "player"
            biome: "minecraft:test"
            type: "Biome"
        }
    ]
}
```
| Parameter  | Description                               |
|------------|-------------------------------------------|
| type       | Type of condition                         |
| side       | The party to which the condition applies. |
| conditions | List of conditions                        |

## Or (Side only Function)
The `or` condition. The condition will be true only if one of the following conditions is met.

```javascript
side: "function"
type: "Or"
conditions: [ ]
```

| Parameter  | Description                               |
|------------|-------------------------------------------|
| type       | Type of condition                         |
| side       | The party to which the condition applies. |
| conditions | List of conditions                        |

## Not (Side only Function)
The condition is `no'. The condition will be correct if the containing condition is incorrect.

```javascript
{
    side: "function"
    type: "Not"
    conditions: {
        side: "entity"
        type: "EntityInFire"
    }
}
```

## Achievement (Side only Player)
The condition is if the player has an achievement.

```javascript
{
    type: "Achievement"
    side: "player"
    advancement: "minecraft:achievement"
}
```
| Parameter   | Description                               |
|-------------|-------------------------------------------|
| type        | Type of condition                         |
| side        | The party to which the condition applies. |
| advancement | **ID** achievement                        |

## ArmorEquipment (Side Player, Entity)
The condition is if the creature has armor from the list. (The check takes place for full compliance of the list and the equipped armor)
```javascript
{
    side: "player"
    type: "ArmorEquipment"
    items: [{
        item0: "minecraft:item_frame"
    }]
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| items     | The list of required reservations         |

## Biome (Side Player, Entity)
The condition for finding a creature in a particular biome.
```javascript
{
    side: "entity"
    biome: "minecraft:desert"
    type: "Biome"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| biome     | **ID** biome                              |

## BiomeHumidity

## BiomeTemperature (Side Player, Entity)
Biome temperature condition.

```javascript
{
    side: "entity"
    min: 10
    max: 20
    type: "BiomeTemperature"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum temperature.                      |
| max       | Maximum temperature                       |
| side      | The party to which the condition applies. |

```javascript
{
    side: "entity"
    max: 20
    type: "BiomeTemperature"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | The specific temperature value            |
| side      | The party to which the condition applies. |

## CountCurrentBlockAroundEntity (Side Player, Entity)
The condition check the blocks around the creature. If the number of the specified block matches the specified one, then the condition is correct.
```javascript
{
    side: "player"
    zone: 20
    count: 10
    block: "block.minecraft.dirt"
    type: "CountCurrentBlockAroundEntity"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| zone      | Block search radius.                      |
| count     | The number of required blocks             |
| block     | **ID** of block                           |

## CountGrownPlants (Side only Player)
A condition for the number of trees grown in the world.
```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "CountGrownPlants"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "CountGrownPlants"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## SpeedKillEntity
The condition for the high-speed killing of the monster. Time begins to count when a player has dealt damage to a monster. (Time in ticks)
```javascript
{
    side: "entity"
    min: 5
    max: 20
    type: "SpeedKillEntity"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |
```javascript
{
    side: "entity"
    max: 20
    type: "SpeedKillEntity"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## Custom (Side only None) (WIP)
A condition for implementation on KubeJS or CraftTweaker.

```javascript
{
    side: "none"
    id: "0"
    type: "Custom"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| id        | Condition ID                              |
| side      | The party to which the condition applies. |

## DamageSource (Soon)

## Difficult (Side only Player)
The condition of complexity in the world.
* 0 - Peaceful
* 1 - Easy
* 2 - Normal
* 3 - Hard

```javascript
{
    side: "player"
    difficult: 2
    type: "Difficult"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| difficult | ID of the difficulty in the world         |
| side      | The party to which the condition applies. |

## Dimension (Side only Player)
The condition on the dimension.

```javascript
{
    dimension: "minecraft:the_end"
    side: "player"
    type: "Dimension"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| difficult | ID of dimension                           |
| side      | The party to which the condition applies. |

## EntityComboKill (Soon)

## EntityGotDamage(Soon)

## EntityHasEffect (Side Player, Entity)
The condition is on, that is, whether the creature has an effect.
```javascript
{
    side: "entity"
    effects: [{
        effectID: "minecraft:absorption"
    }]
    type: "EntityHasEffect"
}
```
```javascript
{
    side: "entity"
    effects: [
        {
            effectID: "minecraft:absorption"
        }
        {
            effectID: "minecraft:gloving"
        }
    ]
    type: "EntityHasEffect"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| effects   | List of effects                           |
| side      | The party to which the condition applies. |

## EntityInFire (Side Player, Entity)
Condition is the creature on fire.

```javascript
{
    side: "player"
    type: "EntityInFire"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntityInStructure (Side Player, Entity)
The condition for whether the creature is in the structure
```javascript
{
    side: "player"
    type: "EntityInStructure"
    structure: "minecraft:village"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| structure | ID of structure                           |

## EntityIsKillingPlayer (Side Entity)
The condition for whether the creature killed the player
```javascript
{
    side: "entity"
    type: "EntityIsKillingPlayer"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntityIsUnderwater (Side Player, Entity)
The condition for whether the creature is underwater.
```javascript
{
    side: "entity"
    type: "EntityIsUnderwater"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntityOnAir (Side Player, Entity)
The condition is if the creature is in the air
```javascript
{
    side: "entity"
    type: "EntityOnAir"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntityOnBlock (Side Player, Entity)
The condition if the creature is on the block

```javascript
{
    side: "player"
    type: "EntityOnBlock"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntityRide (Side Player, Entity)
The condition for the ride status.

```javascript
{
    side: "entity"
    type: "EntityRide"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntitySeeSky (Side Player, Entity)
The condition for whether a creature sees the sky.

```javascript
{
    side: "player"
    type: "EntitySeeSky"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## EntitySpawnFromSpawner (Soon)

## EntityTimeInStructure (Side Player, Entity)
The condition for the time being in the structure. The time is reset to zero every game day. (Time in ticks)
```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "EntityTimeInStructure"
    structure: "minecraft:village"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| min       | Minimum quantity времени                  |
| max       | The maximum number of времени             |
| structure | ID of structure                           |

```javascript
{
    side: "player"
    max: 20
    type: "EntityTimeInStructure"
    structure: "minecraft:village"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| max       | Required time in the structure            |
| structure | ID структуры                              |

## GameDay (Side only Player)
The condition for the game day.
```javascript
{
    side: "player"
    type: "GameDay"
    min: 10L
    max: 10
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    type: "GameDay"
    max: 10
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | A specific day                            |
| side      | The party to which the condition applies. |

## GameStage (Side only Player)
The condition if the player has a stage
```javascript
{
    side: "player"
    type: "GameStage"
    stage: "myStage"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| stage     | Game Stage                                |
| side      | The party to which the condition applies. |

## Height (Side Player, Entity)
The condition for the height of the creature

```javascript
{
    side: "player"
    type: "Height"
    min: 10
    max: 10
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum height.                           |
| max       | Maximum height                            |
| side      | The party to which the condition applies. |


```javascript
{
    side: "player"
    type: "Height"
    max: 10
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific height                           |
| side      | The party to which the condition applies. |

## ItemInHand (Side Player, Entity)
Condition for the item in hand
* MAIN_HAND
* OFF_HAND

```javascript
{
    side: "player"
    item: {
        id: "minecraft:stone_sword"
        Count: 1b
        tag: {
            Damage: 0
        }
    }
    type: "ItemInHand"
    hand: "MAIN_HAND"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| item      | Item                                      |
| hand      | Hand                                      |

## ItemInInventory (Side Player, Entity)
Condition for an item in the inventory

```javascript
{
    side: "player"
    item: {
        id: "minecraft:stone_sword"
        Count: 1b
        tag: {
            Damage: 0
        }
    }
    type: "ItemInInventory"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| item      | Item                                      |

## ItemInSlot (Side Player)
A condition for an item in a specific slot

```javascript
{
    side: "player"
    item: {
        id: "minecraft:stone_sword"
        Count: 1b
        tag: {
            Damage: 0
        }
    }
    slot: 20
    type: "ItemInSlot"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |
| item      | Item                                      |
| slot      | Slot                                      |

## LightLevel (Side Player, Entity)
The condition for the lighting level

```javascript
{
    min: 10
    max: 10
    side: "player"
    type: "LightLevel"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum height.                           |
| max       | Maximum height                            |
| side      | The party to which the condition applies. |


```javascript
{
    max: 10
    side: "player"
    type: "LightLevel"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific lighting                         |
| side      | The party to which the condition applies. |

## MobsAroundEntity (Side Player, Entity)
A condition for the number of creatures of a given type around a creature

```javascript
{
    side: "player"
    zone: 10
    entityType: "minecraft:bat"
    count: 10
    type: "MobsAroundEntity"
}
```
| Parameter  | Description                               |
|------------|-------------------------------------------|
| type       | Type of condition                         |
| side       | The party to which the condition applies. |
| zone       | Search radius                             |
| count      | Count                                     |
| entityType | ID of entity                              |

## NumberOfCreeperDetonations (Side only Player)
The condition for the number of creeper detonations in the world

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "NumberOfCreeperDetonations"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "NumberOfCreeperDetonations"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## NumberOfSkeletonsKilledByEachOther (Side only Player)
The condition for the number of skeletons killed from skeletons

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "NumberOfSkeletonsKilledByEachOther"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "NumberOfSkeletonsKilledByEachOther"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerClassCondition (Soon)

## PlayerCountBreakBlock (Side only Player)
A condition for how many specific blocks a player has broken

```javascript
{
    side: "player"
    min: 10
    max: 20
    block: "minecraft:dirt"
    type: "PlayerCountBreakBlock"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| block     | ID of block                               |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    block: "minecraft:dirt"
    type: "PlayerCountBreakBlock"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| block     | ID of block                               |
| side      | The party to which the condition applies. |

## PlayerCountOnThisDimension (Side only Player)
The condition for the number of players in the dimension

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountOnThisDimension"
    dimension: "minecraft:the_end"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| dimension | ID of dimension                           |
| side      | The party to which the condition applies. |
```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountOnThisDimension"
    dimension: "minecraft:the_end"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| dimension | ID of dimension                           |
| side      | The party to which the condition applies. |

## PlayerCountOnThisServer (Side only Player)
The condition for the number of players on the server

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountOnThisServer"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| dimension | ID of dimension                           |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountOnThisServer"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerCountSleepingNights (Side only Player)
The condition for the number of nights missed by players through the bed

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountSleepingNights"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountSleepingNights"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerTotemUseOnBattle (Side only Player)
A condition for the number of totems used during the battle.

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerClass (Soon)

## PlayerDeadCount (Side only Player)
The condition for the number of deaths a player has per game in the world

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerDeadCount"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerDeadCount"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerEntityKillCount (Side only Player)
A condition for the number of creatures of a particular type killed in the entire game in the world.

```javascript
{
    side: "player"
    entityType: "minecraft:bat"
    count: 20
    type: "PlayerEntityKillCount"
}
```

| Parameter  | Description                               |
|------------|-------------------------------------------|
| type       | Type of condition                         |
| entityType | ID of entity                              |
| count      | Specific quantity                         |
| side       | The party to which the condition applies. |

## PlayerFood (Side only Player)
The condition for the amount of hunger a player has

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerFood"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerFood"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerFoodEat (Soon)

## PlayerGotDamageOnBattle (Side only Player)
The condition for how much damage the player received during the battle

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerGotDamageOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerGotDamageOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerHaveBed (Side only Player)
Condition does the player have a bed

```javascript
{
    side: "player"
    type: "PlayerHaveBed"
}
```
| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## PlayerHP (Side only Player)
The condition for the amount of player's Health

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerHP"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerHP"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerLevel (Side only Player)
The condition for the player's level

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerLevel"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerLevel"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerPetsKill (Side only Player)
The condition is that the slain creature was killed at the hands of the player's tamed animals

```javascript
{
    side: "player"
    type: "PlayerPetsKill"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## PlayerRideKill (Side only Player)
The condition that the killed creature was killed by the player rider (It can be a horse, a trolley, etc.)

```javascript
{
    side: "player"
    type: "PlayerRideKill"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| side      | The party to which the condition applies. |

## PlayerSequenceKillEntity (Soon)

## PlayerStats (Soon)

## PlayerTotalCountEnchantedItemsUse (Soon)

## PlayerTotemUseOnBattle (Side only Player)
The condition for the number of totems used during the battle

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | Specific quantity                         |
| side      | The party to which the condition applies. |

## PlayerUseItemWithRangeDurability (Soon)
## PlayerUseSequenceItemOnBattle (Soon)
## Quest (Soon)

## RandomNumber (Side only Player)
The condition of a random number

```javascript
{
    side: "player"
    min: 10
    max: 20
    num: 4
    type: "RandomNumber"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum number.                           |
| max       | The maximum number                        |
| num       | The number that should fall out           |
| side      | The party to which the condition applies. |

## RealDate(Side only Player) (WIP)
The condition for the actual date (I don't know why, but what if)

```javascript
{
    date: 1706094492736L
    side: "player"
    type: "RealDate"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| date      | Date in long value as in java             |
| side      | The party to which the condition applies. |

## RealDay (Side only Player)
Condition for a real day in the month

```javascript
{
    side: "player"
    type: "RealDay"
    day: 10
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| day       | Real day (0 - 31) depending on the month  |
| side      | The party to which the condition applies. |

## SpeedKillEntity (Side only Entity)
The condition for the high-speed killing of the creature. (Timer starts as soon as the creature takes damage) (Time in ticks)

```javascript
{
    side: "entity"
    min: 300
    max: 400
    type: "SpeedKillEntity"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity. (Tick)                  |
| max       | The maximum number of       (Tick)        |
| side      | The party to which the condition applies. |

```javascript
{
    side: "entity"
    max: 400
    type: "SpeedKillEntity"
}
```

| Parameter | Description                                 |
|-----------|---------------------------------------------|
| type      | Type of condition                           |
| max       | The amount to which the timer can go (Tick) |
| side      | The party to which the condition applies.   |

## ToolType (Side Player, Entity)
A condition for an item with a specific type in hand

* SWORD
* AXE
* HOE
* PICKAXE
* SHOVEL
* BOW
* CROSSBOW

```javascript
{
    side: "player"
    tireType: "AXE"
    type: "ToolType"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| tireType  | Item Type                                 |
| side      | The party to which the condition applies. |

## Weather (Side only Player)
A condition for the weather. The value is specified in the float value

```javascript
{
    side: "player"
    min: 1.2f
    max: 1.4f
    type: "Weather"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| min       | Minimum quantity.                         |
| max       | The maximum number of                     |
| side      | The party to which the condition applies. |


```javascript
{
    side: "entity"
    max: 1.5f
    type: "SpeedKillEntity"
}
```

| Parameter | Description                               |
|-----------|-------------------------------------------|
| type      | Type of condition                         |
| max       | The significance of the weather           |
| side      | The party to which the condition applies. |
