# CSK File Format

Collision mesh data format found inside MAP files. The original name/extension for the format is only known to FromSoft, so I have given it the extension CSK in honor of Chatterskull who deciphered the format, and helped me to understand it.

### C Style Documentation
```c
typedef struct
{
    uint numGroup;
    uint offFace;
    uint offVertex;
    uint numVertex;
    uint ukn10;
    uint datSize;
    uint threadOffset1;
    uint threadOffset2;
    uint threadOffset3;
    uint threadOffset4;
    uint threadOffset5;
    uint ukn2C;          //Always 0
    uint ukn30;          //Always 0
    uint ukn34;          //Always 0
    uint ukn38;
    uint ukn3C;
} Header;
```

### Tools
