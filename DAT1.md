# DAT File Format

Simple archive format containing a table with file paths, offsets and size. The table is then followed by the raw byte content of each of these files.

### C Style Documentation
```c
typedef struct
{
    char name[52];        //Fixed length string with path & name of file.
    uint length;          //Length of the file
    uint lengthPadded;    //Length of the file padded to a multiple of 32K bytes
    uint offset;          //Offset to the file from the beginning of the archive
} File;

typedef struct
{
    uint fileLength;      //Total length of the DAT
    uint numFile;         //Number of files in the dat
    byte padding[56];     //56 Zero'ed bytes
} Header;
```

### Tools
* DATUnpack