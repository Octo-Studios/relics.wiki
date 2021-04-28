<p align="center">
  <img src="https://i.imgur.com/g2cBF1B.png">
<p/>

# How to install
1. Download and install [**Forge**](http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.16.5.html) **1.16.5-36.0.14** or higher for **MC 1.16.5**<br/>
2. Download [**Curios API**](https://www.curseforge.com/minecraft/mc-mods/curios) **4.0.5.0** or higher and [**Relics**](https://www.curseforge.com/minecraft/mc-mods/relics-mod)<br/>
3. Put both downloaded mods to your mods folder (`./minecraft/mods` by default)<br/>

# Common questions
**Q:** Is this mod compatible with **1.16.4**?<br/>
**A:** Yea, partially, except worldgen feature. That's mean that you should add own ways to get relics, like crafting recipes (via [**CraftTweaker**](https://www.curseforge.com/minecraft/mc-mods/crafttweaker), for example) or dungeons loot chests (via **datapacks**, or other mods)<br/>
**Q:** How I can change equipment slot for specified relic?<br/>
**A:** In this case you need to open Relics mod jar file via any archiving tool (like WinRAR or similar), then go through this path: `relics-version.jar\data\curios\tags\items`. Here you should find files with slot names, in each file (which can be opened with any text-file editor) you can find a list of relics, that uses slot with the same name. To change relic slot you need to remove it's ID from current file and add to the other. You also can did it for other mods, that adds more slots for your Curios inventory - just put ID of Relics's relic to curios tag of mod, which adds new custom slot.<br/>