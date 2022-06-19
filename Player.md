# EMC  
Import:  
`import mods.projectetw.Knowledges;`
## Methods
|Method|Description|
|--|--|
|static void addEMC(PlayerEntity player ,long add)|Add EMC value to player|
|static void lossEMC(PlayerEntity player ,long loss)|Loss EMC value to player|
|static long getEMC(PlayerEntity player)|Get the player's EMC value|
  
The value cannot be negative, if the incoming value or the return value is negative, it will turn to 0