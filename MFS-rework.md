# Goals
Test

# Unlikely changes
> * Remove reliance on SYSVARS LOL derived CDS
>    * Will allow DOSes such as DR-DOS 5 and 6 to use MFS and so have R/W drives.
>    * Will allow the code to be simplified by removing the requirement to continually update location of CDS, as according to the existing code it can move.

> * Remove Dosemu's behind scenes meddling with DOS's redirection of drives
>   * Only use DOS published interface to manipulate drive redirection.

> * Config.sys - processing
>   * Emufs.sys loaded automatically somehow
>   * Lastdrive may be forced to Z
  
> * The whole LFN thing needs to be considered. Currently it uses global CDS to glean current directory for MFS drive; I think that can be avoided by storing the current directory for each redirected MFS drive using the info in the int2f/11/05 hook. I still need to understand the function of the 'truename' call, and if that can simplify things.

> * Why does the lredir2 program upcase the resource string before submitting it to the redirector? This makes it hard to find the linux path and gives potential name clashes on the linux filesystem. e.g. /tmp and /TMP

> * Remove multiple initialisation methods
>   * Switch to single init method based on the requirement that emufs.sys is loaded in config.sys. Currently MFS init is triggered on first file open. This is usually the call to open config.sys, and means that the emufs.sys based init call never performs useful work, only duplicate.

> * Initialisation
>   * Create a new MFS subhelper 0x7 to enumerate the fatfs drives to be and arrange for them to be redirected.
>   * Create a new MFS subhelper 0x8 to enumerate the and arrange for them to be redirected.

> * Update emufs.sys
>   * Call new drive setup function via inte6/MFS subfunction 0x7.
>   * Call new printer setup function via inte6/MFS subfunction 0x8.

> * Other changes
>   * uhook_lredir() will be removed as it changes drive redirection without using the DOS interface

# Done
* Initialisation
  * Have the initialisation MFS subhelper called by emufs.sys. We can guarantee after the revect changes mfs.c:dos_fs_dev() is called as the first operation expected of the redirector.
  * Create a new MFS subhelper 0x6 to return the initialisation status, so that lredir can confirm emufs.sys loading before attempting redirector operations.

* Update emufs.sys
  * Remove emufs.sys command line drive redirection facility, user can use lredir2 instead.
  * Call the init function subfunction 0x5

* Update lredir
   * Changes to UNC handling - _complete see c4120d6_
   * Remove the MFS initialisation code, replace with check that emufs.sys has done init.

* Config.sys - processing
  * Since config.sys can now be loaded from fatfs, substitution of the config.emufs value in the filename is done there.
