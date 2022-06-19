### 1.Get 100EMC value when the player toss the item.
`CTEventManager.register<MCItemTossEvent>(event => {    
	var player = event.player;     
	if(event.player.world.remote){      
		return;      
	}      
	player.addEMC(100);    
});`    