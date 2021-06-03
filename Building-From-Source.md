# Building from source

First, clone the repo, or download the source from the latest [release](https://github.com/dosemu2/dosemu2/releases).

On most Debian-based systems (including Ubuntu), after cloning the dosemu2k repo you can use the script `ci_prereq.sh` (located in the root directory of the repo) to install the build dependencies (On other systems, the build dependencies must be installed manually; please edit this wiki with any necessary instructions).

After the requirements listed in that script are installed, install `fdpp`.

Then run:
 
     ./autogen.sh
     ./configure (provide any desired arguments, such as `--prefix`
     make && make install

If you'd like to install the program without superuser privileges, use `configure --prefix=$HOME/.local` and make sure that $HOME/.local/bin is in your PATH.

## Docker

An unofficial docker image containing all the prerequisites is available at [andy5995/dosemu2-dev](https://hub.docker.com/r/andy5995/dosemu2-dev).

    cd /root
    git pull (to update the repo already existing in the container)
    ./configure
    make && make install
    su - dosemu2
    dosemu



