The file structure is very simple, there is no difference in the sequence in which you start creating it.
We have several parameters

## id
The ID of the modifier. It can contain both numbers and letters of the English alphabet.
Note that the indicators should not be repeated!
```javascript
id: "myID"
```

## fileName
The file name of your modifier. Due to one peculiarity, the file name will change to the modifier ID and in order to avoid confusion, it was decided to add fileName.
If fileName was set, the file name will match the specified value.
```javascript
fileName: "myFileName"
```

## type
The type of modifier. It determines what the modifier should be applied to.
[LootType](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/EU-LootType)
```javascript
type: {}
```
## conditions
Conditions. All your conditions are stored here and all the magic happens thanks to them. There are a huge number of them and you can create almost any variation of the conditions. [Conditions](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/EU-Conditions)
```javascript
conditions: []
```
## lootResults
The result is subject to the conditions. If it remains empty, the result will be the original object. For example, `minecraft:cow`, if you do not add anything, then the loot from the cow will not fall out until the condition is met. If you do not want to change the original table, then you must add your result. [Result](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/EU-Result)
```javascript
lootResults: [ ]
```

## Example

```javascript

{
    fileName : "block_1"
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