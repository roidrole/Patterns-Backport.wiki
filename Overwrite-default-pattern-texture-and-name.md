0. Make a resource pack or download a resource loader
1. Add the item model.

The game will try to access assets/patternbanners/models/item/pattern/[pattern_name].json for an item model. This is the model you should add to your resource pack/loader. The default item model from this mod all have the same format. You can find an example [here](https://github.com/roidrole/Patterns-Backport/blob/master/src/main/resources/assets/patternbanners/models/item/pattern/creeper.json)

2. Add the item texture.

Assuming you followed the canvas linked above, you should add the texture in assets/patternbanners/textures/items/pattern/[pattern_name].png. To create it, I recommend using the texture in assets/patternbanners/textures/items/pattern.png as a working canvas. You can find it [here](https://github.com/roidrole/Patterns-Backport/blob/master/src/main/resources/assets/patternbanners/textures/items/pattern.png)

3. Add custom name

Localization key is patternbanners.pattern.[pattern_name].name. Fallback capitalizes the name and uses it as localized name


Note : the name used by the mod is the one in the mapping category in the config