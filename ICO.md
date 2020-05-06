# ICO File Format

Sony file format used for storing PS2 memory card icons. One of a few non-custom formats in the KFIV ISO.

### C Style Documentation
```c
typedef struct {
    uint version;      //file version / magic number
    uint numShape;     //Number of blend targets
    uint attribute;
    uint aa1Coeff;     //anti aliasing
} Header;

typedef struct {
    uint numVertex;
    
    struct Shape {
        short position[4][numVertex]         //Fixed point. Divide each short by 1024 to get the float value
    }

    short normal[4][numVertex];              //Fixed point. Divide each short by 4096 to get the float value
    short texcoord[2][numVertex];            //Fixed point. Divide each short by 4096 to get the float value
    ubyte colour[4][numVertex];              //rgba colour
} Model;

typedef struct {
    uint numSequence;    //Number of sequences

    struct Sequence {
        uint lenFrame;
        float speed;
        uint playOffset;
        uint numKeyShape;
   
        struct KeyShape
        {
            uint shapeID;
            uint numKey;
            
            struct Key
            {
                float time;
                float value;
            }
        }
    }
} Animation;
```

Anything after the animation section will be a texture, in a headerless PSMCT16 format with possible RLE compression.