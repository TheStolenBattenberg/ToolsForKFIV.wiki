# TX2 Texture Container

to-do: write descriptions, clean up page

```c
struct TX2Header {
    unsigned int EoF;
    unsigned int numPlane;
    unsigned int reserved0;
    unsigned int reserved1;

    TX2PlaneElement planes[numPlane];
};

struct TX2PlaneElement {
    unsigned int offset;
    unsigned int unknown_0x04;
    unsigned int unknown_0x08;
    unsigned int unknown_0x0c;  
};

struct TX2Header {
    //48 Bytes, of unknown type/use
    
}