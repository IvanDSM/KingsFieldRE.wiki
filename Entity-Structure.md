This page describes the data structure that represents an entity's state.

## Structure table
This is a table of the known structure elements so far with their respective offsets.

Bool bytes are true when set to 0x01 and false when set to anything else. However, 0xFF is most commonly used by the game as false. 

The parent index is used for when an entity instance is a part of a bigger entity (for example, the kraken's head). When the part is dead, the parent entity (in the kraken's case, the body) is accessed through KingsFieldEntityArray[ParentIndex] and affected by damage, etc.

| Offset 	| Type                   	| Description           	|
|--------	|------------------------	|-----------------------	|
| 0x0    	| byte                   	| Disabled              	|
| 0x1    	| KingsFieldEntityMeshID 	| Mesh ID               	|
| 0x2    	| byte                   	| Entity Class          	|
| 0x7    	| byte                   	| N/S (Y) Tile Position 	|
| 0x8    	| byte                   	| W/E (X) Tile Position 	|
| 0x9    	| bool                   	| Alive                 	|
| 0xb    	| KingsFieldItemID       	| DroppedItem           	|
| 0xc    	| byte                   	| Current Animation     	|
| 0x1a   	| ushort                 	| HP                    	|
| 0x20   	| ushort                 	| Instance Z Rotation?  	|
| 0x22   	| ushort                 	| Parent Index          	|
| 0x24   	| short                  	| Fine N/S (Y) Position 	|
| 0x26   	| short                  	| Fine Z Position       	|
| 0x28   	| uint                   	| Some Weird Flags      	|
| 0x2c   	| uint                   	| W/E (X) Position      	|
| 0x30   	| uint                   	| Z Position            	|
| 0x34   	| uint                   	| N/S (Y) Position      	|
| 0x40   	| ushort                 	| X Rot                 	|
| 0x42   	| ushort                 	| Z Rot                 	|
| 0x44   	| ushort                 	| Y Rot                 	|
| 0x48   	| short                  	| Model X Scale         	|
| 0x4a   	| short                  	| Model Z Scale         	|
| 0x4c   	| short                  	| Model Y Scale         	|
| 0x5c   	| pointer                	| Some Pointer          	|
| 0x60   	| pointer                	| Stats Pointer ?       	|

*1 - "capped" (that is, loops back) at 4096

## Credit where it's due
Some of the findings about the monster structure were based off TheStolenBattenberg's Cheat Engine table.


## Model axis
When it comes to the scale attributes, the axes on the table correspond to the axes in the picture below, with Z being the "up" axis:

[[https://github.com/IvanDSM/KingsFieldRE/blob/master/wiki/kraken_axis.png]]