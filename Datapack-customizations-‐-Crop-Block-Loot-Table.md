[< Back to Datapack-customizations](https://github.com/MUYUTwilighter/Croparia/wiki/Datapack-customizations)

By default, the crop block loot table is located in the data pack location `.../data/croparia/loot_tables/blocks/block_crop_<CropName>.json`

To modify it, you should first create the loot table json file with relative location respectful to the path above.
Then write whatever types of recipe into it, as long as it is valid.

## Example: Modify loot table for `croparia:block_crop_netherite`

### 1. Locate the default recipe path

The crop name for `croparia:block_crop_netherite` is `netherite`, which is the trailing string after `...block_crop_`.
Thus, the loot table path is `.../data/croparia/loot_tables/blocks/block_crop_<CropName>.json`.

### 2. Create the loot table file

### 3. Write the content

The default loot table content should be like this:
```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "croparia:seed_crop_netherite"
        }
      ]
    },
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "croparia:fruit_netherite",
          "conditions": [
            {
              "condition": "minecraft:block_state_property",
              "block": "croparia:block_crop_netherite",
              "properties": {
                "age": "7"
              }
            }
          ]
        }
      ]
    }
  ]
}
```
The loot table format is defined by Minecraft, for more details, you should check Minecraft Wiki