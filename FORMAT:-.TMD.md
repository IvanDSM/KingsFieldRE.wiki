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
TBD

_**Primitive Data:**_
TBD

_**Primitive Configurations:**_
TBD

