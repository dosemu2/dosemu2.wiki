### Get Large Disk Space (int2f/11a3)
-------------------------------------

    AX = 11A3h
      ES:DI -> current directory structure for desired drive
    
    Return:
      CF clear if data valid
        AX = bits 31..16 of total number of blocks (unsigned)
        BX = bits 15..0 of total number of blocks (unsigned)
        CX = bits 31..16 of available number of blocks (unsigned)
        DX = bits 15..0 of available number of blocks (unsigned)
        SI = blocksize in bytes (unsigned)
    
      CF set if data invalid
        AX = DOS errno
    
    Note: This function is called by the FDPP kernel (and an as yet unreleased version of FreeDOS)
          as part of its int21/7303 get extended free space on drive function



### Get Large File Info (int2f/11a6)
------------------------------------

### Long Seek (int2f/11c2)
--------------------------

