Extension of: `ItemMaster`

Description:
> Sets the chest spawn conditions of the item. These new conditions will override the default ones and any previous overrides set

Return Type: `void`

Arguments:
* `SpawnWeight weightData` This is the data set specificying the new spawn weights for the different contexts. See: [SpawnWeight](https://github.com/Aidanamite/AssetsLib/wiki/SpawnWeight)

Example:
```
myItem.OverrideChestSpawns(myItemSpawnData);
```