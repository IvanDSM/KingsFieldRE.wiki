This page describes the Game Database file.

## Storage
The Game Database is stored in FDAT.T as true file 28. Its contents are as follows:
| Offset | Description                           |
|--------|---------------------------------------|
| 0x0004 | Section 1 - Object Class Declarations |
| 0x1E08 | Section 2 - Weapon Stats              |
| 0x22DC | Section 3 - Armor Stats               |
| 0x2AE0 | Section 4 - Player Level Data         |
| 0x2F94 | Section 5 - Magic Data                |
| 0x3618 | Section 6 - Unknown                   |
| 0x411C | Section 7 - Unknown                   |
| 0x4B20 | Section 8 - Unknown                   |
| 0x63AC | Section 9 - Unknown                   |

## Section 1 - Object Class Declarations

## Section 2 - Weapon Stats

## Section 3 - Armor Stats

## Section 4 - Player Level Data
This section is used to store the data for each player level.

| Offset 	| Type           	| Description                   	|
|--------	|----------------	|-------------------------------	|
| 0x00   	| unsigned short 	| HP                            	|
| 0x02   	| unsigned short 	| MP                            	|
| 0x04   	| unsigned short 	| Str Power Increase            	|
| 0x06   	| unsigned short 	| Mag Power Increase            	|
| 0x08   	| unsigned int   	| Experience for the next level 	|

For the first player level, Str Power Increase and Mag Power Increase are the actual Str Power and Mag Power values. For each level afterwards, they are the amount by which the powers increase in relation to the previous level.

Example data:

Level 1
| Description                   	| Value 	|
|-------------------------------	|-------	|
| HP                            	| 50    	|
| MP                            	| 30    	|
| Str Power Increase            	| 20    	|
| Mag Power Increase            	| 20    	|
| Experience for the next level 	| 50    	|

Level 2
| Description                   	| Value 	|
|-------------------------------	|-------	|
| HP                            	| 57    	|
| MP                            	| 34    	|
| Str Power Increase            	| 1     	|
| Mag Power Increase            	| 1     	|
| Experience for the next level 	| 110   	|

## Section 5 - Magic Data
This section contains information about the magic spells in the game such as MP cost and damage.
There are 63 instances of the structure below. Spells are indexed using the IDs from [KingsFieldMagicID](Basic-Types#KingsFieldMagicID).

| Offset | DataType | Name           |
|--------|----------|----------------|
| 0x0    | bool     | PlayerHas      |
| 0x1    | byte     | MagStaminaCost |
| 0x2    | byte     | Unknown_x02    |
| 0x3    | byte     | Unknown_x03    |
| 0x4    | byte     | StatusEffect   |
| 0x5    | byte     | Unknown_x05    |
| 0x6    | byte     | Unknown_x06    |
| 0x7    | byte     | Unknown_x07    |
| 0x8    | u_short  | SomeDmg1       |
| 0xa    | u_short  | SomeDmg2       |
| 0xc    | u_short  | SomeDmg3       |
| 0xe    | u_short  | FireDmg        |
| 0x10   | u_short  | EarthDmg       |
| 0x12   | u_short  | WindDmg        |
| 0x14   | u_short  | WaterDmg       |
| 0x16   | u_short  | MPCost         |
| 0x18   | byte     | Unknown_x18    |
| 0x19   | byte     | Unknown_x19    |

## Section 6 - Unknown
As of writing, the format of this section is unknown.

## Section 7 - Unknown
As of writing, the format of this section is unknown.

## Section 8 - Unknown
As of writing, the format of this section is unknown.

## Section 9 - Unknown
As of writing, the format of this section is unknown.