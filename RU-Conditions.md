Условия. Это основной инструмент в реализации Ваших идей. Их существует огромное количество, и в будущем этот список будет пополняться.

### side
Параметр, который есть у многих условий. Через него будет проверяться условие.
Если несколько значений:
```md
entity - Выполняет условие со стороны существа.
player - Выполняет условие со стороны игрока.
function - Используют функциональные условия. (И, или, нет)
```
Чтобы Вы могли легче понять для чего нужны она. К примеру условие нанесение урона.
Если Вы хотите проверить нанесение урона мобу, то используйте `entity`
Если Вы хотите проверить нанесение урона игроку, то используйте `player`

## And (Side only Function)
Условие `и`. Условие будет верно только в том случае, если все содержащиеся условия будут выполнены.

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
| Параметр   | Описание                               |
|------------|----------------------------------------|
| type       | Тип условия                            |
| side       | Сторона, к которой применяется условие |
| conditions | Список условий                         |

## Or (Side only Function)
Условие `или`. Условие будет верно только в том случает, когда одно из содержащих условий будет выполнено.

```javascript
side: "function"
type: "Or"
conditions: [ ]
```

| Параметр   | Описание                               |
|------------|----------------------------------------|
| type       | Тип условия                            |
| side       | Сторона, к которой применяется условие. |
| conditions | Список условий                         |

## Not (Side only Function)
Условие `нет`. Условие будет верное, если содержащие условия будет неверно.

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
Условие если у игрока будет достижение.

```javascript
{
    type: "Achievement"
    side: "player"
    advancement: "minecraft:achievement"
}
```
| Параметр    | Описание                               |
|-------------|----------------------------------------|
| type        | Тип условия                            |
| side        | Сторона, к которой применяется условие |
| advancement | **ID** достижение                      |

## ArmorEquipment (Side Player, Entity)
Условие, если у существа есть броня из списка. (Проверка происходит на полное соответствие списка и экипированной брони)
```javascript
{
    side: "player"
    type: "ArmorEquipment"
    items: [{
        item0: "minecraft:item_frame"
    }]
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |
| items    | Список необходимой брони               |

## Biome (Side Player, Entity)
Условие нахождение существа в конкретном биоме.
```javascript
{
    side: "entity"
    biome: "minecraft:desert"
    type: "Biome"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |
| biome    | **ID** биома                           |

## BiomeHumidity

## BiomeTemperature (Side Player, Entity)
Условие температуры биома.

```javascript
{
    side: "entity"
    min: 10
    max: 20
    type: "BiomeTemperature"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальная температура                |
| max      | Максимальная температура               |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "entity"
    max: 20
    type: "BiomeTemperature"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное значение температуры        |
| side     | Сторона, к которой применяется условие |

## CountCurrentBlockAroundEntity (Side Player, Entity)
Условие проверяет блоки вокруг существа. Если количество заданных блоков соответствует указанному, то условие верное. 
```javascript
{
    side: "player"
    zone: 20
    count: 10
    block: "block.minecraft.dirt"
    type: "CountCurrentBlockAroundEntity"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона к которой применяется условие  |
| zone     | Радиус поиска блоков                   |
| count    | Количество нужных блоков               |
| block    | **ID** блока                           |

## CountGrownPlants (Side only Player)
Условие на количество выращенных деревьев в мире.
```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "CountGrownPlants"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие  |

```javascript
{
    side: "player"
    max: 20
    type: "CountGrownPlants"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное количество                  |
| side     | Сторона, к которой применяется условие |

## SpeedKillEntity
Условие скоростного убийства монстра. Время начинает считаться, когда игрок нанёс урон монстру. (Время в тиках)
```javascript
{
    side: "entity"
    min: 5
    max: 20
    type: "SpeedKillEntity"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие |
```javascript
{
    side: "entity"
    max: 20
    type: "SpeedKillEntity"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное количество                  |
| side     | Сторона, к которой применяется условие |

## Custom (Side only None) (WIP)
Условие для реализации на KubeJS или CraftTweaker.

```javascript
{
    side: "none"
    id: "0"
    type: "Custom"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| id       | Идентификатор условия                  |
| side     | Сторона, к которой применяется условие |

## DamageSource (Soon)

## Difficult (Side only Player)
Условие сложности в мире:
* 0 - Мирная
* 1 - Лёгкая
* 2 - Средняя
* 3 - Сложная

```javascript
{
    side: "player"
    difficult: 2
    type: "Difficult"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| difficult | ID сложности в мире                    |
| side      | Сторона, к которой применяется условие |

## Dimension (Side only Player)
Условие на измерении.

```javascript
{
    dimension: "minecraft:the_end"
    side: "player"
    type: "Dimension"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| difficult | ID измерения                           |
| side      | Сторона, к которой применяется условие |

## EntityComboKill (Soon)

## EntityGotDamage(Soon)

## EntityHasEffect (Side Player, Entity)
Условие на, то есть ли у существа эффект.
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

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| effects  | Список эффектов                        |
| side     | Сторона, к которой применяется условие |

## EntityInFire (Side Player, Entity)
Условие горит ли существо.

```javascript
{
    side: "player"
    type: "EntityInFire"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntityInStructure (Side Player, Entity)
Условие на то, находится ли существо в структуре
```javascript
{
    side: "player"
    type: "EntityInStructure"
    structure: "minecraft:village"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |
| structure | ID структуры                           |

## EntityIsKillingPlayer (Side Entity)
Условие на то, убивало ли существо игрока
```javascript
{
    side: "entity"
    type: "EntityIsKillingPlayer"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntityIsUnderwater (Side Player, Entity)
Условие на то, находится ли существо под водой
```javascript
{
    side: "entity"
    type: "EntityIsUnderwater"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntityOnAir (Side Player, Entity)
Условие на то если существо в воздухе
```javascript
{
    side: "entity"
    type: "EntityOnAir"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntityOnBlock (Side Player, Entity)
Условие если существо на блоке

```javascript
{
    side: "player"
    type: "EntityOnBlock"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntityRide (Side Player, Entity)
Условие на статус езды.

```javascript
{
    side: "entity"
    type: "EntityRide"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntitySeeSky (Side Player, Entity)
Условие на то видит ли существо небо.

```javascript
{
    side: "player"
    type: "EntitySeeSky"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |

## EntitySpawnFromSpawner (Soon)

## EntityTimeInStructure (Side Player, Entity)
Условие на время нахождение в структуре. Время обнуляется каждый игровой день. (Время в тиках)
```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "EntityTimeInStructure"
    structure: "minecraft:village"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |
| min       | Минимальное количество времени         |
| max       | Максимальное количество времени        |
| structure | ID структуры                           |

```javascript
{
    side: "player"
    max: 20
    type: "EntityTimeInStructure"
    structure: "minecraft:village"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |
| max       | Необходимое время в структуре          |
| structure | ID структуры                           |

## GameDay (Side only Player)
Условие на игровой день.
```javascript
{
    side: "player"
    type: "GameDay"
    min: 10L
    max: 10
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    type: "GameDay"
    max: 10
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретный день                        |
| side     | Сторона, к которой применяется условие |

## GameStage (Side only Player)
Условие, если у игрока будет этап

```javascript
{
    side: "player"
    type: "GameStage"
    stage: "myStage"
}
```

## Height (Side Player, Entity)
Условие на высоту существа

```javascript
{
    side: "player"
    type: "Height"
    min: 10
    max: 10
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальная высота                     |
| max      | Максимальная высота                    |
| side     | Сторона к которой применяется условие  |


```javascript
{
    side: "player"
    type: "Height"
    max: 10
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретная высота                      |
| side     | Сторона, к которой применяется условие |

## ItemInHand (Side Player, Entity)
Условие на предмет в руке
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

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |
| item     | Предмет                                |
| hand     | Рука                                   |

## ItemInInventory (Side Player, Entity)
Условие на предмет в инвентаре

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

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |
| item     | Предмет                                |

## ItemInSlot (Side Player)
Условие на предмет в конкретном слоте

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

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| side     | Сторона, к которой применяется условие |
| item     | Предмет                                |
| slot     | Слот                                   |

## LightLevel (Side Player, Entity)
Условие на уровень освещения

```javascript
{
    min: 10
    max: 10
    side: "player"
    type: "LightLevel"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальная высота.                    |
| max      | Максимальная высота                    |
| side     | Сторона, к которой применяется условие |


```javascript
{
    max: 10
    side: "player"
    type: "LightLevel"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретная высота                      |
| side     | Сторона, к которой применяется условие |

## MobsAroundEntity (Side Player, Entity)
Условие на количество существ заданного типа вокруг существа

```javascript
{
    side: "player"
    zone: 10
    entityType: "minecraft:bat"
    count: 10
    type: "MobsAroundEntity"
}
```
| Параметр   | Описание                               |
|------------|----------------------------------------|
| type       | Тип условия                            |
| side       | Сторона, к которой применяется условие |
| zone       | Радиус поиска                          |
| count      | Количество                             |
| entityType | ID существа                            |

## NumberOfCreeperDetonations (Side only Player)
Условие на количество детонаций крипера в мире

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "NumberOfCreeperDetonations"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "NumberOfCreeperDetonations"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное количество                  |
| side     | Сторона, к которой применяется условие |

## NumberOfSkeletonsKilledByEachOther (Side only Player)
Условие на количество убитых скелетов от скелетов

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "NumberOfSkeletonsKilledByEachOther"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество.                |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "NumberOfSkeletonsKilledByEachOther"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное количество                  |
| side     | Сторона, к которой применяется условие |

## PlayerClassCondition (Soon)

## PlayerCountBreakBlock (Side only Player)
Условие на то, сколько игрок сломал конкретных блоков

```javascript
{
    side: "player"
    min: 10
    max: 20
    block: "minecraft:dirt"
    type: "PlayerCountBreakBlock"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| block    | ID блока                               |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    block: "minecraft:dirt"
    type: "PlayerCountBreakBlock"
}
```
| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Конкретное количество                  |
| block    | ID блока                               |
| side     | Сторона, к которой применяется условие |

## PlayerCountOnThisDimension (Side only Player)
Условие на количество игроков в измерении

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountOnThisDimension"
    dimension: "minecraft:the_end"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество                 |
| max       | Максимальное количество                |
| dimension | ID Измерения                           |
| side      | Сторона, к которой применяется условие |
```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountOnThisDimension"
    dimension: "minecraft:the_end"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| dimension | ID Измерения                           |
| side      | Сторона, к которой применяется условие |

## PlayerCountOnThisServer (Side only Player)
Условие на количество игроков на сервере

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountOnThisServer"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество                |
| max       | Максимальное количество                |
| dimension | ID Измерения                           |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountOnThisServer"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerCountSleepingNights (Side only Player)
Условие на количество пропущенных игроками ночей (через кровать)

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerCountSleepingNights"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество                 |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerCountSleepingNights"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerTotemUseOnBattle (Side only Player)
Условие на количество использованных во время битвы тотемов

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество                 |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerClass (Soon)

## PlayerDeadCount (Side only Player)
Условие на количество смертей у игрока за игру в мире

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerDeadCount"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество                 |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerDeadCount"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerEntityKillCount (Side only Player)
Условие на количество убитых существ конкретного типа за всю игру в мире

```javascript
{
    side: "player"
    entityType: "minecraft:bat"
    count: 20
    type: "PlayerEntityKillCount"
}
```

| Параметр   | Описание                               |
|------------|----------------------------------------|
| type       | Тип условия                            |
| entityType | ID существа                            |
| count      | Конкретное количество                  |
| side       | Сторона, к которой применяется условие |

## PlayerFood (Side only Player)
Условие на количество голода у игрока

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerFood"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество.                |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerFood"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerFoodEat (Soon) 

## PlayerGotDamageOnBattle (Side only Player)
Условие на то, сколько игрок получил урона во время битвы

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerGotDamageOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество.                |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerGotDamageOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerHaveBed (Side only Player)
Условие, есть ли у игрока кровать

```javascript
{
    side: "player"
    type: "PlayerHaveBed"
}
```
| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |

## PlayerHP (Side only Player)
Условие на количество здоровья игрока

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerHP"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество.                |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerHP"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerLevel (Side only Player)
Условие на уровень игрока

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerLevel"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество.                |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerLevel"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerPetsKill (Side only Player)
Условие на то, что убитое существо было убито от рук прирученных животных игрока

```javascript
{
    side: "player"
    type: "PlayerPetsKill"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |

## PlayerRideKill (Side only Player)
Условие на то, что убитое существо было убито игроком наездником (Это может быть лошадь, вагонетка и т.д.)

```javascript
{
    side: "player"
    type: "PlayerRideKill"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| side      | Сторона, к которой применяется условие |

## PlayerSequenceKillEntity (Soon)

## PlayerStats (Soon)

## PlayerTotalCountEnchantedItemsUse (Soon)

## PlayerTotemUseOnBattle (Side only Player)
Условие на количество использованных во время битвы тотемов

```javascript
{
    side: "player"
    min: 10
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное количество.                |
| max       | Максимальное количество                |
| side      | Сторона, к которой применяется условие |

```javascript
{
    side: "player"
    max: 20
    type: "PlayerTotemUseOnBattle"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| max       | Конкретное количество                  |
| side      | Сторона, к которой применяется условие |

## PlayerUseItemWithRangeDurability (Soon)
## PlayerUseSequenceItemOnBattle (Soon)
## Quest (Soon)

## RandomNumber (Side only Player)
Условие случайного числа

```javascript
{
    side: "player"
    min: 10
    max: 20
    num: 4
    type: "RandomNumber"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| min       | Минимальное число                      |
| max       | Максимальное число                     |
| num       | Число которое должно выпасть           |
| side      | Сторона, к которой применяется условие |

## RealDate(Side only Player) (WIP)
Условие на реальную дату (Не знаю зачем, ну, а вдруг)

```javascript
{
    date: 1706094492736L
    side: "player"
    type: "RealDate"
}
```

| Параметр  | Описание                               |
|-----------|----------------------------------------|
| type      | Тип условия                            |
| date      | Дата в long значение как в java        |
| side      | Сторона, к которой применяется условие |

## RealDay (Side only Player)
Условие на реальный день в месяце

```javascript
{
    side: "player"
    type: "RealDay"
    day: 10
}
```

| Параметр | Описание                                       |
|----------|------------------------------------------------|
| type     | Тип условия                                    |
| day      | Реальный день (0 - 31) в зависимости от месяца |
| side     | Сторона, к которой применяется условие         |

## SpeedKillEntity (Side only Entity)
Условие на скоростное убийство существа. (Таймер стартует как только существо получит урон) (Время в тиках)

```javascript
{
    side: "entity"
    min: 300
    max: 400
    type: "SpeedKillEntity"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество  (Tick)         |
| max      | Максимальное количество       (Tick)   |
| side     | Сторона, к которой применяется условие |

```javascript
{
    side: "entity"
    max: 400
    type: "SpeedKillEntity"
}
```

| Параметр  | Описание                                        |
|-----------|-------------------------------------------------|
| type      | Тип условия                                     |
| max       | Количество до которого может идти таймер (Tick) |
| side      | Сторона к которой применяется условие           |

## ToolType (Side Player, Entity)
Условие на предмет с конкретным типом в руке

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

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| tireType | Тип предмета                           |
| side     | Сторона, к которой применяется условие |

## Weather (Side only Player)
Условие на погоду. Значение указывается в float формате

```javascript
{
    side: "player"
    min: 1.2f
    max: 1.4f
    type: "Weather"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| min      | Минимальное количество                 |
| max      | Максимальное количество                |
| side     | Сторона, к которой применяется условие |


```javascript
{
    side: "entity"
    max: 1.5f
    type: "SpeedKillEntity"
}
```

| Параметр | Описание                               |
|----------|----------------------------------------|
| type     | Тип условия                            |
| max      | Значение погоды                        |
| side     | Сторона, к которой применяется условие |
