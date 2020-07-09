This page describes the data structure that represents an entity's state.

## Structure table
This is a table of the known structure elements so far with their respective offsets.

Bool bytes are true when set to 0x01 and false when set to anything else. However, 0xFF is most commonly used by the game as false. 

The parent index is used for when an entity instance is a part of a bigger entity (for example, the kraken's head). When the part is dead, the parent entity (in the kraken's case, the body) is accessed through KingsFieldEntityArray[ParentIndex] and affected by damage, etc.

| Offset 	| Type                   	| Description           	|
|--------	|------------------------	|-----------------------	|
| 0x00   	| KingsFieldBool         	| Disabled              	|
| 0x01   	| KingsFieldEntityMeshID 	| Mesh ID               	|
| 0x02   	| byte *1                	| Entity Class          	|
| 0x07   	| byte                   	| N/S (Y) Tile Position 	|
| 0x08   	| byte                   	| W/E (X) Tile Position 	|
| 0x09   	| bool byte              	| Alive                 	|
| 0x0b   	| KingsFieldItemID       	| Dropped Item          	|
| 0x0c   	| byte                   	| Current Animation     	|
| 0x18   	| unsigned (?) short     	| ??? *3                	|
| 0x1a   	| unsigned short         	| HP                    	|
| 0x22   	| unsigned short         	| Parent Index          	|
| 0x2c   	| unk sign int           	| W/E (X) Position      	|
| 0x30   	| unk sign int           	| Z Position            	|
| 0x34   	| unk sign int           	| N/S (Y) Position      	|
| 0x40   	| unsigned (?) short *2  	| X Rotation            	|
| 0x42   	| unsigned (?) short *2  	| Z Rotation            	|
| 0x44   	| unsigned (?) short *2  	| Y Rotation            	|
| 0x48   	| short                  	| Model X Scale         	|
| 0x4a   	| short                  	| Model Z Scale         	|
| 0x4c   	| short                  	| Model Y Scale         	|

*1 - should probably define a type for this when we're able

*2 - "capped" (that is, loops back) at 4096

*3 - type found out through ghidra decompilation

## Credit where it's due
Some of the findings about the monster structure were based off TheStolenBattenberg's Cheat Engine table.


## Model axis
When it comes to the scale attributes, the axes on the table correspond to the axes in the picture below, with Z being the "up" axis:

[[https://github.com/IvanDSM/KingsFieldRE/blob/master/wiki/kraken_axis.png]]