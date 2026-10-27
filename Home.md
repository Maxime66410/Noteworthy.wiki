Welcome to the Noteworthy wiki!

Noteworthy is a Minecraft mod for Forge, NeoForge and Fabric that adds a jukebox playing note block songs. The songs are simple JSON files loaded from datapacks, so you can add your own without touching the code.

## Pages

- **[Adding Songs](Adding-Songs)**: how to make a datapack with your songs and load it in your world.
- **[Song Format](Song-Format)**: everything you can write in a song file.
- **[Instruments](Instruments)**: the list of all the instruments you can use.
- **[Examples](Examples)**: complete songs you can copy and change.

## Quick start

1. Make a datapack with a `data/<namespace>/noteworthy/songs/` folder ([Adding Songs](Adding-Songs)).
2. Put a song file in it, like this one:

```json
{
  "title": "My Song",
  "tempo": 4,
  "parts": [
    {
      "instrument": "harp",
      "notes": ["C4", "E4", "G4", "C5:2"]
    }
  ]
}
```

3. Run `/noteworthy reload` in game, open a Noteworthy Jukebox and your song is in the list.

For everything else about the mod (features, commands, building), see the [README](https://github.com/Maxime66410/Noteworthy#readme).
