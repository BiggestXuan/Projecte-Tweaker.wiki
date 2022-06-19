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