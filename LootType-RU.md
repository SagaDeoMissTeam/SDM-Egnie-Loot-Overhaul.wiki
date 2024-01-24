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
            table: "minecraft:chest/dungeon"
        }
    ]
    type: "CHEST"
}
```

```javascript
type: {
    lootTables: [
        {
            table: "minecraft:chest/dungeon"
        }
        {
            table: "minecraft:chest/dungeon2"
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