This page describes the data structure used to store the data for each player level.

## Structure table

For the first player level, Str Power Increase and Mag Power Increase are the actual Str Power and Mag Power values. For each level afterwards, they are the amount by which the powers increase in relation to the previous level.

| Offset 	| Type           	| Description                   	|
|--------	|----------------	|-------------------------------	|
| 0x00   	| unsigned short 	| HP                            	|
| 0x02   	| unsigned short 	| MP                            	|
| 0x04   	| unsigned short 	| Str Power Increase            	|
| 0x06   	| unsigned short 	| Mag Power Increase            	|
| 0x08   	| unsigned int   	| Experience for the next level 	|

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