[<- Back to Datapack-customizations](https://github.com/MUYUTwilighter/Croparia/wiki/Datapack-customizations)

By default, the crop seed recipe is located in the data pack location `.../data/croparia/recipes/crafting/seed/<CropName>.json`

To modify it, you should first create the recipe json file with relative location respectful to the path above.
Then write whatever types of recipe into it, as long as it is valid.

## Example: Modify recipe for `croparia:seed_crop_netherite`

### 1. Locate the default recipe path

The crop name for `croparia:seed_crop_netherite` is `netherite`, which is the trailing string after `...seed_crop_`.
Thus, the recipe path is `.../data/croparia/recipes/crafting/seed/netherite.json`.

### 2. Create the recipe file

### 3. Write the content

The default recipe content should be like this:
```json
{
  "type": "minecraft:crafting_shaped",
  "key": {
    "C": {
      "item": "croparia:croparia5"
    },
    "M": {
      "item": "minecraft:netherite_ingot"
    },
    "S": {
      "tag": "c:seeds"
    }
  },
  "pattern": [
    "MSM",
    "SCS",
    "MSM"
  ],
  "result": {
    "item": "croparia:seed_crop_netherite",
    "count": 1
  }
}
```

Note that you **DO NOT NEED TO** use the same recipe type unless you want to.
