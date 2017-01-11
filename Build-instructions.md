# How to build?

Note: those instruction are made for advanced users. If your not and if I have the time, I will push a single ISO compatible with both i686 AND x86_64...

Your computer must run Arch Linux. if it dosen't (Ubuntu, Windows, macOS), the best solution I can provide is to follow the instructions [using a ArchLinux Docker image](https://github.com/logankoester/docker-archlinux)

Before anything, open a terminal as root. If you're not, start typing every commands (execept "cd") with "sudo"
## 1. Clone this repository in the folder of your choice (your home folder is perfect)

    git clone https://github.com/nlhomme/lhos/

## 2. Go to the 'lhos' folder, then lauch the build script

    cd lhos
    ./build.sh -v

## 3. If the script asks you for a selection and you don't feel confident, leave the default choice then press "Enter"


## 4. Once the build is done, the iso is available in the "out" folder


## 5. Burn your brand new ISO on a DVD or flash a USB stick using dd or [Rufus](https://rufus.akeo.ie/) on Windows

Page in construction

![](https://camo.githubusercontent.com/3a245c83ea284631f0394accc69a6406b0d7bc3f/687474703a2f2f692e67697068792e636f6d2f48456e76594c473355763066532e676966)

