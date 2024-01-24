Initially, what you will need if you create a **SNBT** file. This is the Type.
It depends on what the loot modification will be applied to.
## ENTITY

You can put a list of all the creatures to which the loot modification will be applied in it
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

You can put a list of all the blocks to which the loot modification will be applied in it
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

You can put a list of all loot tables related to loot generation in chests in it and a loot modification will be applied to them

[Loot Tables Minecraft](https://minecraft.fandom.com/wiki/Loot_table)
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
You can put a list of all loot tables related to fishing in it and a loot modification will be applied to 

[Loot Tables Minecraft](https://minecraft.fandom.com/wiki/Loot_table)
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
The global type. O applies to loot tables in priority. Which means that it will be executed before everything. It will also be useful if some mod adds its own logic for loot tables.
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