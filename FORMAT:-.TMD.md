# .TMD File Format
The .TMD file format is a general use 3D format used in many PlayStation 1 games. It is part of the SN Systems Psy-Q Library (specifically, libGS) and used extensively in early From Software games.

_Sections are in the order they appear unless it is stated otherwise._

_**Header:**_
```c
struct Header {
    unsigned int ID;
    unsigned int flags;
    unsigned int numObject;
};
```

'**ID**' is always equal to 0x41000000 in all known examples of the .TMD format.

_**Object:**_
```c
struct Object {
    unsigned int offVertex;
    unsigned int numVertex;
    unsigned int offNormal;
    unsigned int numVertex;
    unsigned int offPrimitive;
    unsigned int numPrimitive;
    signed int scale;
};
```

'**offVertex**', '**offNormal**' and '**offPrimitive**' are the offsets of each objects vertices, normals and primitives. Their value may change based on the value of '**flags**' inside the _Header_.

'**num _X_**' are the counts of each element at the given offset above them.

'**scale**' is a byproduct of .TMD models being represented with integer coordinates and is usually 0 in game files. It is for reversing the scaling required for representing floating point data as an integer (e.g - the integer vertex coordinates would be divided by scale in order to return them to floating point vertex coordinates).

There are as many _Object_ structures as the value of '**numObject**' in the header, and they are stored back to back like so: _object0_, _object1_, ..., _objectN_.

_**Vertex Data:**_

Vertex data is not a structure, but a list of _SVECTOR_ elements. This data can possibly appear anywhere in the file, as it is pointed to by the value '**offVertex**' in an _Object_ structure.

The _SVECTOR_ structure is defined as such:
```c
struct SVECTOR {
    signed short x;
    signed short y;
    signed short z;
    signed short pad;
};
```

Be weary! Vertex coordinates are technically **not** considered fixed point due to the PS1's use of integer coordinates.

_**Normal Data:**_

Like _Vertex Data_, Normal data is not a structure but a list of _SVECTOR_ elements. The data can appear anywhere in the file, as it is pointed to by '**offNormal**' in a _Object_ structure.

See _Vertex Data_ for the definition of _SVECTOR_

Normal vectors **are** fixed point numbers, with 4 bits for the integer component and 12 for the fractional component. You must divide each element of the SVECTOR by 4096 in order to retrieve the correct values.

_**Primitive Data:**_

Like _Vertex Data_, and _Normal Data_, Primitive data is a list pointed to by '**offPrimitive**' in an _Object_ structure.

Each primitive is proceeded by a small header which declares what types of data will follow, and the size of the data that follows.

```c
struct PrimitiveHeader {
    unsigned byte oLen;
    unsigned byte iLen;
    unsigned byte flags;
    unsigned byte mode;
};
```
'**oLen**' is the length of the primitive created by libGS in PS1 memory.

'**iLen**' is the length of the following primitive data, divided by four.

'**flags**' is a bitwise field, used to say how this primitive is rendered. The bit field description is as follows:
| Bits | Name | Description |
|------|------|-------------|
|   0  |  LGT | Light Source Calculation |
|   1  |  FCE | Double Sided |
|   2  |  GRD | Gradient Colours |
| 3-7  |  N/A | Reserved |


'**mode**' is a bitwise field, used to say what this primitive contains. The bit field description is as follows:
| Bits | Name | Description |
|------|------|-------------|
| 0    | TGE  | Texture Brightness Calculation |
| 1    | ABE  | Translucency processing. |
| 2    | TME  | Textured |
| 3    | Quad | Polygon is Quad |
| 4    | IIP  | Smooth Shaded
| 5-7  | Code | Primitive type |

The value of '**code**' in the bitfield above can be 0 for a Polygon, 1 for a Line or 2 for a Sprite (No examples have been found, but this is believed to be like a billboarded quad).

There are also two more bit fields used within primitive packets _CBA_ and _TSB_.



_**Primitive Configurations:**_
TBD

