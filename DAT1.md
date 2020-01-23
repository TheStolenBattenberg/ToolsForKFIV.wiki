# DAT File Format

Simple archive format containing a table with file paths, offsets and size. The table is then followed by the raw byte content of each of these files.

### C Style Documentation
```c
typedef struct
{
    char name[52];
    uint length;
    uint lengthPadded;
    uint offset;
} File;

typedef struct
{
    uint fileLength;
    uint numFile;
    byte padding[56];
} Header;
```

### Tools
* N/A