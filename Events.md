Events, like (almost) everything else, are fully client-side. They let you determine how and when music should play, using Albums, Playlists, sound events, jukebox records or direct sounds. Events are incredibly advanced and powerful, to the point that it's feasible (and encouraged) to make entire resource packs that solely use Music and Melody's event system, bypassing vanilla systems entirely.

If you're just a user with no interest in making your own events, fear not! The Event browser allows you to quickly scroll through a variety of built-in events, which you can enable or disable at your leisure, such as structure-specific music or a classic soundtrack mode. All events, whether added by Music and Melody, your config (`config/music_and_melody/events`) or by other pack developers will appear here, and can be viewed and toggled.

<img width="640" height="360" alt="Event Browser" src="https://cdn.modrinth.com/data/dpNZjlVi/images/06b884f43f94c7cfdacf1890e9a00f24e0c1c7fe.png" />

### Event Conditions

There are a ton of conditions to use in Music and Melody's Event system, so I've documented each one here. This documentation will show you how to use each condition in the format of the in-game menu system, check further below for an example of equivalent generated json (and how to actually make Events in-game).

**Dimension**

eg `dimension=minecraft:overworld` checks if the player is in the specified dimension

**Biome & Biome Tag**

eg `biome=bloom:golden_forest` checks if the player is in the provided biome

eg `biome_tag=minecraft:is_forest` checks if the player is in a biome containing the provided tag

**Structure & Structure Tag**

_Note: this is the only event that requires Music and Melody to be installed on the server. It is otherwise client-side, but it needs a server installation to receive current structure information._

eg `structure=minecraft:stronghold` checks if the player is in the provided structure

eg `structure_tag=minecraft:village` checks if the player is in a structure containing the provided tag

**Time**

`time=day` checks if the time is day

`time=night` checks if the time is night

`time=sunset` checks if the sun is setting

`time=sunrise` checks if the sun is rising

**Weather**

`weather=clear` checks if the weather is clear

`weather=rain` checks if it is raining, including storms

`weather=thunder` checks if there is a storm

**Game Mode**

`game_mode=creative` checks if the player is in creative

`game_mode=survival` checks if the player is in survival

`game_mode=adventure` checks if the player is in adventure mode

`game_mode=spectator` checks if the player is a spectator

**Below Y**

eg `below_y=50` checks if the player is below a given y-level

**PvE Score & PvP Score**

eg `pve_score=15` checks if the PvE score reached above a given value and has yet to return to zero. Must be within 1-100

What is PvE score?
- increases by 1 every second when a hostile mob is following you, or 2 if you're hurt
- increases by 2 every time you are attacked by a hostile, or attack a hostile (and instantly sets your score to 10 if it wasn't at least that already)
- decreases by 8 every second that you are not being tracked by a hostile, or 4 if you're hurt

eg `pvp_score=25` checks if the PvP score reached above a given value and has yet to return to zero. Must be within 1-100

What is PvP score?
- if your PvP score is already at least 25 and a nearby player can see you, increases by 1 every second, or 2 if you're hurt. This passive increase stops if you haven't been hurt by a player for 30 consecutive seconds
- increases by 10 every time you hurt, or are hurt by a player
- decreases by 4 every second, or 2 if you're hurt, provided you either haven't been within range of a player for 5 seconds or been hurt by a player for 30 seconds

**Bossbar**

eg `bossbar=entity.minecraft.ender_dragon` checks if the Ender Dragon's bossbar is on the screen

**Ridden Entity & Ridden Entity Tag**

eg `ridden_entity=minecraft:horse` checks if you are riding the specified entity

eg `ridden_entity_tag=minecraft:can_equip_saddle` checks if you are riding any entity from the specified tag

**Player**

`player=under_water` checks if the player is underwater, like vanilla aquatic music does

`player=under_ground` checks if the player is not exposed to sky lighting

`player=in_rain` checks if the player is out in the rain

`player=gliding` checks if the player is "fall flying"

`player=on_rails` checks if the player is riding on minecart tracks

**Difficulty**

eg `difficulty=normal` can be either `peaceful`, `easy`, `normal` or `hard`. Checks for the world difficulty

**Near Position**

eg `near_position="0, 0, 100"` checks if you are within a radius of a position in the world. Provided as `"[x], [z], [radius]"`

**Below Version**

eg `below_version=26.2` checks if the Minecraft version is below the specified version

**Album Loaded**

eg `album_loaded=music_and_melody:minecraft_dungeons` checks if the specified album is present and not disabled

**Special**

`special=menu` checks if menu music should be playing

`special=credits` checks if the player is in the credits screen

`special=end_portal_lit` checks if an End Portal was lit

`special=hardcore` checks if the world is in Hardcore

**Random Chance**

eg `random_chance=0.5` a float value (0-1) that acts as a percentage chance to succeed

**Mod Loaded**

eg `mod_loaded=legacies_and_legends` succeeds if a mod with the given id is loaded

**All Of**

eg `all_of=[time=night, weather=rain]` wraps other conditions, requiring all to succeed in order to pass

**Any Of**

eg `any_of=[time=day, weather=clear]` wraps other conditions, passing if any succeed

**Not**

eg `not=[game_mode=creative]` passes only if the included conditions fail

### Creating Events

Events, like everything else, can be made fully in-game. First, create a new event from the browser.

You can specify a name, a description (appears when hovered in the menu, to tell others what it does at a glance), an icon and a file name, though only the name is required to be filled out.

After you create an event file, you now get to create as many individual events as you'd like within it. These contain your music to play and conditions to play it, the latter of which we'll go into further below.

<img width="640" height="360" alt="Event Editor" src="https://cdn.modrinth.com/data/dpNZjlVi/images/0b2f13ecf2f047b7fbd32008c86b8825a676ec8b.png" />

Type (default: PLAYLIST)
- ALBUM - the id of an album (eg `minecraft:volume_alpha`)
- PLAYLIST - the id of a playlist (eg `config:cool_playlist`)
- POOL - the id of a sound event pool (eg `minecraft:music.overworld.forest`)
- TRACK - the id of a sound (eg `music_and_melody:music/overworld/alpha`)
- DISC - the id of a jukebox record (eg `minecraft:pigstep`)

Priority (default: LOW)
- higher priority events take precedence over lower priority ones
- vanilla `music.game` is considered below even VERY_LOW
- vanilla `music.creative` is considered between LOW and MEDIUM
- other vanilla music is considered between VERY_LOW and LOW

Replace (default: OFF)
- if enabled and this music is higher priority than the currently-selected music, a fade-out + fade-in to this Event's music begins immediately

Sustain (default: ON)
- determines whether the song should continue playing when the event conditions are no longer met

Constant (default: OFF)
- whether music should play constantly, regardless of the user's settings

Weight (default: 1)
- if multiple valid events of the same priority are present, one is randomly selected based on the provided weight

Conditions (default: NA)
- eg `time=day, weather=clear, any_of=[biome_tag=is_forest, biome=plains]`

The conditions box automatically expands when you reach the end, and you can hit the Expand button to browse all event entries in full-screen, so don't worry about information getting crammed!

### Event Format

Events can be stored by resource pack and mod devs in `assets/[namespace]/events`. Seeing as all conditions are already documented above, I'll assume you know what you're doing with Events past this point.

`name` - (required) direct or translation name string

`description` - (optional) same as name, for tooltips

`entries` - (required) a list of entries, which include a `category`, `music`, `conditions`, `priority` and `weight`

`dependencies` - (optional) a list of mod ids. The playlist is only loaded if all mods are present

`default` - (optional) can be either "enabled" or "disabled. Exclusive to json editing, this is useful if you want an Event to be disabled by default when loaded by players

For details on `entries`, you should check above, which goes through what everything does. If you want an example of how it translates to JSON, just look at the below example `assets/music_and_melody/events/presets/c418_only.json`

```
{
  "name": "C418 Only",
  "description": "Replaces all music with C418 tracks",
  "entries": [
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/overworld",
      "conditions": [
        {
          "type": "dimension",
          "value": "overworld"
        },
        {
          "type": "not",
          "value": [
            {
              "type": "any_of",
              "value": [
                {
                  "type": "all_of",
                  "value": [
                    {
                      "type": "special",
                      "value": "under_water"
                    },
                    {
                      "type": "any_of",
                      "value": [
                        {
                          "type": "biome_tag",
                          "value": "is_river"
                        },
                        {
                          "type": "biome_tag",
                          "value": "is_ocean"
                        }
                      ]
                    }
                  ]
                },
                {
                  "type": "game_mode",
                  "value": "creative"
                }
              ]
            }
          ]
        }
      ]
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/nether",
      "conditions": [
        {
          "type": "dimension",
          "value": "the_nether"
        }
      ]
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/end",
      "conditions": [
        {
          "type": "dimension",
          "value": "the_end"
        }
      ]
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/creative",
      "conditions": [
        {
          "type": "dimension",
          "value": "overworld"
        },
        {
          "type": "game_mode",
          "value": "creative"
        }
      ]
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/under_water",
      "conditions": [
        {
          "type": "dimension",
          "value": "overworld"
        },
        {
          "type": "special",
          "value": "under_water"
        },
        {
          "type": "any_of",
          "value": [
            {
              "type": "biome_tag",
              "value": "is_river"
            },
            {
              "type": "biome_tag",
              "value": "is_ocean"
            }
          ]
        }
      ]
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/dragon",
      "conditions": [
        {
          "type": "bossbar",
          "value": "entity.minecraft.ender_dragon"
        }
      ],
      "priority": "high",
      "sustain": false,
      "constant": true
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/credits",
      "conditions": [
        {
          "type": "special",
          "value": "credits"
        }
      ],
      "priority": "high",
      "sustain": false,
      "constant": true
    },
    {
      "category": "playlist",
      "music": "music_and_melody:presets/c418/menu",
      "conditions": [
        {
          "type": "special",
          "value": "menu"
        }
      ],
      "sustain": false,
      "constant": true
    }
  ],
  "default": "disabled"
}
```