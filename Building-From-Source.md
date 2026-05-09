# Building from source

dosemu2 is a large project with lots
of optional dependencies. For the
fully-featured builds we recommend
installing packages from [PPA](https://code.launchpad.net/~dosemu2/+archive/ubuntu/ppa).
In this chapter we will build dosemu2
with minimum dependencies, to save your
time and efforts. Don't worry, if will
still be fully functional.

First clone this repo:
```
git clone https://github.com/dosemu2/comcom64.git
```

Now do the following:
```
mkdir -p ~/.dosemu/drive_c
cd comcom64
make fetch
```
This will download 2 files:
`32/comcom32.exe` and `src/comcom64.exe`.
You don't need to build them, we saved you
a lot of time. :) Choose either one and
copy it to the just-created `~/.dosemu/drive_c`
folder. Then symlink it there as `command.com`.

comcom64 is somewhat more functional,
but if you choose comcom32, you won't even
have to build thunk-gen and dj64dev.

If you chosen comcom64, make sure
[thunk-gen](https://tracker.debian.org/pkg/thunk-gen)
is installed. It is available on a rather
recent debian systems, but if it is
unavailable or too old in your distro,
get it from [here](https://github.com/stsp/thunk_gen)
and install. Then clone this repo (skip
this step if you chosen comcom32 above):
```
git clone https://github.com/stsp/dj64dev.git
```
and build it with the standard
`configure` & `make` commands.
Install with `sudo make install`
and run `sudo ldconfig` to register
new dynamic libraries in the system.

Now clone this repo:
```
git clone https://github.com/dosemu2/fdpp.git
```
fdpp also requires thunk-gen, but
if you still haven't installed it,
don't worry and do this:
```
cd fdpp
./configure.meson
```
and follow the instructions on screen.
meson will take care of thunk-gen,
whether you installed it or not.

Now clone the last repo:
```
git clone https://github.com/dosemu2/dosemu2.git
```
and do this:
```
./default-configure
```
If you opted for comcom32, you may
want to use `--disable-dj64` option
of `default-configure` to avoid
building dj64dev.

configure will likely report some
missing dependencies, which you will
have to install until configure is
happy. Or, if you are on debian or
ubuntu, just try this:
```
mk-build-deps --install --root-cmd sudo
```
to install all deps at once.

Once configure succeeded, run `make -j 9`
to build. You can then do `sudo make install`,
but you don't even have to: just
```
cd bin
./dosemu
```
will run dosemu2 directly from build dir.