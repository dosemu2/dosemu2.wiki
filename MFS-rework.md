# Goals

## Possible changes
> * Add support for DOSes such as DR-DOS 5 and 6 to use MFS and so have R/W drives.

> * Config.sys - processing
>   * Emufs.sys loaded automatically somehow
>   * Lastdrive may be forced to Z
  
> * Need to understand the function of the `qualify_filename` / `truename` calls and if they can simplify things regarding LFN.
>   * possibly reinstate JOIN / SUBST support for LFN on MFS drives.
>   * possibly save unix conversion of DOS current path in drives array to speed up truename lookups.

> * Why does the lredir2 program upcase the resource string before submitting it to the redirector? This makes it hard to find the linux path and gives potential name clashes on the linux filesystem. e.g. /tmp and /TMP

> * Remove the on the fly drive mapping e.g. `type \\linux\fs\etc\hosts` displays content of /etc/hosts without a DOS drive being mapped.

## Done
* Initialisation
  * Have the initialisation MFS subhelper called by emufs.sys. We can guarantee after the revect changes mfs.c:dos_fs_dev() is called as the first operation expected of the redirector.
  * Create a new MFS subhelper 0x6 to return the initialisation status, so that lredir can confirm emufs.sys loading before attempting redirector operations.
  * Restored automatic MFS initialisation for older DOS versions(< 3.30) by triggering upon open of command processor.

* Update emufs.sys
  * Remove emufs.sys command line drive redirection facility, user can use lredir2 instead.
  * Call the init function subfunction 0x5

* Update lredir
   * Changes to UNC handling - _complete see c4120d6_
   * Remove the MFS initialisation code, replace with check that emufs.sys has done init.

* Config.sys - processing
  * Since config.sys can now be loaded from fatfs, substitution of the config.emufs value in the filename is done there.

* Other changes
  * uhook_lredir() removed as it changed drive redirection without using the DOS interface

* Remove Dosemu's behind scenes meddling with DOS's redirection of drives
  * Only use DOS published interface to manipulate drive redirection.

* Remove multiple initialisation flow
  * Both emufs.sys and Dosemu automatic MFS startup use the same path of version detection, initialisation and emumeration of fatfs drives for redirection.

* SYSVARS LOL derived CDS
  * mfs.c no longer uses the global CDS array, except as a fallback for broken Freedos during DOS drive creation
  * allows the code to be simplified by removing the requirement to continually update location of CDS, as according to the existing code it can move.

* LFN
  * it used global CDS to glean current directory for MFS drive which can be avoided by storing the current directory for each redirected MFS drive using the info in the int2f/11/05 hook.

