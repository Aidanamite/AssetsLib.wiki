Description:
> Creates and registers an enchantment recipe.
      
Returns: `void`
      
Arguments:
* `EquipmentItemMaster Item` This is the item that the enchantment can be applied to
            
* `StatsModificator StatModifier` Use this to set the amount the enchantment changes the item's stats
            
* `int Cost` This is the gold cost of the enchantment
            
* `List<RecipeIngredient> Ingredients` The list of ingredients used for the recipe
            
* `int MinPlusLevel (default: 0)` The minimum plus level that the recipe is available on
            
* `string EffectAssetName (default: null)` The name of the effect asset that is added to the weapon. Leave as null to not use an effect asset
      
Example:
> the 'myItem' variable referenced is from the 'SetupEquipmentItem' example
>
> the 'stats' variable referenced is from the 'CreateStatModifier' example
>
> the strings used for the 'RecipeIngredient's are the item id names (not their display names)
>
> the effect name used if from the 'RegisterEffect' example (Note: the string MUST be the same as the effect's class name)
```
AssetLib.AssetLibTools.CreateAndRegisterEnchantmentRecipe(
    myItem, stats, 10000,
    new List<RecipeIngredient>{
        new RecipeIngredient("Water Lamp", 2),
        new RecipeIngredient("Inflamable Liquid", 1)
    }, "MyEnchantmentEffect");
```