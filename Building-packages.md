Debian currently has awkward access to Ubuntu PPAs. There are guides on the internet that seem to show it working, but it seems more than a little difficult. In any case it is better to produce proper Debian packages than to try to shoehorn in non-native ones from Ubuntu. Both FDPP and Dosemu2 have proper Debian packaging shipped in their respective repositories.

Firstly setup some generic build tools
```
sudo apt install debhelper build-essential devscripts equivs file git wget unzip checkinstall
```
# Debian 11
> [!IMPORTANT]
> These instructions might be outdated. Dosemu, FDPP, Comcom64 and their dependencies have evolved since this was written, so the Debian 12 procedure below may be more suitable.

```
git clone https://github.com/dosemu2/fdpp.git
cd fdpp

# Figure out and install the build tools we need to build the package
mk-build-deps --install --root-cmd sudo --remove

# then initiate the build
make deb

# after it finishes the debs are in the directory above
cd ..

# you should install them now, as we require the development package to build Dosemu2
sudo apt install ./fdpp*.deb
```

Install comcom32
```
git clone https://github.com/dosemu2/comcom32.git
cd comcom32

# Get the latest build from the master site
wget https://dosemu2.github.io/comcom32/files/comcom32.zip
unzip comcom32.zip

# Install it
sudo make checkinstall

# Leave this directory for further steps
cd ..
```

Now let's build the Dosemu2 packages
```
git clone https://github.com/dosemu2/dosemu2.git
cd dosemu2

# Figure out and install the build tools we need to build the package
mk-build-deps --install --root-cmd sudo --remove

# then initiate the build
make deb

# after it finishes the debs are in the directory above
cd ..

# you can install them now.
sudo apt install ./dosemu*.deb
```

# Debian 12
> [!IMPORTANT]
> If your system doesn't have at least meson 1.7.0, then the FDPP build will fail so get the updated package from Debian backports.
> ```
> wget http://deb.debian.org/debian/pool/main/m/meson/meson_1.7.0-1~bpo12+1_all.deb
> apt install -y ./meson_1.7.0-1~bpo12+1_all.deb
> ```

Build and install thunk-gen
```
git clone https://github.com/stsp/thunk_gen.git
cd thunk_gen
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
./build_deb.sh
cd ..

sudo apt install -y -f ./thunk-gen*.deb
```

Build and install SmallerC
```
git clone https://github.com/stsp/SmallerC.git
cd SmallerC
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
./build_deb.sh
cd ..

sudo apt install -y -f ./smallerc*.deb
```

Build and install djstub
```
git clone https://github.com/stsp/djstub.git
cd djstub
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
debian/rules build
fakeroot debian/rules binary
cd ..

sudo apt install -y -f ./djstub*.deb
```

Build and install dj64dev
```
git clone https://github.com/stsp/dj64dev.git
cd dj64dev
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./dj*64*.deb
```

Build and install nasm-segelf
```
git clone https://github.com/stsp/nasm-segelf.git
cd nasm-segelf
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
debian/rules build
fakeroot debian/rules binary
cd ..

sudo apt install -y -f ./nasm-segelf*.deb
```

Build and install fdpp
```
git clone https://github.com/dosemu2/fdpp.git
cd fdpp.git
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
./build_deb.sh
cd ..

sudo apt install -y -f ./fdpp*.deb
```

Build and install comcom64
```
git clone https://github.com/dosemu2/comcom64.git
cd comcom64
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
debian/rules build
fakeroot debian/rules binary
cd ..

sudo apt install -y -f ./comcom64*.deb
```

Build and install dosemu2
```
git clone https://github.com/dosemu2/dosemu2.git
cd dosemu2
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./dosemu2*.deb
```

Build and install install-freedos
```
git clone https://github.com/dosemu2/install-freedos.git
cd install-freedos
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./install-freedos*.deb
```

# Debian 13

Build and install thunk-gen (version in Trixie is too old)
```
git clone https://github.com/stsp/thunk_gen.git
cd thunk_gen
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
./build_deb.sh
cd ..

sudo apt install -y -f ./thunk-gen*.deb
```

Build and install dj64dev
```
git clone https://github.com/stsp/dj64dev.git
cd dj64dev
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./dj*64*.deb
```

Build and install nasm-segelf
```
git clone https://github.com/stsp/nasm-segelf.git
cd nasm-segelf
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
debian/rules build
fakeroot debian/rules binary
cd ..

sudo apt install -y -f ./nasm-segelf*.deb
```

Build and install fdpp
```
git clone https://github.com/dosemu2/fdpp.git
cd fdpp.git
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
./build_deb.sh
cd ..

sudo apt install -y -f ./fdpp*.deb
```

Build and install comcom64
```
git clone https://github.com/dosemu2/comcom64.git
cd comcom64
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
debian/rules build
fakeroot debian/rules binary
cd ..

sudo apt install -y -f ./comcom64*.deb
```

Build and install dosemu2
```
git clone https://github.com/dosemu2/dosemu2.git
cd dosemu2
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./dosemu2*.deb
```

Build and install install-freedos
```
git clone https://github.com/dosemu2/install-freedos.git
cd install-freedos
mk-build-deps --install --root-cmd sudo --tool "apt-get -o Debug::pkgProblemResolver=yes --no-install-recommends -y"
make deb
cd ..

sudo apt install -y -f ./install-freedos*.deb
```