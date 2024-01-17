# Installing other DOSes

dosemu2 is supposed to work "out of the box".
You are not supposed to install any DOS by
hands just to run dosemu2. However, if you
really want to install some particular DOS,
then you'll find the useful scripts for that
in two extra packages that we provide:
install-freedos and install-otherdos.

### install-freedos package
After installing [install-freedos](https://github.com/dosemu2/install-freedos) package,
dosemu2 will tell you what to do next, on
start-up. Namely, you'll see that message:

`FreeDOS userspace tools can be installed with: insfdusr`.

By typing `insfdusr` in DOS prompt, you'll
get most of the freedos tools installed
into c:\bin and c:\net.

### install-otherdos package
After installing [install-otherdos](https://github.com/dosemu2/install-otherdos) package,
you will need to execute the

`dosemu-install3rdpartydos`

command in your host shell. After that,
you will be able to run OpenDOS like this:

`dosemu -dos opendos702`

or svardos (FreeDOS distribution) like this:

`dosemu -dos svardos`

### installing some other DOS
There are too many DOSes out there
to provide the installer scripts for
each one. But in most cases all you
need to do is to put the system files
(like `io.sys`, `msdos.sys`) to
`~/.dosemu/drive_c` and dosemu2 will
boot that DOS.