# OMD File Format

3D data format used inside MAP files. Vertex information is structured as a tristrip and is unindexed.

### C Style Documentation
```c
typedef struct
{
    uint lenFile;        //Total length of the OMD
    ushort numMesh;      //Total number of meshes
    ushort numTriangle;  //Total number of triangles
    uint numVertex;      //Total number of vertices
    uint offUkn0C;       //Offset to ???
} Header;

typedef struct {
    Vector4 position;    //Each component is a 16-bit fixed point number
    Vector4 normal;      //^
    Vector4 texcoord;    //^
    Vector4 colour;      //^
} Vertex;

typedef struct
{
    byte[] ukn00;        //Length 16: ???
    DMAHeader ukn10;     //???. Contains length of the following 
    GIFPacket ukn20;     //???
    GIFPacket ukn30;     //???
    GIFPacket ukn40;     //???
    GIFPacket ukn50;     //???
    DMAHeader ukn60;     //???
    byte numVertex;      //Number of vertices in the tristrip
    byte[] ukn71;        //Length 15: ???
    DMAHeader ukn80;     //???
    Vertex[] vertices;   //Length 32 * numVertex
    byte[] uknEof;       //Length 16: ???
} Tristrip;

typedef struct
{
    byte[] ukn00;        //Length 12: ???
    uint ukn0C;          //??? (so far always 0s)
    float ukn10;         //???
    float ukn14;         //???
    float ukn18;         //???
    float ukn1C;         //???
    float ukn20;         //???
    uint offTristrips;   //Offset to this meshes tristrips
    uint numTristrips;   //Number of tristrips in the mesh
    uint ukn2C;          //???
} Mesh;
```

### Tools
* OMDtoOBJ