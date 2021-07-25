# MOD Model/Texture Icon

```c
struct MODHeader {
    unsigned int modelLength;
    unsigned int modelOffset;
    unsigned int pixelLength;
    unsigned int pixelOffset;
};

struct MODModelChunk {
    unsigned int   modelLength;
    unsigned byte  unknown0x04;
    unsigned byte  unknown0x05;
    unsigned short unknown0x06;
    unsigned int   unknown0x08;
    unsigned int   unknown0x0c;	
    float          TranslationXYZp[4];
    float          RotationXYZp[4];
    float          ScaleXYZp[4];
    unsigned int   numTriPacket;
    unsigned int   offTriPacket;
    unsigned int   numVertex;
    unsigned int   offVertex;
    unsigned int   numSomething;
    unsigned int   offSomething;
    unsigned int   reserved1;
    unsigned int   reserved2;
};

struct MODModelTriPacket {
    unsigned short numTri;
    unsigned short unknown0x02;
    unsigned short unknown0x04;
    unsigned short unknown0x08;
    unsigned short unknown0x0a;
    unsigned short unknown0x0c;
    unsigned short unknown0x0e;
    unsigned long  unknown0x10; //Always '00 00 00 00 00 00 00 00'
    unsigned long  unknown0x18;	//Always '60 00 00 00 00 00 00 00'     
    MODModelTristrip tris[numTri];
};

struct MODModelTristrip {
    unsigned short indices[2];
    unsigned short unknown0x04[2];
    float TexUV[2];
    float NormalXYZp[4];
};
```