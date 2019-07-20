
##  Mod Extensions
To make a mod extension you must first create a C# mod project. You can find more information about how to do that [**Here!**](https://github.com/pipliz/ColonySurvival/wiki)

Once you have your project, you need to reference the latest Pandaros.Settlers.dll.
That's it! You are ready to go! Settlers will scan each mod for the extension and interface implementations and load them in as long as you have a valid Colony Survival mod.

Note: You do not have to register your IHappinessCause and IHappinessEffect, settlers will detect these and load them for you.

* [Extending the Roaming Job (Machinists type)](https://github.com/JBurlison/Pandaros.Settlers/wiki/Extending-the-Machinist-Job-to-do-more-like-become-an-animal-farmer)
* [Adding New Roaming Job Objectives](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Roaming-Job-Objectives)
* [Added New Bosses](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-New-Bosses)
* [Adding Player Magic Items, Armor and Weapons in code](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Items-in-Code)
* [Multi-Tier Science](https://github.com/JBurlison/Pandaros.Settlers/wiki/Multi-Tier-Science)
* [Loot Tables](https://github.com/JBurlison/Pandaros.Settlers/wiki/Loot-Tables)
* [Custom Zombies](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Custom-Zombies)
* [Animated Objects](https://github.com/JBurlison/Pandaros.Settlers/wiki/Animated-Objects)

### JSON Extensions
* [Adding Functioning Doors](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Functioning-doors-to-JSON)
* [Adding Ore Layers](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Ore-Layers)
* [Adding Connected Blocks, Magic Items, Armor and Weapons](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Magic-Items,-Armor-and-Weapons) - Connected blocks system works similar to minecrafts stair/fence/track..etc.. where blocks auto change based on blocked placed next to them.
* [Help Menu/In Game Wiki](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-in-game-Help-menu-for-your-mod-through-JSON)

### Other points of interest when extending Settlers!
Here are some other features you can use that have plenty of public methods and utilities like creating configuration settings and adding new science and research!
* [Logging](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/PandaLogger.cs#L62) - Check how creating a simple static class to write a full fledged file and console logger for your mod!
* [Chat](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/PandaChat.cs)
* [Configuration Class](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Configuration.cs) - Similar to logging created a static class around the CSModConfiguration class to handle all of settlers configuration.
* [Player State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/PlayerState.cs)
* [Colony State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/ColonyState.cs)
* [Colonists Settlers Inventory, State and Configuration](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Entities/SettlerInventory.cs)
* [Static Items](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Items/StaticItems.cs) [See here for static Items](https://github.com/JBurlison/Pandaros.Settlers/wiki/Adding-Items-in-Code)
* [IOnTimedUpdate](https://github.com/JBurlison/Pandaros.Settlers/blob/master/Pandaros.Settlers/Pandaros.Settlers/Extender/IOnTimedUpdate.cs) - callback for set update times, like most other things in settlers, just implement the interface and settlers will cal lit.

