# .RTIM File Format
RTIM files are a simplified version of the standard Sony PlayStation 1 .TIM format and are used in early From Software games. They are composed of four sections and only support indexed colour images (4bpp, 8bpp)

RTIM files usually have multiple graphics stored back to back in a sort of pesudo image archive, which means the pattern of the 4 sections repeats.

_Sections are in the order they appear unless it is stated otherwise._

_**CLUT Header:**_
```c
struct CLUTHeader {
    unsigned short clutX;
    unsigned short clutY;
    unsigned short clutW;
    unsigned short clutH;
    unsigned short clutXDuplicate;
    unsigned short clutYDuplicate;
    unsigned short clutWDuplicate;
    unsigned short clutHDuplicate;
};
```
'**clutX**' and '**clutY**' are the position of the CLUT data in PS1 video ram. '**clutW**' and '**clutH**' are the width and height, and could also be considered to be the 'number of colours in each CLUT' and 'CLUT count' respectively, but in order to relate this to the .TIM document more closely the names in the structure above have been chosen.

The duplicates are exactly what they say, duplicates of the data before them.

_**CLUT:**_
```c
struct CLUT {
    unsigned short colours[];
};
```
The length of '**colours[]**' is equal to '**clutW**' * '**clutH**' from the CLUTHeader.

Each colour is in ARGB1555 format, meaning 1 bit is dedicated to alpha and 5 bits are dedicated to each colour channel.

_**Image Header:**_
```c
struct ImageHeader {
    unsigned short imageX;
    unsigned short imageY;
    unsigned short imageW;
    unsigned short imageH;
    unsigned short imageXDuplicate;
    unsigned short imageYDuplicate;
    unsigned short imageWDuplicate;
    unsigned short imageHDuplicate;
};
```
As with the CLUT, '**imageX**' and '**imageY**' are the location of the image data in PS1 VRAM, and '**imageH**' is the height of the data.

Depending on the bits per pixel of the image, '**imageW**' will be divided by 4 in the case of a 4bpp image, or 2 in the case of a 8bpp image.

_**Image:**_
```c
struct Image {
    unsigned short packedIndices[];
};
```

The length of '**packedIndices[]**' is equal to '**imageW**' * '**imageH**' from the ImageHeader.

Each value in '**packedIndices[]**' is equal to a number of colour indices in the CLUT and the number of indices depends on the bits per pixel of the image.

In 8bpp, indices will be 8 bits wide, and arranged [index1, index0]

In 4bpp indices will be 4 bits wide and arranged [index3, index2, index1, index0].

