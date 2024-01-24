The result is a parameter that will allow you to create your own rewards for performing actions by the player. For killing monsters, mining blocks, loot chests, fishing. For example, you can make it so that when mining a block, the player receives an item, a command is executed, etc***

## Attribute (Soon)

## Command
The result is a command. Execute the command when issuing the reward

```javascript
{
    type: "Command"
    command: "/time set day"
}
```

## Entity
The result is a creature. Will create a creature when the reward is given

```javascript
{
    type: "Entity"
    entity: "minecraft:bat"
}
```

## GameStages (Soon)

## Item
The result is an item. Will give out the item when giving out the reward
```javascript
type: "Item"
item: {
    id: "minecraft:bow"
    Count: 1b
    tag: {
        Damage: 0
    }
}
```

## Items
The result is objects. Will give out items when giving out a reward
```javascript
type: "Items"
items: [
    {
        item: {
            id: "minecraft:bow"
            Count: 1b
            tag: {
                Damage: 0
            }
        }
    }
    {
        item: {
            id: "minecraft:iron_sword"
            Count: 1b
            tag: {
                Damage: 0
            }
        }
    }
]
```

## LootTable
The result is a loot table. It will give you a loot table with all the conditions for the award
```javascript
{
    type: "LootTable"
    lootTable: "minecraft:entity/cow"
}
```

## MobEffect
The result is an effect. It will give out an effect when giving out a reward
```javascript
{
    type: "MobEffect"
    id: "minecraft:absorption"
    duration: 20
    visible: 1b
    amplifier: 10
    ambient: 0b
    showIcon: 1b
}
```

## Quest (Soon)

## RandomItems (Soon)

```

{
    id: "block_1"
	type: {
		blocks: [
			{
				block: "minecraft:dirt"
			}
		]
		type: "BLOCK"
	}
	lootResults: [
		{
			type: "Command"
			command: "/time set day"
		}
	]
	conditions: [
		{
			side: "entity"
			biome: "minecraft:desert"
			type: "Biome"
		}
	]
}
```