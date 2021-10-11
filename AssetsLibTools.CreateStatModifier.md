Description:
> Use to create a StatsModificator object. Helpful when creating equipment items
      
Returns: `StatsModificator`
      
Arguments:
* `int Health (default: 0)` Amount to increase max health
            
* `int Defence (default: 0)` Amount to increase defence (Note: vanilla max player defence is 20)
            
* `int Speed (default: 0)` Amount to increase player speed
            
* `int MeleeDamage (default: 0)` Amount to increase player melee damage
            
* `int RangedDamage (default: 0)` Amount to increase player ranged damage
      
Example:
```
var stats = AssetLib.AssetLibTools.CreateStatModifier(Defence: 5, MeleeDamage: 1000);
```