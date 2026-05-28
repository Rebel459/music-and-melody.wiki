<img width="640" height="360" alt="Screenshot 2026-05-27 001846" src="https://github.com/user-attachments/assets/272ec780-0444-4657-bac8-9ec688e9fdc7" />

Albums are collections of songs, such as Volume Alpha or Chaos Cubed. Albums include both Tracks and Discs, listed separately.

Every Album can be viewed and toggled, and its individual tracks can also be played directly, toggled or added to your playlist queue.

Discs work much like tracks, however they require you to have the respective disc in your inventory (if client-only) or used in a jukebox once (if installed on a server) if you're in survival.

### Album Format

Albums are stored in `assets/[namespace]/albums`, in either a resource pack or mod, and are purely client-side.

`name` - (required) can be a literal or translatable name for the album

`icon` - (optional) a direct path to an album icon. If not provided, defaults to the vanilla fallback icon

`tracks` - (optional) a list of strings that represent the path to an individual sound file. All tracks are assumed to be under the same namespace as the album

`discs` - (optional) a list of strings that represent the path to a jukebox identifier. All tracks are assumed to be under the same namespace as the album

You do not need to provide translation strings for each Album track or disc - these are fetched automatically from the vanilla "now playing" popup translations or jukebox information, so no additional work is required.

If no translation files are found, the exact name of the song file, minus the .ogg suffix, will be used. Music and Melody has its own internal SafeIdentifier class to properly handle fancy names, so capital letters, punctuation, spaces and all other regular file name characters will work without issue.

Full example of an album `assets/minecraft/albums/volume_alpha.json`

```
{
  "name": {
    "translate": "album.minecraft.volume_alpha"
  },
  "icon": "music_and_melody:textures/album/volume_alpha.png",
  "tracks": [
    "music/game/clark",
    "music/game/danny",
    "music/game/dry_hands",
    "music/game/haggstrom",
    "music/game/key",
    "music/game/living_mice",
    "music/game/mice_on_venus",
    "music/game/minecraft",
    "music/game/oxygene",
    "music/game/subwoofer_lullaby",
    "music/game/sweden",
    "music/game/wet_hands"
  ],
  "discs": [
    "13",
    "cat"
  ]
}
```

**Advanced**

There are additional JSON features to control tracks and discs, but these should only be used where it makes sense. You can expand an individual track or disc string like below:

```
    {
      "path": "music/misc/threshold", // standard path
      "enabled": true // stops users from being able to disable the track. ,
      "folder": true // scans and auto-adds all tracks found in the relative directory
    }
```

```
    // makes the disc always unlocked, regardless of whether a survival player has actually unlocked it
    {
      "path": "cat", // standard path
      "sound_event": "minecraft:music_disc.cat" // overrides the automatic sound event guess
      "description": { // overrides the automatic description key guess
        "translate": "jukebox_song.minecraft.cat"
      },
      "unlocked": true // makes the disc always unlocked
    }
```

### Config Album

Albums cannot be created in-game, as Playlists make doing so redundant. However, if you're a player or modpack developer who would like to easily drag-and-drop custom audio files to be used with Music and Melody, without the hassle of creating a resource pack, you can simply drop any .ogg files in config/music_and_melody/album, which will populate in game in a new, Custom Album.

Config-Album tracks use the namespace of `config:album/[trackname]`

Any discs registered by other mods, which are not assigned an album, will populate the disc section of the Config-Album

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/ac514186-7dde-4636-a196-a9d8afda6e02" />