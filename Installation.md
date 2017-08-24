## Linux

### Precompiled binaries

Precompiled binaries for (Debian-based) Linux are available in the [releases](https://github.com/fellownet/micasa/releases) section of GitHub.

### Compile from source

Before compiling the Micasa binary from source, a couple of required packages need to be installed.

First, make sure your system is up-to-date:

    sudo apt-get update
    sudo apt-get upgrade

Then install the required packages needed to compile Micasa (some packages might have been installed by default, they will be skipped automatically):

    sudo apt-get install git build-essential cmake libssl-dev libsqlite3-dev libavahi-client-dev

Then use git to download the source files and start building Micasa:

    git clone https://github.com/fellownet/micasa.git micasa
    cd micasa
    cmake -DDEBUG=OFF -DDATADIR=~/.micasa .
    make

## Raspberry Pi

Micasa for the Raspberry Pi needs to be compiled from source. Refer to the instructions for Linux on how to do this.

## MacOSX

Precompiled binaries for MacOSX are available in the [releases](https://github.com/fellownet/micasa/releases) section of GitHub.