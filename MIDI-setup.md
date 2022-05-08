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
`ls /usr/lib/dosemu/*munt*`.
If it finds `libplugin_munt.so`
then you are good. Otherwise
please proceed to the Advanced
setup section of this page.
As of writing this, our fedora
builds have munt support enabled,
and ubuntu builds - not.

Now if you are still on that
section, then you need to download
Roland ROMs. Use search engine
to find them. Once downloaded,
put them to `~/.dosemu/roms`
(for example) and set
`$_munt_roms = "roms"`
(absolute paths are allowed too).

Now in DOS prompt you can switch
between GM and MT32 modes:
```
emusound -es gm
emusound -es mt32
```