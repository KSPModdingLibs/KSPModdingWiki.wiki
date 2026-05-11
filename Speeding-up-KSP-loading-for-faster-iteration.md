# Pruning
Since most changes to code or content requires restarting the game, it helps a lot to make loading times as fast as possible.

You can strip out a lot of unnecessary features to make KSP load faster for mod development. These are some folders in `GameData/Squad` you can usually delete (unless your mod will need them):
* `KSPedia`
* `Missions`
* `Spaces` (IVAs)
* `Props` (Objects used in IVAs)
* `zDeprecated` (Old parts, some old vessels may not load without)
* Some content of `Parts`, whatever you don't need for testing
* `Agencies` May cause minor issues
* `Flags`, `FlagsAgency` and `FlagsOrganization` May also cause minor issues

Additional folders:
* `GameData/SquadExpansion` (DLCs)
* `Ships` (stock template crafts)

# Installing

You can install the following mods for their utilities:
- [QuickStart](https://spacedock.info/mod/110/QuickStart) to have the game automatically return to the scene you left it in. 
- [KSP Community Fixes](https://forum.kerbalspaceprogram.com/topic/204002-*/) will speed up game loading through various optimizations.
- [HotReload](https://forum.kerbalspaceprogram.com/topic/230309-*/) which allows for hot-swapping modules and scenarios without leaving the current scene.