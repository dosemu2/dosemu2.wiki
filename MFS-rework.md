# Goals
* Remove multiple initialisation methods
  * Switch to single init method based on the requirement that emufs.sys is loaded in config.sys
  * Stas can rewrite revectoring mechanism now that simpler initialisation method allows

* Initialisation
  * Have the initialisation function called by emufs.sys. We can guarantee after the revect changes mfs.c:dos_fs_dev() has its bx==500 function called as the first operation expected of the redirector.
  * Create a new function inte6/0x501 to return the initialisation status, so that lredir can confirm emufs.sys loading before attempting redirector operations.
  * Create a new function inte6/0x502 to enumerate the fatfs drives to be and arrange for them to be redirected.
  * Create a new function inte6/0x502 to enumerate the and arrange for them to be redirected.

* Update emufs.sys
  * Remove emufs.sys command line drive redirection facility, user can use lredir2 instead.
  * Call the init function via inte6/MFS subfunction 0x500.
  * Call new drive setup function via inte6/MFS subfunction 0x502.
  * Call new printer setup function via inte6/MFS subfunction 0x503.

* Update lredir
   * Changes to UNC handling - _complete see c4120d6_
   * Remove the MFS initialisation code, replace with check that emufs.sys has done init.

# Unlikely changes

> * Other changes
>   * uhook_lredir() will be removed as it changes drive redirection without using the DOS interface

> * Remove reliance on SYSVARS LOL derived CDS
>    * Will allow DOSes such as DR-DOS 5 and 6 to use MFS and so have R/W drives.
>    * Will allow the code to be simplified by removing the requirement to continually update location of CDS, as according to the existing code it can move.

> * Remove Dosemu's behind scenes meddling with DOS's redirection of drives
>   * Only use DOS published interface to manipulate drive redirection.

# Thoughts
* MFS has [MSCDEX](https://en.wikipedia.org/wiki/MSCDEX) cdrom support
  * is this useful and why?
* MFS has printing support
  * what does this offer? _Many LPTx ports. This was a very popular request back in dosemu1 days._
* Config.sys - processing
  * Emufs.sys loaded automatically somehow
  * Lastdrive may be forced to Z
  * Since config.sys is now loaded from fatfs, there is no opportunity to substitute the config.emufs value in the filename as the QUALIFY_FILENAME int2f/11/23 function is not called.
* The driver signature CX value is confusing, int21/5f02 suggests it can be used for the driver to decide whether to handle the call, or pass it on to the next chained redirector, but int21/5f03 shows it more as a user data save / restore facility.
  1. RBIL suggests that some known signature values are 0000h LANtastic and 4E57h ('NW') NetWare. But why would the caller want to pass that as user data when setting up redirection, perhaps RBIL example data is wrong?
  2. CX on int21/5f03 is currently being used to pass the readonly and cdrom data

* The whole LFN thing needs to be considered. Currently it uses global CDS to glean current directory for MFS drive; I think that can be avoided by storing the current directory for each redirected MFS drive using the info in the int2f/11/05 hook. I still need to understand the function of the 'truename' call, and if that can simplify things.

* Why does the lredir2 program upcase the resource string before submitting it to the redirector? This makes it hard to find the linux path and gives potential name clashes on the linux filesystem. e.g. /tmp and /TMP

* Possibly emufs.sys can establish the lastdrive value and pass it to the redirector on init. This would remove the need to access LOL last drive parameter, which is not supported across all redirector versions. This lastdrive value is available as a field in the device driver request header, but only if the device driver is of type block.
