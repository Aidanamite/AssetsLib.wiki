Description:
> Sets the chest spawn conditions of the item. These new conditions will override the default ones and any previous overrides set

Return Type: `void`

Arguments:
* `SpawnWeight weightData` This is the data set specificying the new spawn weights for the different contexts

Example:
> the 'myItem' variable referenced is from the 'SetupBasicItem' example
```
myItem.OverrideChestSpawns(myItemSpawnData);
```