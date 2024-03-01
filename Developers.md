## Debugging with GDB

### Running Dosemu under gdb

* Add the following to your `~/.gdbinit` file to avoid unnecessary stopping.
~~~
handle SIG34 nostop noprint
~~~

* Use the `-gdb` argument to the `dosemu` script
~~~
dosemu -gdb
~~~

* You can set breakpoints on Dosemu code easily
~~~
Reading symbols from /home/user1/dosemu2.git/2.0-pre9/bin/dosemu.bin...
(gdb) break mhp_dosbreak
Breakpoint 1 at 0x4f2880: file mhpdbgc.c, line 2959.
~~~

* You can set breakpoints on FDPP code (late loading)
~~~
(gdb) break DosGetVolumeInfo
Function "DosGetVolumeInfo" not defined.
Make breakpoint pending on future shared library load? (y or [n]) y
Breakpoint 2 (DosGetVolumeInfo) pending.
~~~

### FDPP tips and tricks

* To dereference FAR pointers in FDPP, you can add this macro to `~/.gdbinit`
~~~
macro define fp2unix(p) &lowmem_base[(p.ptr.seg<<4)+p.ptr.off]
~~~
Then use it as
~~~
(gdb) p fp2unix(cdsp)
$5 = (uint8_t *) 0x7fffc46c55a0 "C:\\"
~~~

