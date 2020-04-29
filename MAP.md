# MAP File Format

Bundled map data (Mesh, Collision, Texture, Coordinates etc...). Big props to Chatterskull over on reddit for analyzing and figuring out the collision and piece transform/layout data.

### C Style Documentation
The Header of the MAP format contains a list of offsets to different chunks of data that make up a KFIV level, it is 96 bytes long.
```c
typedef struct
{
    uint offEnd;                  //Offset to the end of the file
    uint offChunkPiece;           //Offset to map pieces
    uint offChunkPieceCollision;  //Offset to map piece collisions
    uint offChunkObjectA;         //Offset to object mesh & texture (1)
    uint offChunkObjectB;         //Offset to object mesh & texture (2)
    uint offChunkObjectCollision; //Offset to object collisions
    uint offChunkUnknownA;        //Offset to unknown data chunk (maybe .mix files, animations)
    uint offChunkUnknownB;        //Offset to unknown data chunk (always 0)
    uint offChunkItem;            //Offset to item mesh & texture
    uint offChunkTexture;         //Offset to piece texture
    uint offChunkSound;           //Offset to map soundfx (fire etc)
    ushort numPiece;              //Number of OMD in the Piece chunk
    ushort numPieceCollision;     //Number of CSK in the PieceCollision chunk
    ushort numObjectA;            //Number of OMD & TX2 pairs in the ObjectA chunk
    ushort numObjectB;            //Number of OM2 & TX2 pairs in the ObjectB chunk
    ushort numObjectCollision;    //Number of CSK in the ObjectCollision chunk
    ushort numAnimation;          //Number of MIX files
    ushort numUnknownB;           //Number of whatever data was in this chunk (always 0)
    ushort numItem;               //Number of OMD & TX2 pairs in the Item chunk
    ushort numStructPiece;        //Number of Piece structures
    ushort numStructUknC;         //Number of UnknownStructC
    ushort numStructObject;       //Number of object definition structures
    ushort numStructCharacter;    //Number of NPC / Creature locations
    ushort numStructItem;         //Number of item structures

    byte ukn46[26];               //No idea what the last 26 bytes are.
} Header;
```

At offset 60h is a list of an unknown structure type. There are 33 entries each 32 bytes long.
```c
typedef struct
{
    byte ukn00[32];
} UnknownStructA;
```

At offset 480h is a list of an unknown structure type. There are 64 entries each 64 bytes long.
```c
typedef struct
{
    byte ukn00[64];
} UnknownStructB;
```

At offset 1480h is an unknown section. It is 832 bytes long
```c
typedef struct
{
    byte ukn00[832];
} UnknownSectionA;
```

At offset 17C0h is a list of structures that define the layout of the level geometry. Length is variable, worked out with 128 * numStructPiece

I'm nearly willing to bet that one of those bounding boxes are what keeps the enemies from leaving there area.

```c
typedef struct
{
    float4 Position;           //Position of the map piece
    float4 Rotation;           //Rotation of the map piece
    float4 Scale;              //Scale of the map piece

    ushort renderMeshIndex;    //index of a OMD file.
    ushort collisionMeshIndex; //index of a CSK file. 0xFFFF when not present
    byte   ukn34[12];          //12 Unknown bytes.

    float4 meshMinAABB;        //First corner of the mesh bounding box
    float4 meshMaxAABB;        //Second corner of the mesh bounding box
    float4 cMeshMinAABB;       //First corner of the cmesh bounding box
    float4 cMeshMaxAABB;       //Second corner of the cmesh bounding box
} StructPiece;
```

Afterwards, comes a list of unknown structures. Length is variable, and is worked out with 64 * numStructUknC
```c
typedef struct
{
    byte ukn00[64];
} UnknownStructC;
```

```c
typedef struct
{
    byte ukn00[512];
} UnknownSectionB;
```

```c
typedef struct 
{
    Vector4 Position;	//Mesh position
    Vector4 Rotation;	//Mesh rotation
    Vector4 Scale;		//Mesh scale
	
    ushort indUkn30;
    ushort indUkn32;
    ushort indCMesh;	//Collision Mesh Index
    ushort indUkn36;
	
    byte ukn38[72];		//Unidentified Bytes
} StructObject;
```

```c
typedef struct 
{

} StructCreature;
```

```c
typedef struct 
{
    Vector4 Position;	//Mesh position
    Vector4 Rotation;	//Mesh rotation
    Vector4 Scale;		//Mesh scale
	
    ushort indDB;		//Index of the item to give
    ushort indMesh;		//Index of the mesh inside the map file
    ushort ukn34;		//Maybe to do with it being a creature drop?
	
    byte ukn36[10];		//Unidentified Bytes
} StructItem;
```

### Tools
MAPUnpack