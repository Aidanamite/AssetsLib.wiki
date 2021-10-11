Description:
> Fetches an image from your mod's embedded resources using its file name.
  
Returns: `Texture2D`
      
Arguments:
* `string filename` This is the name of an image file in your project's embedded resources
            
* `int width` The width of the image you're loading (in pixels)
            
* `int height` The height of the image you're loading (in pixels)
            
Example:
> The "MyItem.png" refers to an embedded resource under the same name
```
Texture2D image = AssetLib.AssetLibTools.LoadImage("MyItem.png",32,32);
```