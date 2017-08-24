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

If no errors occured you'll end up with a micasa binary. The web environment needs to be compiled as well, which is done using [Node.js](https://github.com/nodesource/distributions) and npm. First install the latest version of Node.js:

    # Using Ubuntu
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs

    # Using Debian, as root
    curl -sL https://deb.nodesource.com/setup_8.x | bash -
    apt-get install -y nodejs

Then compile the web environment:

    cd www
    npm install
    npm run build_prod

After both the binary and the web environment are ready, the data directory is created and Micasa can be started. Note that we're running Micasa on port 8080. Ports below 1024 (such as the default http port 80) require additional permissions which are not covered in this wiki as of yet).

    cd ..
    mkdir ~/.datadir
    ./micasa -p 8080

## Raspberry Pi

Micasa for the Raspberry Pi needs to be compiled from source. Refer to the instructions for Linux on how to do this.

## MacOSX

Precompiled binaries for MacOSX are available in the [releases](https://github.com/fellownet/micasa/releases) section of GitHub.