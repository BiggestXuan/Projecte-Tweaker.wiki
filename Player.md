# EMC  
Import:  
0.2.0 and above:  
`import mods.projectetweaker.EMC;`  
0.1.1 and below:  
`import mods.projectetweaker.Knowledges;`
## Methods
|Method|Description|
|--|--|
|static void addEMC(PlayerEntity player,long add)|Add EMC value to player|
|static void lossEMC(PlayerEntity player,long loss)|Loss EMC value to player|
|static long getEMC(PlayerEntity player)|Get the player's EMC value|
|static void setEMC(PlayerEntity player,long emc)|Set the player's EMC value to the specified value|
  
The value cannot be negative, if the incoming value or the return value is negative, it will turn to 0  
  
### PlayerEntity Expansions
|Method|Return Type|Description|
|--|--|--|
|addEMC(long emc)|void||
|lossEMC(long emc)|void||
|getEMC()|long||
|setEMC(long emc)|void||  
  
# Knowledge
Import:  
`import mods.projectetweaker.Knowledges;`
## Methods
|Method|Description|
|--|--|
|static boolean isKnowledge(PlayerEntity player, ItemStack item)|Determine if a player has a certain knowledge|
|static boolean checkAllKnowledge(PlayerEntity player)|Determine if a player has all knowledge|
|static void addKnowledge(PlayerEntity player, ItemStack item)|Add knowledge to a player|
|static void removeKnowledge(PlayerEntity player,ItemStack item)|Remove knowledge to a player|
|static void clearAllKnowledge(PlayerEntity player)|Clears all knowledge of the player|
|static void setAllKnowledge(PlayerEntity player)|Let the player acquire all knowledge (Use with caution!)|
|static void getAllKnowledge(PlayerEntity player)|Export all knowledge of a player to crafttweaker.log|
  
### PlayerEntity Expansions
|Method|Return Type|Description|
|--|--|--|
|hasKnowledge(ItemStack i)|boolean||
|hasAllKnowledge()|boolean||
|addKnowledge(ItemStack i)|void||
|removeKnowledge(ItemStack i)|void||
|knowledge()|void|Export all knowledge of a player to crafttweaker.log|  
  
When a player's knowledge is removed, it cannot be synchronized to the client in real time, and the player needs to re-join the world/server to take effect.  
# AlchBag
Import:  
0.2.0 and above:  
`import mods.projectetweaker.alchbag;`  
0.1.1 and below:  
`import mods.projectetweaker.alchbag;`
## Methods
|Method|Description|
|--|--|
|static ItemStack getItemForAlchBag(PlayerEntity player,String color,int slot)|Returns the item in a certain slot of a certain player's alchemy bag of a certain color| 
   
Only the following colors are available(You can also use lowercase):  
BLACK,
BLUE,
BROWN,
CYAN,
GRAY,
GREEN,
LIGHT_BLUE,
LIGHT_GRAY,
LIME,
MAGENTA,
ORANGE,
PINK,
PURPLE,
RED,
WHITE,
YELLOW.  
### PlayerEntity Expansions
|Method|Return Type|Description|
|--|--|--|
|getItemInAlchBag(String c, int s)|ItemStack||