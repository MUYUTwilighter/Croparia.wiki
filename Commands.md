[< Back to Home](https://github.com/MUYUTwilighter/Croparia/wiki)

Since 0.2.0-pre-2, Croparia IF has provided commands to debug the crops.

## Client commands

Client commands only uses data from the client locally, it may not reflect the same data from the server.

- `croparia crop`: Display the crop information about the item you hold or the block you are looking at
- `croparia crop {name}`: Display the crop information matching the given name
- `croparia dump`: Dump all crop definitions to [`dumpPath`]()
- `croparia dump {name}`: Dump crop definition matching the given name to [`{dumpPath}`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations)/{name}.json
- `croparia dumpBuiltin`: Similar to `croparia dump`, but only effective to built-in crops

## Server commands

- `cropariaServer crop {name}`: Display the crop information matching the given name
- `cropariaServer dump`: Dump all crop definitions to [`dumpPath`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations)
- `cropariaServer dump {name}`: Dump crop definition matching the given name to [`{dumpPath}`](https://github.com/MUYUTwilighter/Croparia/wiki/Configurations)/{name}.json
- `cropariaServer dumpBuiltin`: Similar to `croparia dump`, but only effective to built-in crops
- `cropariaServer infusor`: Display enability for infusor
- `cropariaServer infusor [true/false]`: Set enability for infusor
- `cropariaServer ritual`: Display enability for ritual stand
- `cropariaServer ritual [true/false]`: Set enability for ritual stand