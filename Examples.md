Predicates can be in two places, in the *model file* or in the `assets/minecraft/overrides` folder, but in most cases it's recommended to use the second one, mainly for better organization and because that it makes your pack more compatible with other packs. Item predicates goes to `.../item/<item_id.json>` and armor goes to `.../armor/<armormaterial_layer.json>`. Now let's look at some examples!


## La Baguette
**This file is the `overrides/item/bread.json`, and replaces the bread model with the `la_baguette` model when it named *La Baguette*.**

The `overrides` is the start of file, in it is the `predicates` which basically are the conditions, in this case the `name` is that, if the `predicate` is true than it will applies the `example:la_baguette` model from the `model` tag.
```json
{
    "overrides": [
        {
          "predicate": {
            "name": "La Baguette"
          },
          "model": "example:la_baguette"
        }
    ]
}
```
Example is from [ViaBackwards-Plus](https://modrinth.com/resourcepack/viabackwards+) as an Easter egg by bangetto



## BroadSword
**Names also can have regex like formatting.**

If the `name` uses regex formatting at the start and end of it has to be an `/` symbol, if you want to use something like `/.../i` [which means that the text can be upper and lowercase too] you can do it like `/(?i).../`. Here we also have an `(.)*` starting and ending which means that words can be put around it.
```json
{
"overrides": [
    {
        "predicate": {
            "name": "/(?i)(.)*broadsword(.)*/"
        },
        "model": "item/diamond_broadsword"
    }
]
}
```
Example is from [Variant Armory](https://modrinth.com/resourcepack/variantarmory) by WordSalad & bangetto


## Crown
**You can override armor too!**

This is file here is `overrides/armor/gold_layer_1.json` which predicate the name, and it's important to remember that armor is on 2 separate layers. 1 for the helmet and chest plate and 2 for the leggings and boots.
```json
{
    "overrides": [
        {
            "predicate": {
                "name": "Crown"
            },
            "texture": "easteregg:textures/crown-layer"
        }
    ]
}
```
Example is from [ViaBackwards-Plus](https://modrinth.com/resourcepack/viabackwards+) as an Easter egg by bangetto


## Arrow Quiver
**You can also detect the count of the items**

In this example if there's 16 or more arrows in one stack than it gone a change the model to the `minecraft:item/arrow_quiver`
```json
{
  "overrides": [
    {
      "predicate": {
        "count": ">=16"
      },
      "model": "minecraft:item/arrow_quiver"
    }
  ]
}
```
Example is from [Stellar Tweaks](https://modrinth.com/resourcepack/stellar-tweaks) by StardustSys


## Painting Preview
**Same id, but different NBT thingy!**

This is `overrides/item/painting.json`, here we check the NBT data of the painting to predicate which painting it is. If you want to do NBT based predictions I recommend using a mod like [NBT Tooltip](https://modrinth.com/mod/nbttooltip), but you can make really cool packs considering that a lot of Items in Minecraft are almost the same just with a diferent NBT data.
```json
{
    "overrides": [
        {
            "predicate": {
                "nbt": {
                    "EntityTag": {
                      "variant": "minecraft:burning_skull"
                    }
                  }
            },
            "model": "item/paint/burning_skull"
        }
  ]
}
```
Example is from [What Painting I'm Looking At?](https://modrinth.com/resourcepack/what-painting-im-looking-at) by bangetto