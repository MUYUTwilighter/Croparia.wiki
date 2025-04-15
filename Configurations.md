[< Back to Home](Home)

The config file is located at `.../{GameDir}/config/croparia.json`.

The properties are as follows:
- `cropPath`: Where the crop definition file is located, default `crops`
- `packPath`: Where the auto-generation folder is located, default `config/croparia`
- `dumpPath`: The path to export files, including crop definition, recipes, etc.
- `autoReload`: Auto-reload on every world loaded. Default: `true`
- `override`: If true, Croparia IF will try to delete all the files under `packPath` before generating files. Default: `true`
- `fruitUse`: Enable fruit items to generate the material by use them on the block. Default: `true`
- `infusor`: Enable infusor functionality. Default: `true`
- `ritual`: Enable ritual stand functionality. Default: `true`
- `blacklist`: Blacklist for crop names, if a crop with name in the list, it will not be registered. You can use `@modid` to disable all crops derived from a specified mod. Default: [] (empty)

If you want to configure blacklist for `croparia:horn_plenty` and `croparia:midas_hand`, use datapack to update the corresponding tags:
- (item) `#croparia:horn_plenty_blacklist`: food that `croparia:horn_plenty` cannot summon
- (block) `#croparia:midas_hand_immune`: blocks that `croparia:midas_hand` cannot be make an effect
- (entity type) `#croparia:midas_hand_immune`: entity types that `croparia:midas_hand` cannot be make an effect