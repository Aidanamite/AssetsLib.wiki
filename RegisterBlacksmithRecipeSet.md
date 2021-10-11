Description:
> Registers a recipe to the blacksmith's crafting menu.
      
Returns: `void`
      
Arguments:
* `string Id` The recipe set id name. Unused as far as I can tell but probably best to keep it unique
            
* `Recipe... Recipes` The one or more 'Recipe' objects in this recipe set
      
Example:
> the 'recipe_1' and 'recipe_2' are variables each containing a Recipe object
```
AssetLib.AssetLibTools.RegisterBlacksmithRecipeSet("MyItem", recipe_1, recipe_2);
```