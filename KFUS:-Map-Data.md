This page describes how maps are stored.

## Storage
Map files are stored in FDAT.T, from (true) files 0 to 26. For every map, there are three files. Their contents is as follows:

| File           | Contents                                                                                           |
|----------------|----------------------------------------------------------------------------------------------------|
| File 1 (~66kB) | Tilemap, Collision Data                                                                            |
| File 2 (~28kB) | Entity Class and Instance declarations, Object Instance declarations and VFX instance declarations |
| File 3 (~6kB)  | Map script                                                                                         |

**IMPORTANT: Every section in files 1 and 2 is preceeded by its length as an unsigned 4-byte number.**

## File 1
| Offset | Content                         |
|--------|---------------------------------|
| 0x0000 | Section 1 (Tilemap) Size        |
| 0x0004 | Section 1 (Tilemap) Contents    |
| 0xFA04 | Section 2 (Collision) Size      |
| 0xFA08 | Section 2 (Collision) Contents  |

### Section 1 - Tilemap
The tilemap for KF2 and KF3 is stored as an 80x80 matrix (or array of 6400 elements) of Tile Structure.

### Tile Structure
This is a table of the full 10-byte long tile structure including unknown elements.

| Offset 	| Type 	| Description                 	|
|--------	|------	|-----------------------------	|
| 0x00   	| byte 	| Layer 1 Tile ID             	|
| 0x01   	| byte 	| Layer 1 Elevation           	|
| 0x02   	| byte 	| Layer 1 Rotation\*           	|
| 0x03   	| byte 	| Layer 1 Collision Index 	|
| 0x04   	| byte 	| Layer 1 Flags\*\*         	|
| 0x05   	| byte 	| Layer 2 Tile ID             	|
| 0x06   	| byte 	| Layer 2 Elevation           	|
| 0x07   	| byte 	| Layer 2 Rotation\*           	|
| 0x08   	| byte 	| Layer 2 Collision Index 	|
| 0x09   	| byte 	| Layer 2 Flags\*\*         	|

\* Tile Rotation is expressed in numbers from 0 to 3, which are multiplied by 90 to get the true rotation in degrees.\
\**Flags (formally known as Zone Delimiter) is a bitwise field. \
Bits 0-5 (mask: 0011-1111) Index into a rendering parameter array (explained in Game Database)\
Bits 6   (mask: 0100-0000) Controls if an entity can pass through this tile\
Bits 7   (mask: 1000-0000) Controls primary layer switching when the player stands on the tile.\

### Section 2 - Collision
The collision data of KF2 and KF3 is stored as an offset table into a binary lump of many different packets. These collision packets (referred to as a Collision Packet) then have subpackets (referred too as a Collider Packet), which will define either a 4-point or 3-point collider for a tile.

### Collision Packet Structure
| Offset 	| Type 	 | Description                 	|
|--------	|------	 |-----------------------------	|
| 0x00   	| uint16 | Some ID. Usually 0x1400      |
| 0x02   	| uint16 | Number of ColliderPackets    |

In order to support variability in the different ColliderPackets, each has it's own ID. These are the ColliderPackets known so far.

### ColliderPacket - Floor (0x0010)
| Offset 	| Type 	 | Description                 	|
|--------	|------	 |-----------------------------	|
| 0x00   	| uint16 | Packet ID. 0x0010            |
| 0x02   	| sint16 | Elevation Offset             |

### ColliderPacket - Ceiling (0x0011)
| Offset 	| Type 	 | Description                 	|
|--------	|------	 |-----------------------------	|
| 0x00   	| uint16 | Packet ID. 0x0011            |
| 0x02   	| sint16 | Unknown.                     |
| 0x04   	| sint16 | Elevation Offset             |
| 0x06   	| sint16 | Unknown.                     |

### ColliderPacket - Water (0x0018)
Identical data to Floor (0x0010), however the player/entities/items can move through these.

### ColliderPacket - Wall Type 1 (0x0020)
| Offset 	| Type 	 | Description                 	  |
|--------	|------	 |--------------------------------|
| 0x00   	| uint16 | Packet ID. 0x0020              |
| 0x02   	| sint16 | XZ Offset                      |
| 0x04   	| sint16 | Unknown                        |
| 0x06   	| sint16 | Height                         |
| 0x08   	| sint16 | Rotation  (Expressed as 0 - 3) |

## File 2

| Offset | Content                                                   |
|--------|-----------------------------------------------------------|
| 0x0000 | Section 1+2 (Entity Class Declarations + State Info) Size |
| 0x0004 | Section 1 (Entity Class Declarations) Contents            |
| 0x12C4 | Section 2 (State Info) Contents                           |
| 0x32C4 | Section 3 (Entity Instance Declarations) Size             |
| 0x32C8 | Section 3 (Entity Instance Declarations) Contents         |
| 0x3F48 | Section 4 (Object Instance Declarations) Size             |
| 0x3F4C | Section 4 (Object Instance Declarations) Contents         |
| 0x601C | Section 5 (VFX Instance Declarations) Size                |
| 0x6020 | Section 5 (VFX Instance Declarations) Contents            |

File 2 is divided into five sections:

* Entity Class Declarations [40]
* Entity State Information [?]
* Entity Instance Declarations [200]
* Object Instance Declarations [350]
* VFX Instance Declarations [128]

### Entity Class Declarations
This section contains information about each type of entity in the map. There are 40 instance declarations in every map file. Unused declaration slots are defined empty by setting the Mesh ID to None (0xFF).
Here is the structure table including unknown fields:

| Offset | DataType               | Name                |
|--------|------------------------|---------------------|
| 0x0    | KingsFieldEntityMeshID | MeshID              |
| 0x1    | byte                   | FourOrForty         |
| 0x2    | byte                   | Unknown_x02         |
| 0x3    | u_short                | KnockbackResistance |
| 0x5    | u_short                | Unknown_x05         |
| 0x7    | byte                   | Unknown_x07         |
| 0x8    | byte                   | Unknown_x08         |
| 0x9    | byte                   | Unknown_x09         |
| 0xa    | byte                   | SpawnDistance       |
| 0xb    | byte                   | DespawnDistance     |
| 0xc    | short                  | SomethingX          |
| 0xe    | short                  | SomethingY          |
| 0x10   | short                  | SomethingZ          |
| 0x12   | u_short                | Unknown_x12         |
| 0x14   | u_short                | Unknown_x14         |
| 0x16   | short                  | LookingAtMargin1    |
| 0x18   | short                  | LookingAtMargin2    |
| 0x1a   | u_short                | HP                  |
| 0x1c   | u_short                | Unknown_x1c         |
| 0x1e   | u_short                | ExperienceGain      |
| 0x20   | u_short                | DefSlash            |
| 0x22   | u_short                | DefChop             |
| 0x24   | u_short                | DefStab             |
| 0x26   | u_short                | DefHolyMagic        |
| 0x28   | u_short                | DefFireMagic        |
| 0x2a   | u_short                | DefEarthMagic       |
| 0x2c   | u_short                | DefWindMagic        |
| 0x2e   | u_short                | DefWaterMagic       |
| 0x30   | u_short                | GoldSomething       |
| 0x32   | short                  | Scale               |
| 0x34   | u_int                  | UknBitField34       |
| 0x38   | byte *[16]             | SomePointers        |

Empty class declarations have None (0xFF) as their Mesh ID.

### Entity State Information
This section's format is currently unknown.

### Entity Instance Declarations
This section contains information about every actual entity on the map. There are 200 entity instance declarations in every map. The EntityClass attribute maps to the index of the entity's class in the class declarations. Here is the structure table including unknown fields:

| Offset | DataType         | Name              | Comment                                                            |
|--------|------------------|-------------------|--------------------------------------------------------------------|
| 0x0    | byte             | RespawnMode       |                                                                    |
| 0x1    | byte             | EntityClass       |                                                                    |
| 0x2    | bool             | NonRandomRotation | Whether rotation should be exactly as in the instance declaration. |
| 0x3    | byte             | WEXTilePos        |                                                                    |
| 0x4    | byte             | NSYTilePos        |                                                                    |
| 0x5    | byte             | RespawnChance     |                                                                    |
| 0x6    | KingsFieldItemID | DroppedItem       | Item dropped by the entity                                         |
| 0x7    | byte             | Layer             |                                                                    |
| 0x8    | u_short          | ZRotation         |                                                                    |
| 0xa    | short            | FineWEXPos        |                                                                    |
| 0xc    | short            | FineNSYPos        |                                                                    |
| 0xe    | short            | FineZPos          |                                                                    |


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
This section contains information about VFX objects on the map. There are 128 VFX instance declarations in every map.

| Offset | DataType   | Name           |
|--------|------------|----------------|
| 0x0    | undefined2 | VFXID          |
| 0x2    | byte       | AnimFrameCount |
| 0x3    | byte       | AnimSpeed      |
| 0x4    | byte       | TileLayer      |
| 0x5    | byte       | TileWEX        |
| 0x6    | byte       | TileNSY        |
| 0x7    | undefined  |                |
| 0x8    | undefined  |                |
| 0x9    | undefined  |                |
| 0xa    | short      | FineXPos       |
| 0xc    | short      | FineYPos       |
| 0xe    | short      | FineZPos       |

## File 3
File 3 contains the map script in the form of MIPS machine code. It begins with a table of 32 function pointers that point to a map script function or a null subroutine if the map doesn't have a function defined for the specific event.