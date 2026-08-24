For information on playing Albums or importing your own custom music, check out the [Guide](https://github.com/Rebel459/music-and-melody/wiki/Guide)

Albums are a simple, resource-driven way of letting players listen to and configure your music. 

If you're a mod or modpack developer and would like to have full integration with Music & Melody's feature-set, all you need to do is create a single Album, which is incredibly quick and straightforward to do.

### Album Format

Albums are stored in `assets/[namespace]/albums`, in either a resource pack or mod, and are purely client-side.

`name` - (required) can be a literal or translatable name for the album

`icon` - (optional) a direct path to an album icon. If not provided, defaults to the vanilla fallback icon

`tracks` - (optional) a list of strings that represent the path to an individual sound file, or an expanded Track Definition. All tracks are assumed to be under the same namespace as the album

`discs` - (optional) a list of strings that represent the path to a jukebox identifier, or an expanded Disc Definition. All discs are assumed to be under the same namespace as the album

You do not need to provide translation strings for each Album track or disc - these are fetched automatically from the vanilla "now playing" popup translations or jukebox information, so no additional work is required.

If no translation files are found, the exact name of the song file, minus the file suffix, will be used. 

### Safe Identifiers and Supported Music Formats

Music and Melody has its own internal SafeIdentifier class to properly handle fancy names, so capital letters, punctuation, spaces and all other regular file name characters will work without issue.

Furthermore, .mp3, .wav, .ogg and .flac are all supported. If you do not specify a file type (eg "music/game/clark"), .ogg will be assumed as the file type, otherwise you must explicitly specify it (eg "music/game/clark.mp3")

### Track Definition

As a mod or modpack developer, rather than spending time tediously creating and maintaining a list of all your songs, you can copy what Music & Melody does itself and use a Track Definition in place of a String entry in `tracks`.

A full Track Definition allows you to scan an entire folder for all `.ogg` files, which will then be sorted in path-based alphabetical order and populate the Album.

```
    {
      "path": "music/misc/threshold", // standard string path
      "folder": true // scans and auto-adds all tracks found in the relative directory
    }
```

### Disc Definition

You can also explicitly specify a Disc Definition if Music & Melody's disc detection-from-id system doesn't align with your naming conventions.

```
    {
      "path": "cat", // standard string path
      "sound_event": "minecraft:music_disc.cat", // overrides the automatic sound event guess
      "description": { // overrides the automatic description key guess
        "translate": "jukebox_song.minecraft.cat"
      }
    }
```

### Album Examples

Full example of a vanilla album `assets/minecraft/albums/volume_alpha.json`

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

Full example of Music & Melody's album `assets/music_and_melody/albums/music_and_melody.json`

Yes, this really is all that was needed to add *every* track for our own Album!

```
{
  "name": {
    "translate": "album.music_and_melody.music_and_melody"
  },
  "icon": "music_and_melody:icon.png",
  "tracks": [
    {
      "path": "music",
      "folder": true
    }
  ]
}
```