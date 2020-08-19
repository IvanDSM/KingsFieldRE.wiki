This page describes the basic types used in King's Field. These are usually numerical types that are easily represented as enumeration types.

All names were created by @IvanDSM during the reverse engineering and are not representative of the original names used by From Software.

# Type index
[KingsFieldBool](#KingsFieldBool)

[KingsFieldEntityMeshID](#KingsFieldEntityMeshID)

[KingsFieldItemID](#KingsFieldItemID)

[KingsFieldMagicID](#KingsFieldMagicID)

[KingsFieldMessageID](#KingsFieldMessageID)

[KingsFieldObjectID](#KingsFieldObjectID)

## KingsFieldBool
Length: 1 byte

The KingsFieldBool type is a boolean-esque type that is false when it is equal to 0xff and true when it is equal to anything else.

| Hex value | Description |
|-----------|-------------|
| 0x??      | True        |
| 0xff      | False       |

## KingsFieldEntityMeshID
Length: 1 byte

This enumeration value is used in the entity structure to describe what mesh an entity instance uses. Changing it affects what mesh the game displays for a given entity instance. Items not listed in the table below hang the game.

Information on the Mesh IDs was mostly derived from [Shrine Maiden's cheat code list for KF2](http://mikosans.web.fc2.com/code/kings-field-2.html).

| Value 	| Mesh                             	|
|-------	|----------------------------------	|
| 0x00  	| Green Slime                      	|
| 0x01  	| Poison Slime                     	|
| 0x02  	| Sigill                           	|
| 0x03  	| Unused                           	|
| 0x04  	| Baltail                          	|
| 0x05  	| Baltail (Tail)                   	|
| 0x06  	| Sting Fly                        	|
| 0x07  	| Sting Fly (Tail)                 	|
| 0x08  	| Unused                           	|
| 0x09  	| Fire Elemental                   	|
| 0x0a  	| Ghost                            	|
| 0x0b  	| Reik                             	|
| 0x0c  	| Green Slime                      	|
| 0x0d  	| Green Slime                      	|
| 0x0e  	| Head Eater                       	|
| 0x0f  	| Mogle                            	|
| 0x10  	| S-Knight                         	|
| 0x11  	| Necron's Soldier                 	|
| 0x12  	| Archer                           	|
| 0x13  	| Green Slime                      	|
| 0x14  	| Unused                           	|
| 0x15  	| Skeleton                         	|
| 0x16  	| Termite                          	|
| 0x17  	| Kald                             	|
| 0x18  	| Psythe                           	|
| 0x19  	| Giant Termite                    	|
| 0x1a  	| Red Spike Ball (?)               	|
| 0x1b  	| Log Stalker                      	|
| 0x1c  	| Demon Lord                       	|
| 0x1d  	| Kraken (Body)                    	|
| 0x1e  	| Kraken (Head)                    	|
| 0x1f  	| Earth Elemental                  	|
| 0x20  	| Refma                            	|
| 0x21  	| Tarn                             	|
| 0x22  	| Copper Knight                    	|
| 0x23  	| Dias Bagil                       	|
| 0x24  	| Green Slime (Death)              	|
| 0x25  	| Green Slime (Death)              	|
| 0x26  	| Green Slime (Death)              	|
| 0x27  	| Guyra                            	|
| 0x28  	| Salamander                       	|
| 0x29  	| Cable (?, might be Flame Spirit) 	|
| 0x2a  	| Billent                          	|
| 0x2b  	| Green Slime (Death)              	|
| 0x2c  	| SkeletonOfOneEyedGiant           	|
| 0x2d  	| The Picture of a King            	|
| 0x2e  	| Mecha Demon Lord                 	|
| 0x2f  	| Mecha Termite                    	|
| 0x30  	| Mecha Reik                       	|
| 0x31  	| Magician's Lamp                  	|
| 0x32  	| Bitt                             	|
| 0x33  	| Refma                            	|
| 0x34  	| Unused                           	|
| 0x35  	| Unused                           	|
| 0x36  	| Unused                           	|
| 0x37  	| Unused                           	|
| 0x38  	| Unused                           	|
| 0x39  	| Unused                           	|
| 0x3a  	| Unused                           	|
| 0x3b  	| Unused                           	|
| 0x3c  	| Unused                           	|
| 0x3d  	| Unused                           	|
| 0x3e  	| Unused                           	|
| 0x3f  	| Unused                           	|
| 0x40  	| Cellfy Foss                      	|
| 0x41  	| Cellfy Foss                      	|
| 0x42  	| Raffy Foss                       	|
| 0x43  	| Jose Harven                      	|
| 0x44  	| Unused                           	|
| 0x45  	| Unused                           	|
| 0x46  	| Nola Bagil                       	|
| 0x47  	| Unused                           	|
| 0x48  	| Unused                           	|
| 0x49  	| Meryl                            	|
| 0x4a  	| Gigi Budwell                     	|
| 0x4b  	| Unused                           	|
| 0x4c  	| Gigi Budwell (Watering)          	|
| 0x4d  	| Teo Budwell                      	|
| 0x4e  	| Teo Budwell (With Gigi)          	|
| 0x4f  	| Teo Budwell (Mowing)             	|
| 0x50  	| Karen Shore                      	|
| 0x51  	| Leon Shore                       	|
| 0x52  	| Leon Shore (Watering)            	|
| 0x53  	| Al Hunt                          	|
| 0x54  	| Harris Carvitto                  	|
| 0x55  	| Fai Fadlin                       	|
| 0x56  	| Cliff Lore                       	|
| 0x57  	| Rand Ferrer                      	|
| 0x58  	| David Tabler                     	|
| 0x59  	| Dalf Vice                        	|
| 0x5a  	| Radd Bilheim                     	|
| 0x5b  	| Krola Amgun                      	|
| 0x5c  	| Krola Amgun (Cooking)            	|
| 0x5d  	| Sandler Amgun                    	|
| 0x5e  	| Sandler Amgun                    	|
| 0x5f  	| Mark Wozz                        	|
| 0x60  	| Earnest Clyde                    	|
| 0x61  	| Kehl Hunt                        	|
| 0x62  	| Kehl Hunt                        	|
| 0x63  	| Karen Shore (Chair)              	|
| 0x64  	| Unused                           	|
| 0x65  	| Unused                           	|
| 0x66  	| Unused                           	|
| 0x67  	| Unused                           	|
| 0x68  	| Jose Haven (Death)               	|
| 0x69  	| Saint Grave                      	|
| 0x6a  	| Earnest Clyde (Sitting)          	|
| 0x6b  	| Dragon Grass                     	|
| 0x6c  	| Jose Haven (Death)               	|
| 0x6d  	| Miria                            	|
| 0x80  	| Transparent                      	|

## KingsFieldItemID
Length: 1 byte

This enumeration type is a subset of KingsFieldObjectID. This is commonly used to denominate items in King's Field. It includes types that are not valid items in the game, and most of them break the game when it attempts to display them. Unused items that don't break the game are noted with asterisks below.

| Value 	| Item                                	|
|-------	|-------------------------------------	|
| 0x00  	| Weapon: Dagger                      	|
| 0x01  	| Weapon: Short Sword                 	|
| 0x02  	| Weapon: Knight Sword                	|
| 0x03  	| Weapon: Morning Star                	|
| 0x04  	| Weapon: Battle Hammer               	|
| 0x05  	| Weapon: Bastard Sword               	|
| 0x06  	| Weapon: Crescent Axe                	|
| 0x07  	| Weapon: A                           	|
| 0x08  	| Weapon: A                           	|
| 0x09  	| Weapon: Flame Sword                 	|
| 0x0a  	| Weapon: Shiden                      	|
| 0x0b  	| Weapon: Spider                      	|
| 0x0c  	| Weapon: Ice Blade                   	|
| 0x0d  	| Weapon: Seath's Sword               	|
| 0x0e  	| Weapon: Moonlight Sword             	|
| 0x0f  	| Weapon: Dark Slayer                 	|
| 0x10  	| Weapon: Bow                         	|
| 0x11  	| Weapon: Arbalest                    	|
| 0x12  	| Weapon: A                           	|
| 0x13  	| Weapon: A                           	|
| 0x14  	| Weapon: A                           	|
| 0x15  	| Head: Iron Mask                     	|
| 0x16  	| Head: Knight Helm                   	|
| 0x17  	| Head: Great Helm                    	|
| 0x18  	| Head: Blood Crown                   	|
| 0x19  	| Head: Lightning Helm                	|
| 0x1a  	| Head: Seath's Helm                  	|
| 0x1b  	| Head: A                             	|
| 0x1c  	| Body: Breast Plate                  	|
| 0x1d  	| Body: Knight Plate                  	|
| 0x1e  	| Body: Ice Armor                     	|
| 0x1f  	| Body: Dark Armor                    	|
| 0x20  	| Body: Seath's Armor                 	|
| 0x21  	| Body: A                             	|
| 0x22  	| Shield: Leather Shield              	|
| 0x23  	| Shield: Large Shield                	|
| 0x24  	| Shield: Moon Guard                  	|
| 0x25  	| Shield: Crystal Guard               	|
| 0x26  	| Shield: Skull Shield                	|
| 0x27  	| Shield: Seath's Shield              	|
| 0x28  	| Shield: A                           	|
| 0x29  	| Arms: Iron Gloves                   	|
| 0x2a  	| Arms: Stone Hands                   	|
| 0x2b  	| Arms: Silver Arms                   	|
| 0x2c  	| Arms: Demon's Hands                 	|
| 0x2d  	| Arms: Ruinous Gloves                	|
| 0x2e  	| Arms: A                             	|
| 0x2f  	| Feet: Iron Boots                    	|
| 0x30  	| Feet: Leg Guarders                  	|
| 0x31  	| Feet: Silver Boots                  	|
| 0x32  	| Feet: Death Walkers                 	|
| 0x33  	| Feet: Ruinous Boots                 	|
| 0x34  	| Feet: A                             	|
| 0x35  	| Equipable Item: Scorpion's Bracelet 	|
| 0x36  	| Equipable Item: Seath's Tear        	|
| 0x37  	| Equipable Item: Seath's Bracelet    	|
| 0x38  	| Equipable Item: Earth Ring          	|
| 0x39  	| Equipable Item: Psycpros' Collar    	|
| 0x3a  	| Equipable Item: Amulet of Mist      	|
| 0x3b  	| Equipable Item: Lightwave Ring      	|
| 0x3c  	| Item: Dummy (doesn't appear)        	|
| 0x3d  	| Item: Dummy (doesn't appear)        	|
| 0x3e  	| Item: Dummy (doesn't appear)        	|
| 0x3f  	| Item: Dummy (doesn't appear)        	|
| 0x40  	| Item: Dummy (doesn't appear)        	|
| 0x41  	| Item: Dummy (doesn't appear)        	|
| 0x42  	| Item: Dummy (doesn't appear)        	|
| 0x43  	| Item: Pirate's Map                  	|
| 0x44  	| Item: Miner's Map                   	|
| 0x45  	| Item: Necron's Map                  	|
| 0x46  	| Item: Gold Coin                     	|
| 0x47  	| Item: Blood Stone                   	|
| 0x48  	| Item: Moon Stone                    	|
| 0x49  	| Item: Verdite                       	|
| 0x4a  	| Item: Earth Herb                    	|
| 0x4b  	| Item: Antidote                      	|
| 0x4c  	| Item: Dragon Crystal                	|
| 0x4d  	| Item: Blue Potion                   	|
| 0x4e  	| Item: Red Potion                    	|
| 0x4f  	| Item: Green Potion                  	|
| 0x50  	| Item: Gold Potion                   	|
| 0x51  	| Item: A Potion                      	|
| 0x52  	| Item: Crystal Flask                 	|
| 0x53  	| Item: Figure of Seath               	|
| 0x54  	| Item: Phantom Rod                   	|
| 0x55  	| Item: Truth Glass                   	|
| 0x56  	| Item: Seath's Plume                 	|
| 0x57  	| Item: Demon's Pick                  	|
| 0x58  	| Item: Harvine's Flute               	|
| 0x59  	| Item: Ground Bell                   	|
| 0x5a  	| Item: Fire Crystal                  	|
| 0x5b  	| Item: Water Crystal                 	|
| 0x5c  	| Item: Earth Crystal                 	|
| 0x5d  	| Item: Wind Crystal                  	|
| 0x5e  	| Item: Light Crystal                 	|
| 0x5f  	| Item: Dark Crystal                  	|
| 0x60  	| Item: Crystal                       	|
| 0x61  	| Item: Crystal Shard                 	|
| 0x62  	| Item: A (Ring)                      	|
| 0x63  	| Item: Elf's Key                     	|
| 0x64  	| Item: Pirate's Key                  	|
| 0x65  	| Item: Skull's Key                   	|
| 0x66  	| Item: Jail's Key                    	|
| 0x67  	| Item: Rhombus Key                   	|
| 0x68  	| Item: Harvine's Key                 	|
| 0x69  	| Item: Dragon Stone                  	|
| 0x6a  	| Item: Magician's Key                	|
| 0x6b  	| Item: Silver Key                    	|
| 0x6c  	| Item: Gold Key                      	|
| 0x6d  	| Item: Shrine Key                    	|
| 0x6e  	| Item: A (Herb)                      	|
| 0x6f  	| Item: Moon Gate                     	|
| 0x70  	| Item: Star Gate                     	|
| 0x71  	| Item: Sun Gate                      	|
| 0x72  	| Item: Moon Key                      	|
| 0x73  	| Item: Star Key                      	|
| 0x74  	| Item: Sun Key                       	|
| 0x75  	| Item: Arrow for the Bow             	|
| 0x76  	| Item: Elf's Bolt                    	|
| 0x77  	| Item: A (Herb)                      	|
| 0xff  	| None                                	|

## KingsFieldMagicID
Length: 1 byte and 4 byte versions

This enumeration type is used to denominate items in King's Field. The actual amount of spells in the game is greater than what' listed in the table below, but the unlisted spells cannot be learned by the player and as such there are no proper names for them. These spells will be studied in the future.

| Value 	| Magic                 	|
|-------	|-----------------------	|
| 0x00  	| Water: Water Fall     	|
| 0x01  	| Earth: Stone          	|
| 0x02  	| Earth: Earth Wave     	|
| 0x03  	| Earth: Meteor         	|
| 0x04  	| Wind: Wind Cutter     	|
| 0x05  	| Wind: Ice Storm       	|
| 0x06  	| Wind: Freeze          	|
| 0x07  	| Fire: Fire Ball       	|
| 0x08  	| Fire: Fire Wall       	|
| 0x09  	| Fire: Fire Storm      	|
| 0x0a  	| Fire: Flame           	|
| 0x0b  	| Light: Lightning Volt 	|
| 0x0c  	| Light: Flash          	|
| 0x0d  	| Water: Seath          	|
| 0x0e  	| Water: Dispoison      	|
| 0x0f  	| Water: Resist Fire    	|
| 0x10  	| Earth: Earth Heal     	|
| 0x11  	| Wind: Missile Shield  	|
| 0x12  	| Light: Light          	|
| 0x13  	| Light: Breath         	|
| 0xff  	| None                  	|

## KingsFieldMessageID
Length: 1 byte and 4 byte versions

This enumeration type is used to denominate the status update messages that appear at the bottom of the screen in King's Field. 

| Value 	| Message              	|
|-------	|----------------------	|
| 0x00  	| Level Up             	|
| 0x01  	| Magic Learned        	|
| 0x02  	| Locked               	|
| 0x03  	| Sealed               	|
| 0x04  	| Wrong Key            	|
| 0x05  	| Nothing There        	|
| 0x06  	| Empty                	|
| 0x07  	| Dead                 	|
| 0x08  	| A Broken Sword       	|
| 0x09  	| Bones                	|
| 0x0a  	| A Warrior's Grave    	|
| 0x0b  	| Teo's Body           	|
| 0x0c  	| A Dead Crystal Miner 	|
| 0x0d  	| A Soldier of Verdite 	|
| 0x0e  	| A Tree               	|
| 0x0f  	| Dragon Grass         	|
| 0x10  	| A Guidepost          	|
| 0x11  	| The Pillar of Wind   	|
| 0x12  	| Can't Carry Any More 	|
| 0x13  	| Not Accepted         	|
| 0x14  	| Nothing Happens      	|
| 0x15  	| (X) Gold             	|
| 0x16  	| Drew Some Water      	|
| 0x17  	| A Grave              	|
| 0x18  	| A Broken Shovel      	|
| 0x19  	| The Elf's Grave      	|
| 0x1a  	| The Miner's Grave    	|
| 0x1b  	| The Soldier's Grave  	|
| 0x1c  	| Harris's Grave       	|
| 0x1d  	| The Samurai's Grave  	|
| 0x1e  	| The Magician's Lamp  	|
| 0x1f  	| Strength Gained      	|
| 0x20  	| Magic Gained         	|
| 0x21  	| A Culture Medium     	|
| 0x22  	| Lost The Effect      	|
| 0xff  	| None                 	|

## KingsFieldObjectID
Length: 4 bytes

This enumeration type is used for both items and scenery objects. 

| Value  	| Object                              	|
|--------	|-------------------------------------	|
| 0x0    	| Weapon: Dagger                      	|
| 0x1    	| Weapon: Short Sword                 	|
| 0x2    	| Weapon: Knight Sword                	|
| 0x3    	| Weapon: Morning Star                	|
| 0x4    	| Weapon: Battle Hammer               	|
| 0x5    	| Weapon: Bastard Sword               	|
| 0x6    	| Weapon: Crescent Axe                	|
| 0x7    	| Weapon: A1                          	|
| 0x8    	| Weapon: A2                          	|
| 0x9    	| Weapon: Flame Sword                 	|
| 0xa    	| Weapon: Shiden                      	|
| 0xb    	| Weapon: Spider                      	|
| 0xc    	| Weapon: Ice Blade                   	|
| 0xd    	| Weapon: Seaths Sword                	|
| 0xe    	| Weapon: Moonlight Sword             	|
| 0xf    	| Weapon: Dark Slayer                 	|
| 0x10   	| Weapon: Bow                         	|
| 0x11   	| Weapon: Arbalest                    	|
| 0x12   	| Weapon: A3                          	|
| 0x13   	| Weapon: A4                          	|
| 0x14   	| Weapon: A5                          	|
| 0x15   	| Head: Iron Mask                     	|
| 0x16   	| Head: Knight Helm                   	|
| 0x17   	| Head: Great Helm                    	|
| 0x18   	| Head: Blood Crown                   	|
| 0x19   	| Head: Lightning Helm                	|
| 0x1a   	| Head: Seaths Helm                   	|
| 0x1b   	| Head: A                             	|
| 0x1c   	| Body: Breast Plate                  	|
| 0x1d   	| Body: Knight Plate                  	|
| 0x1e   	| Body: Ice Armor                     	|
| 0x1f   	| Body: Dark Armor                    	|
| 0x20   	| Body: Seaths Armor                  	|
| 0x21   	| Body: A                             	|
| 0x22   	| Shield: Leather Shield              	|
| 0x23   	| Shield: Large Shield                	|
| 0x24   	| Shield: Moon Guard                  	|
| 0x25   	| Shield: Crystal Guard               	|
| 0x26   	| Shield: Skull Shield                	|
| 0x27   	| Shield: Seaths Shield               	|
| 0x28   	| Shield: A                           	|
| 0x29   	| Arms: Iron Gloves                   	|
| 0x2a   	| Arms: Stone Hands                   	|
| 0x2b   	| Arms: Silver Arms                   	|
| 0x2c   	| Arms: Demons Hands                  	|
| 0x2d   	| Arms: Ruinous Gloves                	|
| 0x2e   	| Arms: A                             	|
| 0x2f   	| Feet: Iron Boots                    	|
| 0x30   	| Feet: Leg Guarders                  	|
| 0x31   	| Feet: Silver Boots                  	|
| 0x32   	| Feet: Death Walkers                 	|
| 0x33   	| Feet: Ruinous Boots                 	|
| 0x34   	| Feet: A                             	|
| 0x35   	| Equip Item: Scorpions Bracelet      	|
| 0x36   	| Equip Item: Seaths Tear             	|
| 0x37   	| Equip Item: Seaths Bracelet         	|
| 0x38   	| Equip Item: Earth Ring              	|
| 0x39   	| Equip Item: Psycpros Collar         	|
| 0x3a   	| Equip Item: Amulet Of Mist          	|
| 0x3b   	| Equip Item: Lightwave Ring          	|
| 0x3c   	| Dummy Item1                         	|
| 0x3d   	| Dummy Item2                         	|
| 0x3e   	| Dummy Item3                         	|
| 0x3f   	| Dummy Item4                         	|
| 0x40   	| Dummy Item5                         	|
| 0x41   	| Dummy Item6                         	|
| 0x42   	| Dummy Item7                         	|
| 0x43   	| Item: Pirates Map                   	|
| 0x44   	| Item: Miners Map                    	|
| 0x45   	| Item: Necrons Map                   	|
| 0x46   	| Item: Gold Coin                     	|
| 0x47   	| Item: Blood Stone                   	|
| 0x48   	| Item: Moon Stone                    	|
| 0x49   	| Item: Verdite                       	|
| 0x4a   	| Item: Earth Herb                    	|
| 0x4b   	| Item: Antidote                      	|
| 0x4c   	| Item: Dragon Crystal                	|
| 0x4d   	| Item: Blue Potion                   	|
| 0x4e   	| Item: Red Potion                    	|
| 0x4f   	| Item: Green Potion                  	|
| 0x50   	| Item: Gold Potion                   	|
| 0x51   	| Item: A Potion                      	|
| 0x52   	| Item: Crystal Flask                 	|
| 0x53   	| Item: Figure Of Seath               	|
| 0x54   	| Item: Phantom Rod                   	|
| 0x55   	| Item: Truth Glass                   	|
| 0x56   	| Item: Seaths Plume                  	|
| 0x57   	| Item: Demons Pick                   	|
| 0x58   	| Item: Harvines Flute                	|
| 0x59   	| Item: Ground Bell                   	|
| 0x5a   	| Item: Fire Crystal                  	|
| 0x5b   	| Item: Water Crystal                 	|
| 0x5c   	| Item: Earth Crystal                 	|
| 0x5d   	| Item: Wind Crystal                  	|
| 0x5e   	| Item: Light Crystal                 	|
| 0x5f   	| Item: Dark Crystal                  	|
| 0x60   	| Item: Crystal                       	|
| 0x61   	| Item: Crystal Shard                 	|
| 0x62   	| Item: A Ring                        	|
| 0x63   	| Item: Elfs Key                      	|
| 0x64   	| Item: Pirates Key                   	|
| 0x65   	| Item: Skull Key                     	|
| 0x66   	| Item: Jail Key                      	|
| 0x67   	| Item: Rhombus Key                   	|
| 0x68   	| Item: Harvines Key                  	|
| 0x69   	| Item: Dragon Stone                  	|
| 0x6a   	| Item: Magicians Key                 	|
| 0x6b   	| Item: Silver Key                    	|
| 0x6c   	| Item: Gold Key                      	|
| 0x6d   	| Item: Shrine Key                    	|
| 0x6e   	| Item: A Herb                        	|
| 0x6f   	| Item: Moon Gate                     	|
| 0x70   	| Item: Star Gate                     	|
| 0x71   	| Item: Sun Gate                      	|
| 0x72   	| Item: Moon Key                      	|
| 0x73   	| Item: Star Key                      	|
| 0x74   	| Item: Sun Key                       	|
| 0x75   	| Item: Arrow For The Bow             	|
| 0x76   	| Item: Elfs Bolt                     	|
| 0x77   	| Item: A Herb 2                      	|
| 0x78   	| Wooden Chest Lid                    	|
| 0x79   	| Wooden Chest Body                   	|
| 0x7a   	| Stone Chest Lid                     	|
| 0x7b   	| Stone Chest Body                    	|
| 0x7c   	| Square Well                         	|
| 0x7d   	| Knocker Door Right                  	|
| 0x7e   	| Knocker Door Left                   	|
| 0x7f   	| Big Grey Door Right                 	|
| 0x80   	| Big Grey Door Left                  	|
| 0x81   	| Big Rough Stone Door                	|
| 0x82   	| Secret Door                         	|
| 0x83   	| Wall With Secret                    	|
| 0x84   	| Jail Door                           	|
| 0x85   	| Seaths Fountain Door Left           	|
| 0x86   	| Seaths Fountain Door Right          	|
| 0x87   	| Big Stone Door                      	|
| 0x88   	| Small Table                         	|
| 0x8a   	| Wall With Secret 2                  	|
| 0x8b   	| Rhombus Key Door                    	|
| 0x8c   	| Colosseum Door                      	|
| 0x8d   	| A Soldier Of Verdite                	|
| 0x8f   	| Bones                               	|
| 0x90   	| Bones 2                             	|
| 0x91   	| Mad Scientist Light Crystal Machine 	|
| 0x92   	| Dead Crystal Miner                  	|
| 0x93   	| Dead Dude (rename me)               	|
| 0x95   	| Samurais Grave                      	|
| 0x97   	| Miners Grave Maybe                  	|
| 0x98   	| The Soldiers Grave                  	|
| 0x99   	| Elfs Grave                          	|
| 0x9a   	| Some Grave                          	|
| 0x9b   	| Some Broken Grave                   	|
| 0x9c   	| Some Broken Grave 2                 	|
| 0x9d   	| Pillar Of Wind                      	|
| 0x9e   	| Sign                                	|
| 0x9f   	| Harvine Castle Sign                 	|
| 0xa0   	| Wall Writing                        	|
| 0xa1   	| Wall Writing2                       	|
| 0xa2   	| Wall Writing3                       	|
| 0xa3   	| The Magicians Lamp                  	|
| 0xa5   	| Mine Sign                           	|
| 0xa8   	| Earth Elemental Statue              	|
| 0xa9   	| Copper Knight Statue                	|
| 0xaa   	| Demon Lord Statue                   	|
| 0xab   	| Tarn Statue                         	|
| 0xac   	| Stone Pillar                        	|
| 0xad   	| Mad Scientist Box                   	|
| 0xb1   	| Minecart                            	|
| 0xb3   	| Barrel                              	|
| 0xb4   	| Bucket                              	|
| 0xb6   	| Wooden Thing (rename me)            	|
| 0xb8   	| Rhombus Key Slot                    	|
| 0xb9   	| Skull Key Slot                      	|
| 0xba   	| Slot For Something (rename me)      	|
| 0xbb   	| Dragon Stone Slot                   	|
| 0xbc   	| Shrine Key Slot                     	|
| 0xbd   	| Guidepost                           	|
| 0xbf   	| Seaths Fountain Pillar              	|
| 0xc1   	| WHAT THE FUCK Statue                	|
| 0xc2   	| Harvines Castle Door                	|
| 0xc3   	| Water Well                          	|
| 0xc8   	| Swinging Scythe                     	|
| 0xc9   	| Swinging Spike Ball                 	|
| 0xca   	| Wall With Spike Trap                	|
| 0xcb   	| Big Wall Tile (rename me)           	|
| 0xcc   	| Skull Key Water Obstacle            	|
| 0xcd   	| Green Wall Cross (rename me)        	|
| 0xce   	| Green Wall Trapdoor Maybe           	|
| 0xd1   	| Green Wall With Secret1             	|
| 0xd2   	| Drawbridge Switch                   	|
| 0xd3   	| Some Door Handle (rename me)        	|
| 0xd5   	| Green Wall With Spike Trap          	|
| 0xd6   	| Green Wall With Secret 2            	|
| 0xe6   	| Savepoint                           	|
| 0xe7   	| Guyra Teleport Cube                 	|
| 0xf0   	| Load Area                           	|
| 0xf5   	| Daytime Skybox                      	|
| 0xf7   	| Nighttime Skybox                    	|
| 0xf8   	| Moon                                	|
| 0xf9   	| Nighttime Skybox 2                  	|
| 0xff   	| None                                	|
| 0x100  	| Cross Feet Table                    	|
| 0x101  	| Table With Thingie                  	|
| 0x102  	| X Feet Table                        	|
| 0x103  	| Chair                               	|
| 0x104  	| Tiny X Feet Table                   	|
| 0x105  	| Stool                               	|
| 0x106  	| Harvines Throne                     	|
| 0x107  	| Shovel And Hammer                   	|
| 0x108  	| A Broken Sword                      	|
| 0x109  	| Golden Thing (rename me)            	|
| 0x10a  	| Stone Thing (rename me)             	|
| 0x10b  	| Stone Thing 2 (rename me)           	|
| 0x10c  	| Stone Thing 3 (rename me)           	|
| 0x10e  	| Tree                                	|
| 0x110  	| Stone Goblet With Lava (rename me)  	|
| 0x111  	| Weird Pillar (rename me)            	|
| 0x112  	| Small Weird Pillar (rename me)      	|
| 0x113  	| Demon Lord From Mad Scientist Tube  	|
| 0x114  	| Mad Scientist Tube                  	|
| 0x115  	| Lantern                             	|
| 0x116  	| Dragon Grass                        	|
| 0x117  	| Wall Torch                          	|
| 0x118  	| Ceiling Torch                       	|
| 0x11a  	| Bed                                 	|
| 0x11b  	| Small Bed                           	|
| 0x11c  	| Simple Stool Maybe (rename me)      	|
| 0x11d  	| Shelf                               	|
| 0x11e  	| Small Stack Of Logs                 	|
| 0x11f  	| Red Flower                          	|
| 0x120  	| White Pink Flower                   	|
| 0x121  	| Three Stones                        	|
| 0xffff 	| WTF                                 	|