Note: those instructions are made for advanced users. If your not and if I have the time, I will push ISO...

Your computer must run Arch Linux. if it dosen't (Ubuntu, Windows, macOS), the best solution I can provide is to follow the instructions [using a ArchLinux Docker image](https://github.com/logankoester/docker-archlinux)

Before anything, open a terminal as root. If you're not, start typing every commands (execept "cd") with "sudo"

## 1. Install the archiso package on your system

    pacman -S archiso


## 2. Clone this repository in the folder of your choice (your home folder is perfect), then go to the "lhos" folder

    git clone https://github.com/nlhomme/lhos/
    cd lhos


## 3. Run the script "build.sh" by tying the command below. If the script asks you for a selection and you don't feel confident, leave the default choice then press "Enter"
    ./build.sh -v

## 4. Once the build is done, the iso is available in the "out" folder.


## 5. Burn your brand new ISO on a DVD or flash a USB stick using dd or [Rufus](https://rufus.akeo.ie/) on Windows
