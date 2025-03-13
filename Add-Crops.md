[< Back to Home](https://github.com/MUYUTwilighter/Croparia/wiki)

Croparia IF allows you to define new crops that can grow customized materials.

You can either use [the Dalarion way](https://www.curseforge.com/minecraft/mc-mods/croparia) or follow the steps above to create your own crop.

KubeJS is also an option to add crops, see also [KubeJS support - Add Crops](https://github.com/MUYUTwilighter/Croparia/wiki/KubeJS-support-%E2%80%90-Add-Crops).

**Notice: Your changes to the custom crops will only be effective after the game reboot.**

## I. Quick-generation with Commands

Since Croparai IF 0.2.6, you can quickly create a customized crop definition via command.

![image](https://github.com/user-attachments/assets/961996df-dfdf-41b2-97b0-1c3be9a3d5e7)

As the image shows, take the material item in your main hand, and the croparia item (which indicates the tier of the crop) in your off hand.

Then, type in command
- (For client local) `/croparia create <color> [type] [name]`
- (For server, same effect if in single player mode) `/cropariaServer create <color> [type] [name]`

Argument `<color>`, which indicates the color of the crop, is mandantory, and should be a heximal number with prefix `0x`. `[type]` (default to `crop`) and `[name]` (default to path name of the material ID) are optional.

If the command successfully executed, a json file will be generated in the [`cropPath`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations), and you need to reboot the game to make it effective.

![image](https://github.com/user-attachments/assets/28eeefb5-53d5-4ab4-8333-e546354ebe80)

You can click on the path shown in the chatbox to open the json file, and modify whatever you need following [instructions below]( #II. Text-based Crop Definition)

If the result shows "Duplicated crop...Try another name?", that means there's existing crop definition with the same name, or a duplicated file is in your [`cropPath`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations).

![image](https://github.com/user-attachments/assets/20030de7-19a8-445a-bc43-b3d81cdce7c9)

Before you fix it, please make sure whether there is an existing crop that already meets your need. If not, click on the "try another name" in the former result, then use another name until no more duplication.

## II. Text-based Crop Definition

### 1. Know your material

You first need to know which item the crop is going to grow.

To know this, you need to get the ID of the item. By using `F3 + H` in game, you will activate the advanced information for items, where the item ID is display in your inventory. Then try to manually copy it.

What's more, you can also use item tag (the one with `#` on the front) of the material. But please be noticed: if you use item tag to define material, the crop will only grow the first item matching the item tag.

Format:
```json
{
  ...
  "material": "modid:id_here" // Add a hash tag if it is an item tag
  ...
}
```
### 2. Define the crop id

Due to Minecraft registry rules, Croparia IF need you to provide a name as the id of the crop to generate corresponding items and blocks.
The format of an id should be like `example`, which is the Minecraft identifer format but you should not declare namespace.

```json
{
  ...
  "name": "crop_id"
  ...
}
```

### 3. Know your tier

The tier of a crop defines the tier of the croparia to craft the seeds. Usually, higher tier will make it harder to craft.

By default, the tier is set to 1.

Format:
```json
{
  ...
  "tier": 3
  ...
}
```

### 4. Know the color

You need to define the color of the crop so that Croparia IF can help you generate the appearance of the corresponding seeds, fruit and crop block.

Format:
```json
{
  ...
  "color": "0x8B8B8B"
  ...
}
```

### 5. [Suggested] Dependencies

You are recommended to declare the mod dependencies, so that Croparia IF will only try to load the crop definition if the mod dependencies matches.

Format:
```json
{
  ...
  "dependencies": [
    ["first", "mod", "set"],
    ["second", "mod", "set"]
  ]
  ...
}
```
Notice: The inner list returns true as long as any mod inside is loaded, the outer list returns true if only all the sub lists returns true.

### 6. [Optional] Crop Type

Crop type is a template to define the models (i.e. "shapes") and textures of corresponding items and blocks. By default, the crop type is `crop`

Other available types:
- `animal`
- `crop`
- `food`
- `monster`
- `nature`

Format:
```json
{
  ...
  "type": "animal"
  ...
}
```

### 7. [Optional] Know the translation key

By default, Croparia IF will generate a translation key `crop.croparia.{crop name}` for the crop with default English result. If you want to use existing translation key, simply use it.

Format:
```json
{
  ...
  "translationKey": "item.modid.item"
  ...
}
```

### 8. [Optional] Customized tranlations

If there is not a existing translation key, or you do not want to use it, you can provide customized translations with following format:
```json
{
  ...
  "translations": {
    "en_us": "My translation result",
    "zh_cn": "自定义的翻译结果"
  }
  ...
}
```

### 9. Create the crop file

By default, you should create an json file at `.../{GameDir}/crops/<filename>.json`

With all the steps above, the whole file (if all the optional field are set) should looks like this:
```json
{
  "name": "crop_id",
  "material": "material_item_id:here",
  "type": "crop",
  "tier": 3,
  "translationKey": "item.modid.item",
  "color": "0x8b8b8b",
  "translations": {
    "en_us": "My translation result",
    "zh_cn": "自定义的翻译结果"
  }
}
```

Restart the game and your crop should now be present!