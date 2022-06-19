# EMC  
Import:  
`import mods.projectetw.Knowledges;`
## Methods
|Method|Description|
|--|--|
|static void addEMC(PlayerEntity player,long add)|Add EMC value to player|
|static void lossEMC(PlayerEntity player,long loss)|Loss EMC value to player|
|static long getEMC(PlayerEntity player)|Get the player's EMC value|
|static void setEMC(PlayerEntity player,long emc)|Set the player's EMC value to the specified value|
  
The value cannot be negative, if the incoming value or the return value is negative, it will turn to 0  
  
### PlayerEntity Expansions
|Method|Return Type|Parameters|Description|
|--|--|--|--|
|addEMC()|void|long||
|lossEMC()|void|long||
|getEMC()|long|void||
|setEMC()|void|long||