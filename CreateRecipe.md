Description:
> Creates a Recipe object. Use for the [RegisterBlacksmithRecipeSet](https://github.com/Aidanamite/AssetsLib/wiki/RegisterBlacksmithRecipeSet) and [RegisterWitchRecipeSet](https://github.com/Aidanamite/AssetsLib/wiki/RegisterWitchRecipeSet) methods
      
Returns: `Recipe`
      
Arguments:
* `ItemMaster CraftedItem` The item specified is the result of the recipe
            
* `List<RecipeIngredient> Ingredients` The list of ingredients used for the recipe
            
* `int Cost` This is the gold cost of the recipe
            
* `int MinPlusLevel (default: 0)` The minimum plus level that the recipe is available on
            
* `bool IsPriceFixed (default: true)` The game may adjust the recipe's price based on several factors if this is set to false.
              
* `int SortingIndex (default: Int32.MaxValue)` Used to sort the list of recipes in a recipe set
            
* `bool UnlockedAtStart (default: true)` If true the recipe will be already unlocked
      
Example:
```
var recipe = AssetLib.AssetLibTools.CreateRecipe(
    myItem,
    new List<RecipeIngredient>{
        new RecipeIngredient("White Stone", 2),
        new RecipeIngredient("Hardened Steel", 4),
        new RecipeIngredient("Fabric", 2)
    }, 100000, SortingIndex: 0);
```