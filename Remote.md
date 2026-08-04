Music and Melody has the support for providing remote catalogs so that players can browse, download and update an endless array of Albums, without worrying about distribution file size.

By default, all players have access to the many albums provided by the [official repository](https://github.com/Rebel459/music-and-melody-remote), which includes optional downloads for a ton of Minecraft-related soundtracks not part of the base game & mod.

### Downloading Remote Content

As a user, all you have to do is browse your Albums page as you normally would - certain entries will have the option (and requirement) to be downloaded.

<img width="640" height="360" alt="Screenshot 2026-05-24 231806" src="https://github.com/user-attachments/assets/430ac347-c087-44b8-8edb-50b36146d2a5" />

Don't worry about having trouble finding the packs you want, even with there being so many! We have a full filtering system, which allows you to hide content, including remote content, so you can access songs you actually have installed with ease whilst playing.

<img width="640" height="360" alt="Screenshot 2026-05-24 231824" src="https://github.com/user-attachments/assets/11a64890-a97c-4857-b91c-c40f1787040d" />

After downloading a pack, the icon will prompt you to reload your resources if you haven't already. If an update is available, an update icon will pop-up, but the downloaded content will otherwise remain available to use.

To delete a repository, open the in-game config screen for Music and Melody, and go to the Downloads page.

<img width="640" height="360" alt="Screenshot 2026-05-24 231706" src="https://github.com/user-attachments/assets/9e69d5c9-edf4-47fb-bc55-59537ec381d1" />

### Custom Repositories

If you're a developer who wishes to host their own catalog for players to be able to seamlessly browse and download your albums, you can simply create a catalog.json file on a repository, as per the below example.

If you're a user, you just need to add the url to where the catalog is hosted into your client config, either in the file, or the in-game config menu.

```
{
  "schema": 1, // schema version
  "repository": {
    "id": "music_and_melody", // id of your repository
    "name": "Music & Melody Remote Albums" // repository name shown in-game
  },
  "packs": [
    {
      "id": "minecraft_dungeons:minecraft_dungeons", // id of the album/pack being installed
      "name": "Minecraft Dungeons", // name displayed in the in-game album browser, prior to installation
      "description": "Full base Minecraft Dungeons OST", // description shown on the About page
      "version": "1.0.0", // version tracking, increment this when releasing a new version
      "url": "https://github.com/Rebel459/music-and-melody-remote/releases/download/minecraft-dungeons/minecraft-dungeons-1.0.0.zip", // url to a zip file
      "sha256": "0765937d99d8ced7b04f8d6b35dd660068bc526c05687eb8cd09080638a2e7f9", // sha256
      "size": 255378437, // file size
      "icon": "music_and_melody:textures/album/minecraft_dungeons.png", // icon to be shown prior to installation. Will fallback to the vanilla fallback icon if not present on the client
      "min_inclusive": "1.21", // the minimum Minecraft version in which this album should appear for download (optional)
      "max_exclusive": "1.21" // the Minecraft version below which this album should appear for download within (optional)
    }
  ]
}
```

To get a sha256 and file size, you can run the following commands in powershell:
```
(Get-Item FULL_PATH.zip).Length
(Get-FileHash FULL_PATH.zip -Algorithm SHA256).Hash.ToLower()
```

The zip you provide is similar to a resource pack, however it does not have a pack.mcmeta or assets root folder. Rather, you should simply have [namespace]/[content] directly, such as `[file-name].zip/[namespace]/[albums]/[album-name].json`

**For a full, functioning example of remote catalogs, check out the [official repo](https://github.com/Rebel459/music-and-melody-remote).**