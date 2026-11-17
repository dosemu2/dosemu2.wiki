## Get Large Disk Space (int2f/11a3)
```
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
```

This function is called by FDPP, and FreeDOS (ke2044+) as part of the int21/7303 get extended free space on drive function.

## Get Large File Info (int2f/11a6)

```
AX = 11A6h
  CF should be set
  ES:DI -> SFT entry to query (is a redirector SFT)
  DS:DX -> 52-byte buffer for file information (see below)

Return:
  CF clear if successful
    AX = 0000h
    DS:DX buffer filled in
  CF set if error
    AX = error code (0006h invalid handle)

Format of file information:
Offset  Size    Description
 00h    DWORD   file attributes (DOS attribute bits, as for int21/4300h)
 04h    QWORD   creation time (FILETIME)
 0Ch    QWORD   last access time (FILETIME)
 14h    QWORD   last write time (FILETIME)
 1Ch    DWORD   volume serial number
 20h    DWORD   file size, high 32 bits
 24h    DWORD   file size, low 32 bits
 28h    DWORD   number of links
 2Ch    DWORD   file index, high 32 bits
 30h    DWORD   file index, low 32 bits
```

The layout is the same as the buffer returned by int21/71A6 (get file information by handle). It exists because the SFT holds only a 32-bit size and a single timestamp, so a redirector has to supply the rest itself.

FILETIME values are 100ns units since 1601-01-01, converted from the host's UTC `time_t` with no time zone adjustment.

This function is called by FDPP, FreeDOS (ke2044+), EDRDOS(svardos fork) and the [SEEKEXT resident tool](https://hg.pushbx.org/ecm/seekext/) and is provided by dosemu2's mfs (redirector).

## Long Seek (int2f/11c2)
```
AX = 11C2h (formerly on AX = 1142h)
  CF should be set
  ES:DI -> SFT entry to manipulate (is a redirector SFT)
  DS:DX -> 64-bit seek value input
  CL = seek whence choice (0 SEEK_SET, 1 SEEK_CUR, 2 SEEK_EOF)

Return:
  CF clear if supported and valid,
    DS:DX buffer updated with new 64-bit seek position (from Start Of File)
  CF set if error,
    AX = error code (0001h if not supported, though error 0001h can also be returned if supported)
```

This function is called by FDPP and by the [SEEKEXT resident tool](https://hg.pushbx.org/ecm/seekext/) and is provided by dosemu2's mfs (redirector).