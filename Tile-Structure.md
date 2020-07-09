Each map in King's Field is declared as an 80x80 tilemap. These tiles are defined as a structure that contains two layers of tiles.

## Structure table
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