# CHR File Format

A container format for characters and some interactive objects. Only has a header and the rest is a binary dump of the contained files.

### C Style Documentation
```c
typedef struct
{
    uint ukn00;    //Always seems to be 0x00050000
    uint offOM2;   //Offset to a OM2 file
    uint offMIX;   //Offset to a MIX file
    uint offTX2;   //Offset to a TX2 file
    uint offOMD;   //Offset to a OMD file (LOD of the OM2)
    uint offHD;    //Offset to a HD file
    uint offBD;    //Offset to a BD file
    uint lenBD;    //Length of the BD file
} Header;
```

### Tools
* CHRUnpack