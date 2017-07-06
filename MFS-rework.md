# Goals
* Remove multiple initialisation methods
  * Switch to single init method based on the requirement that emufs.sys is loaded in config.sys
  * Stas can rewrite revectoring mechanism now that simpler initialisation method allows
  
* Remove Dosemu's behind scenes meddling with mapped drives
  * Only use DOS published interface to manipulate drive mappings
  * Have the initialisation function (called by emufs.sys) enumerate the fatfs drives to be overlayed. Have int2f/11/1e/5f02 return them marked as 'configured, not mapped' via CX user data bit1.
* Remove reliance on SYSVARS LOL derived CDS
  * Will allow DOSes such as DR-DOS 5 and 6 to use MFS and so have R/W drives.
  * Will allow the code to be simplified by not needing to continually update location of CDS, as according to the existing code it can move.
* Update emufs.sys
  * Remove emufs.sys command line drive mapping facility, user can use lredir2 instead
  * Call the init function via inte6/MFS and subfunction 0x500
  * Call int21/5f/02 for each and check result for 'configured, not mapped' drives CX bit1
  * Call int21/5f/03 to map those drives requiring it.
* Update lredir2
  * Simplify lredir2 to not require LINUX\FS prefix on drive mapping, unmapping or display of such
  * Maintain lredir use of LINUX\FS prefix for compatibility

# Thoughts
* MFS has cdrom support - what does this offer, is this useful?
* MFS has printing support - what does this offer?
* Config.sys - processing
  * Emufs.sys loaded automatically somehow
  * Lastdrive may be forced to 26
* The driver signature CX value is confusing, int21/5f02 suggests it can be used for the driver to decide whether to handle the call, or pass it on to the next chained redirector, but int21/5f03 shows it more as a user data save / restore facility. If we can't use it on int21/5f03 to select the 'right' redirector in the chain, then perhaps we really do need to use the LINUX\FS prefix? This only becomes an issue if we load more than one redirector (PC-NFS, LAN MANAGER), how likely is that? Even if we can get the signature working for MFS, do other redirectors honour it? RBIL suggests that some known signature values are 0000h LANtastic and 4E57h ('NW') NetWare. The first does not look very distinctive.
* The whole LFN thing needs to be considered. Currently it uses global CDS to glean current directory for MFS drive; I think that can be avoided by storing the current directory for each mapped MFS drive using the info in the int2f/11/05 hook. I still need to understand the function of the 'truename' call, and if that can simplify things.

