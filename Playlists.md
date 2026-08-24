For information on playing Playlists or managing Custom Playlists, check out the [Guide](https://github.com/Rebel459/music-and-melody/wiki/Guide).

Playlists are a collection of music tracks provided by Albums or otherwise accessible via identifiers. The easiest way to create your own Playlists, player or developer, is saving one in-game and then checking out the generated json file.

### Playlist Format

Perhaps you're a resource-pack or mod developer, or perhaps you're just a user or modpacker who prefers to make your files directly. Either way, creating a playlist via json is relatively simple, and has a couple useful bonuses for developers.

`name` - (required) provide a direct name, or a translation key

`icon` - (optional) a path to an icon png file

`entries` - (required) list of playlist entries, which each consist of a namespace, and a list of relative tack / disc paths

`entries.namespace` - (required) the namespace of tracks and discs provided as the entry

`entries.tracks` - (optional) list of sound paths, relative to the namespace

`entries.discs` - (optional) list of jukebox record paths, relative to the namespace

`dependencies` - (optional) a list of mod ids. The playlist is only loaded if all mods are present

`hidden` - (optional) a boolean. If true, the playlist does not appear in the Albums screen. Useful if you're a developer who has made some Playlists you only want used in your Events

### Playlist Example

Full example playlist `assets/music_and_melody/playlists/presets/c418/creative.json`

```
{
  "name": {
    "text": "C418 - Overworld"
  },
  "icon": "minecraft:textures/misc/unknown_pack.png",
  "entries": [
    {
      "namespace": "minecraft",
      "tracks": [
        "music/game/creative/aria_math",
        "music/game/creative/biome_fest",
        "music/game/creative/blind_spots",
        "music/game/creative/dreiton",
        "music/game/creative/haunt_muskie",
        "music/game/creative/taswell"
      ]
    }
  ],
  "hidden": true
}
```