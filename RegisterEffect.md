Description:
> Can be used to register a MoonlighterEffect class to the effect registry. You will need to use this to setup the behaviours for enchantments, amulets and the like.
      
Returns: `string`
> This return of this is the newly registered effect class's name as a string. This is what you use for anything that requires an effect asset (like enchantments and amulets)
      
Arguments:
> This method only takes a generic type argument. Put the class that you want to register.
>
> Note: the provided type must inherit the MoonligherEffect class
      
Example:
```
AssetLib.AssetLibTools.RegisterEffect<MyEnchantmentEffect>();
```