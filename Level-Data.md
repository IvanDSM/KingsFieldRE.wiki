This page describes how maps are stored.

## Storage
Map files are stored in FDAT.T, from (true) files 0 to 26. For every map, there are three files. Their contents is as follows:

| File           | Contents                                                                                           |
|----------------|----------------------------------------------------------------------------------------------------|
| File 1 (~66kB) | Tilemap, extra unknown data                                                                        |
| File 2 (~28kB) | Entity Class and Instance declarations, Object Instance declarations and VFX instance declarations |
| File 3 (~6kB)  | Map script                                                                                         |

**IMPORTANT: Every section in files 1 and 2 is preceeded by its length as an unsigned 4-byte number.**

## File 1
File 1 contains the game's tilemap as an 80x80 matrix (or an array of size 6400) of Tile Structure instances. It also two other sections of unknown data.

### Tile Structure

This is a table of the full 10-byte long tile structure including unknown elements.

Tile Rotation is expressed in numbers from 0 to 3, which are multiplied by 90 to get the true rotation in degrees.

| Offset 	| Type 	| Description                 	|
|--------	|------	|-----------------------------	|
| 0x00   	| byte 	| Layer 1 Tile ID             	|
| 0x01   	| byte 	| Layer 1 Elevation           	|
| 0x02   	| byte 	| Layer 1 Rotation*           	|
| 0x03   	| byte 	| Layer 1 Collision Something 	|
| 0x04   	| byte 	| Layer 1 Zone Delimiter      	|
| 0x05   	| byte 	| Layer 2 Tile ID             	|
| 0x06   	| byte 	| Layer 2 Elevation           	|
| 0x07   	| byte 	| Layer 2 Rotation*           	|
| 0x08   	| byte 	| Layer 2 Collision Something 	|
| 0x09   	| byte 	| Layer 2 Zone Delimiter      	|

## File 2
File 2 is divided into four sections:
* Entity Class Declarations [40]
* Entity Instance Declarations [200]
* Object Instance Declarations [350]
* VFX Instance Declarations [128?]

### Entity Class Declarations
This section contains information about each type of entity in the map. There are 40 instance declarations in every map file. Unused declaration slots are defined empty by setting the Mesh ID to None (0xFF).
. Here is the structure table including unknown fields:

| Offset 	| Type                   	| Name           	|
|--------	|------------------------	|----------------	|
| 0x0    	| KingsFieldEntityMeshID 	| MeshID         	|
| 0x1    	| byte                   	| FourOrForty    	|
| 0x2    	| undefined              	| Unknown        	|
| 0x3    	| undefined              	| Unknown        	|
| 0x4    	| undefined              	| Unknown        	|
| 0x5    	| undefined              	| Unknown        	|
| 0x6    	| undefined              	| Unknown        	|
| 0x7    	| byte                   	| Unknown        	|
| 0x8    	| byte                   	| Unknown        	|
| 0x9    	| undefined              	| Unknown        	|
| 0xa    	| undefined              	| Unknown        	|
| 0xb    	| undefined              	| Unknown        	|
| 0xc    	| undefined              	| Unknown        	|
| 0xd    	| undefined              	| Unknown        	|
| 0xe    	| undefined              	| Unknown        	|
| 0xf    	| undefined              	| Unknown        	|
| 0x10   	| undefined              	| Unknown        	|
| 0x11   	| undefined              	| Unknown        	|
| 0x12   	| ushort                 	| Unknown        	|
| 0x14   	| ushort                 	| Unknown        	|
| 0x16   	| undefined              	| Unknown        	|
| 0x17   	| undefined              	| Unknown        	|
| 0x18   	| undefined              	| Unknown        	|
| 0x19   	| undefined              	| Unknown        	|
| 0x1a   	| ushort                 	| HP             	|
| 0x1c   	| undefined              	| Unknown        	|
| 0x1d   	| undefined              	| Unknown        	|
| 0x1e   	| ushort                 	| ExperienceGain 	|
| 0x20   	| ushort                 	| DefSlash       	|
| 0x22   	| ushort                 	| DefChop        	|
| 0x24   	| ushort                 	| DefStab        	|
| 0x26   	| ushort                 	| DefHolyMagic   	|
| 0x28   	| ushort                 	| DefFireMagic   	|
| 0x2a   	| ushort                 	| DefEarthMagic  	|
| 0x2c   	| ushort                 	| DefWindMagic   	|
| 0x2e   	| ushort                 	| DefWaterMagic  	|
| 0x30   	| undefined              	| Unknown        	|
| 0x31   	| undefined              	| Unknown        	|
| 0x32   	| short                  	| Scale          	|
| 0x34   	| uint                   	| Unknown        	|
| 0x38   	| u_int[16]              	| SomePointers   	|

Empty class declarations have None (0xFF) as their Mesh ID.

### Entity Instance Declarations
This section contains information about every actual entity on the map. There are 200 entity instance declarations in every map. The EntityClass attribute maps to the index of the entity's class in the class declarations. Here is the structure table including unknown fields:

| Offset 	| Type             	| Name        	|
|--------	|------------------	|-------------	|
| 0x0    	| undefined        	| Unknown     	|
| 0x1    	| byte             	| EntityClass 	|
| 0x2    	| undefined        	| Unknown     	|
| 0x3    	| byte             	| WEXTilePos  	|
| 0x4    	| byte             	| NSYTilePos  	|
| 0x5    	| undefined        	| Unknown     	|
| 0x6    	| KingsFieldItemID 	| DroppedItem 	|
| 0x7    	| byte             	| Layer       	|
| 0x8    	| ushort           	| ZRotation   	|
| 0xa    	| short            	| FineWEXPos  	|
| 0xc    	| short            	| FineNSYPos  	|
| 0xe    	| short            	| FineZPos    	|


### Object Instance Declarations
This section contains information about every actual object on the map. There are 350 object instance declarations in every map.

| Offset 	| Type               	| Name       	|
|--------	|--------------------	|------------	|
| 0x0    	| byte               	| TileLayer  	|
| 0x1    	| byte               	| WEXTilePos 	|
| 0x2    	| byte               	| NSYTilePos 	|
| 0x3    	| undefined          	| Unknown    	|
| 0x4    	| KingsFieldObjectID 	| ObjectID   	|
| 0x6    	| short              	| ZRotation  	|
| 0x8    	| short              	| FineWEXPos 	|
| 0xa    	| short              	| FineNSYPos 	|
| 0xc    	| short              	| FineZPos   	|
| 0xe    	| byte[10]           	| Flags      	|

### VFX Instance Declarations
This section contains information about VFX objects on the map. There are 128 (?) VFX instance declarations in every map.

| Offset 	| Type      	| Name      	|
|--------	|-----------	|-----------	|
| 0x0    	| undefined 	| Unknown   	|
| 0x1    	| undefined 	| Unknown   	|
| 0x2    	| undefined 	| Unknown   	|
| 0x3    	| undefined 	| Unknown   	|
| 0x4    	| byte      	| TileLayer 	|
| 0x5    	| byte      	| TileWEX   	|
| 0x6    	| byte      	| TileNSY   	|
| 0x7    	| undefined 	| Unknown   	|
| 0x8    	| undefined 	| Unknown   	|
| 0x9    	| undefined 	| Unknown   	|
| 0xa    	| short     	| FineXPos  	|
| 0xc    	| short     	| FineYPos  	|
| 0xe    	| short     	| FineZPos  	|

## File 3
File 3 contains the map script in the form of MIPS machine code. It begins with a table of 32 function pointers that point to a map script function or a null subroutine if the map doesn't have a function defined for the specific event.