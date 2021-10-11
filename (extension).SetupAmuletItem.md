Extension of: `AmuletEquipmentMaster`

Description:
> Use to do the basic configuration of a AmuletEquipmentMaster object. This does not include the configuation done using [SetupBasicItem](https://github.com/Aidanamite/AssetsLib/wiki/(extension).SetupBasicItem) and [SetupEquipmentItem](https://github.com/Aidanamite/AssetsLib/wiki/(extension).SetupEquipmentItem)

Return Type: `void`

Arguments:` 
* `string EffectAssetName` The type name of a registered effect
* `float SpawnChance (default: 0.2)` The spawn weight of this amulet appearing (from amulet specific spawn rules)
* `bool IsDroppedByBoss (default: false)` If this value is true then it will spawn by boss amulet specific spawn rules
* `bool CanRespawnIfLost (default: false)`

Example:
```
myItem.SetupAmuletItem("MyItemEffect", CanRespawnIfLost: true);
```