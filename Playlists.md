<img width="640" height="360" alt="Screenshot 2026-05-27 225729" src="https://github.com/user-attachments/assets/7527e441-d5d5-4a8f-9aac-c1e85c3924f5" />

Playlists refer to two things in Music and Melody. Firstly, we have the playlist (shown above), which players can use to play their preferred music whenever they wish, by browsing and queuing tracks from the Albums page. Playlists can be saved in-game, which generates a playlist file stored in `config/music_and_melody/playlists` and adds that custom playlist to the Albums menu to be loaded later - because yes, you can load entire playlists or albums into your queue any time!

Note: playlists stored in the config folder are used through the namespace `config/playlists/file_name.json`

And that's the second concept - saved playlists. You can share your playlists with others by loading them through the config folder, but developers are also able to provide built-in playlists through `assets/[namespace]/playlists`. 

Only config-stored playlists can be deleted, and these are favourited automatically. Albums and resource-pack-loaded playlists, however, can be favourited at your leisure, allowing you to easily separate built-in music you're not interested in from that which you are.

### Creating Playlists

The first way of saving a playlist (whether to use yourself, or to include in a resource pack), is in-game. You simply save your current queue, and the json-formatted file is created for you in your config folder. Here, you can provide a name, which will show in-game, an icon path, which references a png if you'd like a custom playlist icon, and the file path, which is chosen automatically if not specified.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/55fe199a-4eac-4978-8f53-6c2c862a8de5" />

### Playlist Format

Perhaps you're a resource-pack or mod developer, or perhaps you're just a user or modpacker who prefers to make your files directly. Either way, creating a playlist via json is relatively simple, and has a couple extra features for developers.

`name` - (required) provide a direct name, or a translation key

`icon` - (optional) a path to an icon png file

`entries` - (required) list of playlist entries, which each consist of a namespace, and a list of relative tack / disc paths

`entries.namespace` - (required) the namespace of tracks and discs provided as the entry

`entries.tracks` - (optional) list of sound paths, relative to the namespace

`entries.discs` - (optional) list of jukebox record paths, relative to the namespace

`dependencies` - (optional) a list of mod ids. The playlist is only loaded if all mods are present

`hidden` - (optional) a boolean. If true, the playlist does not appear in the Albums screen. Useful if you're a developer who has made some playlists you only want used in your Events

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