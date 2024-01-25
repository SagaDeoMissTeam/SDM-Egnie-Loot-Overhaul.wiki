Результат или же Result - это параметр, который позволит Вам создавать свои награды за выполнение действий игроком. За убийство монстров, добычу блоков, лутания сундуков, рыбалки. Скажем, Вы можете сделать так, чтобы при добычи блока игрок получал предмет выполнялась команда и т.д.
***

## Attribute (Soon)

## Command
Результат - команда. Выполнит команду при выдаче награды:

```javascript
{
    type: "Command"
    command: "/time set day"
}
```

## Entity
Результат - существо. Создаст существо при выдаче награды:

```javascript
{
    type: "Entity"
    entity: "minecraft:bat"
}
```

## GameStages (Soon)

## Item
Результат - предмет. Выдаст предмет при выдаче награды:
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
Результат - предметы. Выдаст предметы при выдаче награды:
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
Результат - таблица лута. Выдаст таблицу лута со всеми условиями при получении награды:
```javascript
{
    type: "LootTable"
    lootTable: "minecraft:entity/cow"
}
```

## MobEffect
Результат - эффект. Выдаст эффект при выдаче награды:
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