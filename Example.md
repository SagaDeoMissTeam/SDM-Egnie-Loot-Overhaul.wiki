Example

## All conditions & results
```javascript
{
	lootResults: [
		{
			type: "Command"
			command: "/time set day"
		}
		{
			type: "Entity"
			entity: "minecraft:bat"
		}
		{
			item: {
				id: "minecraft:bow"
				Count: 1b
				tag: {
					Damage: 0
				}
			}
			type: "Item"
		}
		{
			type: "Items"
			items: [{
				item: {
					id: "minecraft:bow"
					Count: 1b
					tag: {
						Damage: 0
					}
				}
			}]
		}
		{
			lootTable: "minecraft:entity/cow"
			type: "LootTable"
		}
		{
			duration: 20
			visible: 1b
			amplifier: 10
			ambient: 0b
			id: "minecraft:absorption"
			type: "MobEffect"
			showIcon: 1b
		}
	]
	id: "V_CI9E6ABL"
	conditions: [
		{
			side: "player"
			advancement: "minecraft:hello"
			type: "Achievement"
		}
		{
			side: "player"
			type: "ArmorEquipment"
			items: [{
				item: "minecraft:item_frame"
			}]
		}
		{
			side: "entity"
			biome: "minecraft:desert"
			type: "Biome"
		}
		{
			side: "entity"
			min: 10
			max: 20
			type: "BiomeTemperature"
		}
		{
			side: "player"
			zone: 20
			count: 10
			block: "block.minecraft.dirt"
			type: "CountCurrentBlockAroundEntity"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "CountGrownPlants"
		}
		{
			side: "entity"
			min: 5
			max: 20
			type: "SpeedKillEntity"
		}
		{
			side: "none"
			id: 0
			type: "Custom"
		}
		{
			side: "player"
			difficult: 2
			type: "Difficult"
		}
		{
			side: "player"
			type: "Dimension"
			dimension: "minecraft:the_end"
		}
		{
			side: "entity"
			effects: [{
				effectID: "minecraft:absorption"
			}]
			type: "EntityHasEffect"
		}
		{
			side: "player"
			type: "EntityInFire"
		}
		{
			side: "player"
			type: "EntityInStructure"
			structure: "minecraft:village"
		}
		{
			side: "entity"
			type: "EntityIsKillingPlayer"
		}
		{
			side: "entity"
			type: "EntityIsUnderwater"
		}
		{
			side: "entity"
			type: "EntityOnAir"
		}
		{
			side: "player"
			type: "EntityOnBlock"
		}
		{
			side: "entity"
			type: "EntityRide"
		}
		{
			side: "player"
			type: "EntitySeeSky"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "EntityTimeInStructure"
			structure: "minecraft:village"
		}
		{
			side: "player"
			max: 10
			type: "GameDay"
		}
		{
			side: "entity"
			type: "GameCurrentDay"
			day: 10L
		}
		{
			side: "player"
			max: 10
			type: "Height"
		}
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
		{
			side: "player"
			max: 10
			type: "LightLevel"
		}
		{
			side: "player"
			zone: 10
			entityType: "minecraft:bat"
			count: 10
			type: "MobsAroundEntity"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "NumberOfCreeperDetonations"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "NumberOfSkeletonsKilledByEachOther"
		}
		{
			side: "player"
			max: 10
			block: "minecraft:air"
			type: "PlayerCountBreakBlock"
		}
		{
			side: "player"
			max: 10
			type: "PlayerCountOnThisDimension"
			dimension: "minecraft:the_end"
		}
		{
			side: "player"
			max: 10
			type: "PlayerCountOnThisServer"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerCountSleepingNights"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerTotemUseOnBattle"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerDeadCount"
		}
		{
			side: "player"
			entityType: "minecraft:bat"
			count: 20
			type: "PlayerEntityKillCount"
		}
		{
			side: "player"
			max: 10
			type: "PlayerFood"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerGotDamageOnBattle"
		}
		{
			side: "player"
			type: "PlayerHaveBed"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerHP"
		}
		{
			side: "player"
			max: 10
			type: "PlayerLevel"
		}
		{
			side: "player"
			type: "PlayerPetsKill"
		}
		{
			side: "player"
			type: "PlayerRideKill"
		}
		{
			side: "player"
			min: 10
			max: 20
			type: "PlayerTotemUseOnBattle"
		}
		{
			side: "player"
			min: 10
			max: 20
			num: 30
			type: "RandomNumber"
		}
		{
			date: 1706102245644L
			side: "player"
			type: "RealDate"
		}
		{
			side: "player"
			type: "RealDay"
			day: 10
		}
		{
			side: "entity"
			min: 300
			max: 400
			type: "SpeedKillEntity"
		}
		{
			side: "player"
			tireType: "AXE"
			type: "ToolType"
		}
		{
			side: "player"
			max: 1.0f
			type: "Weather"
		}
	]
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
}

```