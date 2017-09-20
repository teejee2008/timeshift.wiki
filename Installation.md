# Installation

### Ubuntu-based Distributions

Ubuntu, Linux Mint, Elementary OS, etc.

Packages are available in the Launchpad PPA for supported Ubuntu releases.
Run the following commands in a terminal window:  

```sh
sudo apt-add-repository -y ppa:teejee2008/ppa
sudo apt-get update
sudo apt-get install timeshift
```

DEB and RUN packages are available on [Releases](https://github.com/teejee2008/timeshift/releases) page for older Ubuntu releases which have reached end-of-life.

### Other Linux Distributions

Download the .RUN installer from [Releases](https://github.com/teejee2008/timeshift/releases) page and execute it in a terminal window: 

```sh
sudo sh ./timeshift*amd64.run # 64-bit
sudo sh ./timeshift*i386.run  # 32-bit
```

Installer can be used on the following distribution types:

- **RedHat** based - Fedora, RedHat, Cent OS, etc (supports **dnf** and **yum**)
- **Debian** based - Debian, Ubuntu, Linux Mint, Elementary OS, etc (supports **apt**)
- **Arch** based - Arch Linux, Manjaro, etc (supports **pacman**)