# Building packages for Debian 11

Debian currently has awkward access to Ubuntu PPAs. There are guides on the internet that seem to show it working, but it seems more than a little difficult. In any case it is better to produce proper Debian packages than to try to shoehorn in non-native ones from Ubuntu. Both FDPP and Dosemu2 have proper debian packaging shipped in their respective repositories.

Firstly build FDPP packages
```
git clone https://github.com/dosemu2/fdpp.git
cd fdpp
# view the debian/control file and ensure the packages listed under the `Build-Depends` item are installed. Currently these are the ones required
sudo apt install make bison flex sed bash clang nasm lld binutils coreutils libstdc++-10-dev libelf-dev autoconf git diffutils debhelper
# also install the tools to make the package
sudo apt install devscripts
# then initiate the build
make deb
# after it finishes the debs are in the directory above
cd ..
# you should install them now, as we require the development package to build Dosemu2
sudo dpkg -i fdpp*.deb
```

Now let's build the Dosemu2 packages
```
git clone https://github.com/dosemu2/dosemu2.git
cd dosemu2
# view the debian/control file and ensure the packages listed under the `Build-Depends` item are installed. Currently these are the ones required
sudo apt install git bash autoconf autotools-dev automake make coreutils linuxdoc-tools bison debhelper flex gawk sed findutils libx11-dev libxext-dev libslang2-dev xfonts-utils libgpm-dev libasound2-dev libsdl2-dev libsdl2-ttf-dev libsdl2-image-dev libfontconfig1-dev ladspa-sdk libfluidsynth-dev libao-dev libieee1284-3-dev libslirp-dev libbsd-dev libreadline-dev libjson-c-dev binutils-dev pkg-config fdpp-dev
# then initiate the build
make deb
# after it finishes the debs are in the directory above
cd ..
# you should install them now, as we require the development package to build Dosemu2
sudo dpkg -i dosemu*.deb
```
Finally we have to install comcom32 manually as Debian currently has no access to the Djgpp toolchain to allow us to build the package properly.
```
# Get the latest build from the master site
wget https://dosemu2.github.io/comcom32/comcom32.zip
unzip comcom32.zip
sudo mkdir -p /usr/share/comcom32
sudo cp -p comcom32.exe /usr/share/comcom32/.
sudo ln -s comcom32.exe /usr/share/comcom32/command.com
```