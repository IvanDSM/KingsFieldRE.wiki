This page describes the structure that represents the spells a player can learn from a magic crystal.

## Usage by the game
The crystal spell list structure is accessed by the game when a player uses a magic crystal to learn a spell. 

Each crystal can teach the player four spells. The structure contains the four spell IDs (represented as KingsFieldMagicID values) followed by a list terminator that is always equal to the 'None' value of KingsFieldMagicID. After these elements, 3 bytes of zero padding follow.

The location of these spell lists is in memory location 0x8006888c. The order of the crystal spell lists is Fire (0x8006888c), Water (0x80068894), Earth (0x8006889c), Wind (0x800688a4) and Light (0x800688ac).

## Structure table

The zero padding is never referenced by the game.

| Offset 	| Type              	| Description     	|
|--------	|-------------------	|-----------------	|
| 0x00   	| KingsFieldMagicID 	| First Spell     	|
| 0x01   	| KingsFieldMagicID 	| Second Spell    	|
| 0x02   	| KingsFieldMagicID 	| Third Spell     	|
| 0x03   	| KingsFieldMagicID 	| Fourth Spell    	|
| 0x04   	| KingsFieldMagicID 	| List Terminator 	|
| 0x05   	| zero byte         	| Zero Padding    	|
| 0x06   	| zero byte         	| Zero Padding    	|
| 0x07   	| zero byte         	| Zero Padding    	|