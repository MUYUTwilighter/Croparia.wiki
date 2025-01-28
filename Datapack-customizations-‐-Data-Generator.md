[< Back to Datapack-customizations](https://github.com/MUYUTwilighter/Croparia/wiki/Datapack-customizations)

Data Generator is a template API to batch-process crops and generate recipes, loot tables and other files related to data pack. By default, there are some Data Generators located at [`packPath`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations)`\generators` (visible after first world-join).

Cropara IF will tried to generate data files via Data Generators in that directory.
 
## Create your own Data Generator

### 1. Create a text file into [`packPath`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations)`\generators`

The file name does not matter, as long as it is located at the correct directory and it is a text file.

### 2. Declare target file location

You need to tell Croparia IF where **every** generated files should be established. To do this, you need to add a `@path` tag at the head of your file.

```
@path=croparia/recipe/example/{name}.json
...
```

You may notice the placeholder `{name}`, which is provided by Croparia IF, we will talk about that later.

### 3. Write data template

Under the line of `@path`, you can define what the generated file is like. By doing so, you probably need **Placeholders** provided by Croparia IF.

You surely can reference or even modify the exported default data generators to create your own data generators. Your changes to the default generators will not be overwritten.

A **Placeholder** is an inline text marker to be replaced or processed when generating target files, they are related to a crop definition. Some of them are static, some of them can be "invoked". Here are all available placeholders:
- `{color}`: An integer presented color value.
- `{color_hex}`: An hex-string of color value, note that it does not have prefix like `0x` nor `#`
- `{croparia}`: The croparia item id to craft the crop seed
- `{croparia_path}`: `{croparia}` without namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{material_type}`: `item` if the material is defined specifically an item, or `tag` if the material is defined a tag.
- `{material}`: The crop material, it could be a tag without `#` or a specific item id. Mainly used for entries like `"item": "example_material"`, usually used along with `{material_type}`.
- `{material_path}`: Crop material without namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{material_taggable}`: Similar to `{material}`, but it could have a `#` if the material is defined a tag.
- `{name}`: The crop name (an id defined by [Crop Definition](), not a display name in Minecraft games)
- `{type}`: Crop type (lowercased)
- `{tier}`: Crop tier
- `{seed}`: Crop seed id
- `{seed_path}`: Crop seed id without namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{fruit}`: Crop fruit id
- `{fruit_path}`: Crop fruit id without namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{crop_block}`: Crop block id
- `{crop_block_path}`: Crop block id without namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{result}`: Specified material item id, which is either specified crop material item or the first item in the crop material tag.
- `{result_count.<integer>}`: A count widget for the item represented by `{result}`. When specified number exceeds the maximum stack size of the item, this will be replaced by that stack size.
- `{result_path}`: `{result}` without name namespace, usually used for `@path` definition as `:` is not allowed in a path.
- `{translation_key}`: Translation key defined by crop definition
- `{translation.<language_name>}`: Custom translation for the specified language name. Note that it is only responsible for custom translations defined in the crop definition.

After this, your generator file should look like this:

```
@path=croparia/recipe/example/{name}.json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "{fruit}"
    }
  ],
  "result": {
    "item": "{result}",
    "count": {result_count.2}
  }
}
```

### 4. [Optional] Other meta tags

There are other optional meta tags to provide controlling features. You should always add those tags at the head of your generator files.

- `@enabaled=<true|false>`: Whether to enable the data generator.
- `@dependency=<modid>`: Only load the data generator when specified mod is loaded
- `@crops=<crop_names>`: Only generate files for specified crops. Note that the value should be crop names divided by `,` like `example, example2`, spacing is tolerated.

## Q&A

### How to modify default data generators?

Croparia IF will try to create default data generators only when they are missing in the generator directory. So your changes to the default data generators will make an effect as long as it's valid.
To disable it, open the generator file, add meta `@enabled=false` or edit `@enabled=true` to `@enabled=false`.

### How to modify the generated data only for only a few crops?

There are situations where users only want to modify data files for only a few crops without influencing other crops. If the amount of related crops is not too much, I recommend that you can define a datapack to do the work, as the generated data by Croparia IF have the lowest priority and can be overloaded easily.

**Since Croparia IF 0.2.2**, DataGenerator API will no longer validate the duplication of `@path` of the data generators, and will execute all generators following such order: Execute all data generator files (ordered by your file system) first, then execute KubeJS definition. Thus, you can meet your need by defining a new data generator following the order of your code. You just need to notice a few points:
- If you were to define via file definitions, make sure the file is below the target generator in your file system.
- Use `@crops` to limit the effect
- You do not need to strictly follow the target overloaded generator unless you want to

### What about files that integrate the crop definitions? (tags, languages)

Sorry, data generators currently does not have that capability to generate files like that. If you want to define new tags, you can use tag generated by Croparia IF:
- `#croparia:crop_seeds`: all crop seeds
- `#c:fruits`: all crop fruits & more
- `#minecraft:crops`: all crop blocks & more