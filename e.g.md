### 1.Get 100EMC value when the player toss the item.
```
import crafttweaker.api.events.CTEventManager;
import crafttweaker.api.event.item.MCItemTossEvent;

CTEventManager.register<MCItemTossEvent>(event => {
	var player = event.player;
	if(event.player.world.remote){
	   return;
	}
	player.addEMC(100);
});
```
### 2.Gain knowledge of all picked up items
```
import mods.projectetweaker.Knowledges;

import crafttweaker.api.events.CTEventManager;
import crafttweaker.api.event.entity.player.MCItemPickupEvent;
import crafttweaker.api.item.IItemStack;

CTEventManager.register<MCItemPickupEvent>(event => {
	var item = event.stack;
	var player = event.player;
	Knowledges.addKnowledge(player,item);
});
```
### 3.Gives the player the first item in the black alchemy bag after every time he crafts an item
```
import crafttweaker.api.events.CTEventManager;
import crafttweaker.api.event.player.MCItemCraftedEvent;

CTEventManager.register<MCItemCraftedEvent>(event => {
	var player = event.player;
	player.give(player.getItemInAlchBag("black",0));
});
```