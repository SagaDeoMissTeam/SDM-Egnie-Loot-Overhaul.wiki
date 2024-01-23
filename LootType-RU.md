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
        {
            block: "minecraft:stone"
        }
    ]
    type: "BLOCK"
}
```