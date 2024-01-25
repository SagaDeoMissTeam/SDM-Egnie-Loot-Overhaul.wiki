Структура файла очень простая, в какой последовательности Вы начнёте её создавать не имеет никакой разницы.

У нас есть несколько параметров:

## id
Индификатор модификатора. Он может содержать как цифры, так и буквы английского алфавита.
Замечу, что индикаторы не должны повторяться!
```javascript
id: "myID"
```

## fileName
Имя файла Вашего модификатора. Из-за одной особенности имя файла будет меняться на ID модификатора, и во избежание путаницы было решено добавить fileName.
Если fileName был задан, то имя файла будет соответствовать заданному значению.
```javascript
fileName: "myFileName"
```

## type
Тип модификатора. По нему определяется, к чему стоит применять модификатор. 
[LootType](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/RU-LootType)
```javascript
type: {}
```
## conditions
Условия. Здесь хранятся все Ваши условия, и благодаря им и происходит вся магия. Их есть огромное множество, и Вы сможете создать чуть ли не любую вариацию условий. [Conditions](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/RU-Conditions)
```javascript
conditions: []
```
## lootResults
Результат при соблюдении условий. Если останется пустым, то результатом будет исходный объект. К примеру `minecraft:cow`, если Вы ничего не добавите, то лут из коровы не будет выпадать, до тех пор пока условие не будет выполнено. Если Вы не хотите изменять исходную таблицу, то должны добавить свой результат. [Result](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/RU-Result)
```
lootResults: [ ]
```

## Example

```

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