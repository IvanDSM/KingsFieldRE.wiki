This page describes the data structure that represents an in-game object.

## Structure table
This is a table of the known structure elements so far with their respective offsets.

The "(Gold) Amount" field is only used by gold coin objects to signal how much gold they contain.

| Offset 	| Type                     	| Description      	|
|--------	|--------------------------	|------------------	|
| 0x00   	| byte                     	| Visible *1       	|
| 0x05   	| byte                     	| Lighting type?   	|
| 0x06   	| KingsFieldItemID (4byte) 	| ItemID           	|
| 0x14   	| unk sign int             	| W/E (X) Position 	|
| 0x18   	| unk sign int             	| Z Position       	|
| 0x1c   	| unk sign int             	| N/S (Y) Position 	|
| 0x24   	| short *2                 	| W/E (X) Rotation 	|
| 0x26   	| short *2                 	| Z Rotation       	|
| 0x28   	| short *2                 	| N/S (Y) Rotation 	|
| 0x2c   	| unsigned short           	| W/E (X) Scale    	|
| 0x2e   	| unsigned short           	| Z Scale          	|
| 0x30   	| unsigned short           	| N/S (Y) Scale    	|
| 0x38   	| byte                     	| Pickable         	|
| 0x3a   	| unsigned short           	| (Gold) Amount    	|

*1 - Invisible when zero or divisible by 4.

*2 - "capped" (that is, loops back) at 4096

## Credit where it's due
Some of the findings about the object structure were based off TheStolenBattenberg's Cheat Engine table.

## Model axis
When it comes to the scale attributes, the axes on the table correspond to the axes in the picture below, with Z being the "up" axis:

[[https://github.com/IvanDSM/KingsFieldRE/blob/master/wiki/kraken_axis.png]]