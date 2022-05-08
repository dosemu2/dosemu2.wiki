# default MIDI setup

By default you can configure
your games for Adlib music
(FM synth) or MPU401-UART for
GM. These options should work
out of the box, and the only
knob to note here, is
`$_fluid_sfont` that allows
you to use custom soundfont
for GM rendering. You can
also use the `$_midi_file`
and `$_wav_file` options to
capture your music to a file.

Things are getting more complicated
if you want to use MT32. First,
your dosemu2 must be built with
munt support. You can check if
it is:
```
ls /usr/lib/dosemu/*munt*
```
If it finds `libplugin_munt.so`
then you are good. Otherwise
please proceed to the [Advanced
setup](https://github.com/dosemu2/dosemu2/wiki/MIDI-setup#advanced-midi-setup)
section.
As of writing this, our fedora
builds have munt support enabled,
and ubuntu builds - not.

Now if you are still on that
section, then you need to download
Roland ROMs. Use search engine
to find them. Once downloaded,
put them to `~/.dosemu/roms`
(for example) and set
```
$_munt_roms = "roms"
```
(absolute paths are allowed too).

Now in DOS prompt you can switch
between GM and MT32 modes:
```
emusound -es gm
emusound -es mt32
```
or you can change the default
mode with `$_midi_synth` option.


# advanced MIDI setup

Suppose you got a dosemu2 build
without munt support, or there
is some other reason you prefer
to do an advanced setup.

First thing you should do to
"switch" to advanced mode, is
to set the `$_midi_driver` option.
Read carefully the comments for
that option in dosemu.conf.
It needs to list 2 drivers if
you want both GM and MT32 modes
to work, and if you only want
the advanced setup for MT32,
then you can set it this way:
```
$_midi_driver = "fluid,alsa_virmidi"
```
fluidsynth would be used for
GM as usual, but for MT32 we
set `alsa_virmidi` here.

Now we need to set up the
virtual MIDI device. Please
do:
```
amidi -l
```
If you only see this:
```
$ amidi -l
Dir Device    Name
```
then you need to load the
virmidi driver. Do it this way:
```
sudo modprobe snd-virmidi
```
Now the things should change
a lot:
```
$ amidi -l
Dir Device    Name
IO  hw:3,0    Virtual Raw MIDI (16 subdevices)
IO  hw:3,1    Virtual Raw MIDI (16 subdevices)
IO  hw:3,2    Virtual Raw MIDI (16 subdevices)
IO  hw:3,3    Virtual Raw MIDI (16 subdevices)
```
Pay attention to a device name,
which is in a form of `hw:3,x`
in this example. You can bind
the default rawmidi device to
this virtual MIDI device by
editing `/etc/asound.conf` or
`~/.asoundrc` and adding this
string to either file:
```
defaults.rawmidi.card 3
```
(3 comes from the `hw:3,x` above).
Alternatively you can set it up
this way in `.dosemurc`:
```
$_snd_plugin_params = "alsa_virmidi:dev_name=hw:3,0"
```

Now you need to run mt32d.
See [here](https://github.com/munt/munt/tree/master/mt32emu_alsadrv)
for build instructions if
you don't have it installed yet.
Run it this way:
```
mt32d -f ~/.dosemu/roms
```
(or use any other ROM path).
Now inspect the output of
```
aconnect -l
```
You should see this, among
many other strings:
```
client 128: 'MT-32' [type=user,pid=92517]
    0 'Standard        '
    1 'GM Emulation    '
```
That means that munt have
registered port 128. We can
also see our virtual MIDI
devices there:
```
client 28: 'Virtual Raw MIDI 3-0' [type=kernel,card=3]
    0 'VirMIDI 3-0     '
client 29: 'Virtual Raw MIDI 3-1' [type=kernel,card=3]
    0 'VirMIDI 3-1     '
client 30: 'Virtual Raw MIDI 3-2' [type=kernel,card=3]
    0 'VirMIDI 3-2     '
client 31: 'Virtual Raw MIDI 3-3' [type=kernel,card=3]
    0 'VirMIDI 3-3 
```
Now we can connect our virtual MIDI
device to munt port:
```
aconnect 28:0 128:0
```
Now we run dosemu2 and select
mt32 mode:
```
emusound -es mt32
```
Now cross the fingers and run
your mt32-enabled game.