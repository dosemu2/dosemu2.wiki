## what is Flatpak?
Flatpak is an utility for software deployment and package management.
You can use it to build and/or install dosemu2.

## just install
First, add remote repository:

`flatpak remote-add --if-not-exists --no-gpg-verify --user dosemu2 https://dosemu2.github.io/dosemu2/flatpak/repo`

This adds the remote repository named
`dosemu2` (you can use any other name,
as the name is local), making it to
refer to our flatpak repo on github.

`--user` means the user scope of the
repository. Alternatively it could be
system-wide, but that requires extra
permissions.

Next, edit the `~/.local/share/flatpak/repo/config`
file, disabling `gpg-verify` and `gpg-verify-summary`
for `dosemu2` remote.

Now install dosemu2:

`flatpak install --user dosemu2 io.github.dosemu2.dosemu2`

This command installs the `io.github.dosemu2.dosemu2`
app from `dosemu2` repo... By chance, that app is
dosemu2.

Bow you can run it:

`flatpak run --user io.github.dosemu2.dosemu2`

## build from sources
Get the dosemu2 git sources:

```
git clone https://github.com/dosemu2/dosemu2.git
cd dosemu2
make flatpak-build
```

This will build dosemu2 with all of
its dependencies, and install locally.
You can now run it just as before:

`flatpak run --user io.github.dosemu2.dosemu2`