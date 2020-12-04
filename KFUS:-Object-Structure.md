This page describes the data structure that represents an in-game object.

## Structure table
This is a table of the known structure elements so far with their respective offsets.

The "(Gold) Amount" field is only used by gold coin objects to signal how much gold they contain.

| Offset | Type                | Name          |
|--------|---------------------|---------------|
| 0x0    | byte                | Visible¹      |
| 0x1    | undefined           |               |
| 0x2    | undefined           |               |
| 0x3    | undefined           |               |
| 0x4    | undefined           |               |
| 0x5    | byte                | LightingType? |
| 0x6    | KingsFieldObjectID  | ObjectID      |
| 0x8    | u_short             | 0x8           |
| 0xa    | u_short             | 0xa           |
| 0xc    | u_short             | 0xc           |
| 0xe    | u_short             | 0xe           |
| 0x10   | u_short             | 0x10          |
| 0x12   | undefined           |               |
| 0x13   | undefined           |               |
| 0x14   | VECTOR              | Position      |
| 0x24   | SVECTOR             | Rotation      |
| 0x2c   | SVECTOR             | Scale         |
| 0x34   | undefined2          | 0x34          |
| 0x36   | byte                | 0x36          |
| 0x37   | byte                | 0x37          |
| 0x38   | KingsFieldItemID    | KeyID         |
| 0x39   | byte                | 0x39          |
| 0x3a   | u_short             | GoldAmount    |
| 0x3c   | byte                | 0x3c          |
| 0x3d   | undefined           |               |
| 0x3e   | KingsFieldMessageID | MessageID     |
| 0x3f   | undefined           |               |
| 0x40   | pointer             | Something     |

*1 - Invisible when zero or divisible by 4.

## Credit where it's due
Some of the findings about the object structure were based off TheStolenBattenberg's Cheat Engine table and/or were found with the help of Mendzen and TheStolenBattenberg.