[< Back to Datapack-customizations](https://github.com/MUYUTwilighter/Croparia/wiki/Datapack-customizations)

By default, the crop fruit to material recipe is located in the data pack location `.../data/croparia/recipes/crafting/material/<CropName>.json`

To modify it, you should first create the recipe json file with relative location respectful to the path above.
Then write whatever types of recipe into it, as long as it is valid.

## Example: Modify recipe for `croparia:fruit_netherite`

### 1. Locate the default recipe path

The crop name for `croparia:seed_crop_netherite` is `netherite`, which is the trailing string after `...seed_crop_`.
Thus, the recipe path is `.../data/croparia/recipes/crafting/material/netherite.json`.

### 2. Create the recipe file

### 3. Write the content

The default recipe content should be like this:
```json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "croparia:fruit_netherite"
    }
  ],
  "result": {
    "item": "minecraft:netherite_ingot",
    "count": 2
  }
}
```

Note that you **DO NOT NEED TO** use the same recipe type unless you want to.
