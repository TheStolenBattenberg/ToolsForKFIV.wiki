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
    uint offUkn0C;       //Offset to ???. 0'ed When non existent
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
    DMAHeader ukn60;     //???. Contains length of the following 
    byte numVertex;      //Number of vertices in the tristrip
    byte[] ukn71;        //Length 15: ??? (Vertex Format?)
    DMAHeader ukn80;     //???. Contains length of the following 
    Vertex[] vertices;   //Length 32 * numVertex
    byte[] uknEof;       //Length 16: ???
} Tristrip;

typedef struct
{
    Vector3 translation; //Translation of the mesh
    Vector3 rotation;    //Rotation of the mesh
    Vector3 scale;       //Scale of the mesh
    uint offTristrips;   //Offset to this meshes tristrips
    uint numTristrips;   //Number of tristrips in the mesh
    uint ukn2C;          //???
} Mesh;
```

### Tools
* OMDtoOBJ