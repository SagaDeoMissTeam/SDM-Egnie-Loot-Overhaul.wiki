Первоначально что вам понадобится если вы создаёте **SNBT** файл. Это Тип.
От него зависит к чему будет применяться модификация лута.
## ENTITY

В него можно поместить список всех существ к которым будет применена модификация лута

```javascript
type: {
     entities: [
        {
	   entity: "minecraft:cow"
        }
     ]
     type: "ENTITY"
}
```

```javascript
type: {
     entities: [
        {
	   entity: "minecraft:cow"
        }
        {
	   entity: "minecraft:sheep"
        }
     ]
     type: "ENTITY"
}
```

## BLOCK

В него можно поместить список всех блоков к которым будет применена модификация лута

```javascript
type: {
    blocks: [
        {
            block: "minecraft:dirt"
        }
    ]
    type: "BLOCK"
}
```

```javascript
type: {
    blocks: [
        {
            block: "minecraft:dirt"
        }
        {
            block: "minecraft:stone"
        }
    ]
    type: "BLOCK"
}
```

## CHEST

В него можно поместить список всех таблиц лута связанных с генерацией лута в сундуках и к ним будет применена модификация лута

[Таблицы лута Minecraft](https://minecraft.fandom.com/ru/wiki/Таблицы_добычи)
```javascript
type: {
    lootTables: [
        {
            table: "minecraft:chests/desert_pyramid"
        }
    ]
    type: "CHEST"
}
```

```javascript
type: {
    lootTables: [
        {
            table: "minecraft:chests/dungeon"
        }
        {
            table: "minecraft:chests/desert_pyramid"
        }
    ]
    type: "CHEST"
}
```

## FISHING
В него можно поместить список всех таблиц лута связанных с рыбалкой и к ним будет применена модификация лута
[Таблицы лута Minecraft](https://minecraft.fandom.com/ru/wiki/Таблицы_добычи)
```javascript
type: {
    lootlist: [
        {
            loot: "minecraft:lootpool"
        }
    ]
    type: "FISHING"
}
```

```javascript
type: {
    lootlist: [
        {
            loot: "minecraft:lootpool"
        }
        {
            loot: "minecraft:lootpool2"
        }
    ]
    type: "FISHING"
}
```

## TABLE
Глобальный тип. О применяется к таблицам лута в приоритете. Что означает что он будет выполняться раньше все. Так же будет полезен если какой-то мод добавляет свою логику для таблиц лута.
```javascript
type: {
    lootlist: [
        {
            loot: "minecraft:chests/desert_pyramid"
        }
    ]
    type: "TABLE"
}
```
```javascript
type: {
    lootlist: [
        {
            loot: "minecraft:chests/desert_pyramid"
        }
        {
            loot: "minecraft:chests/jungle_pyramid"
        }
    ]
    type: "TABLE"
}
```