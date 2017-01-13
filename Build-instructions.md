Note: those instructions are made for advanced users. If your not and if I have the time, I will push a single ISO compatible with both i686 AND x86_64...

Your computer must run Arch Linux. if it dosen't (Ubuntu, Windows, macOS), the best solution I can provide is to follow the instructions [using a ArchLinux Docker image](https://github.com/logankoester/docker-archlinux)

Before anything, open a terminal as root. If you're not, start typing every commands (execept "cd") with "sudo"

## 1. Install the archiso package on your system

    pacman -S archiso


## 2. Clone this repository in the folder of your choice (your home folder is perfect), then go to the "lhos" folder

    git clone https://github.com/nlhomme/lhos/
    cd lhos

## 3. By default the script "build.sh" is made to build an ISO compatible with both i686 and x86_64 architecture. If you want only one or the other, edit it and look fore those three blocks:

    cp -v pacmanx86_64.conf pacman.conf
    run_once make_pacman_conf

    # Do all stuff for each airootfs
    for arch in x86_64; do
        run_once make_basefs
        run_once make_packages
        run_once make_packages_efi
        run_once make_setup_mkinitcpio
        run_once make_customize_airootfs
    done

    echo make_pacman_conf i686
    cp -v pacmani686.conf pacman.conf
    cp -v pacmani686.conf ${work_dir}/pacman.conf


    for arch in i686; do
        run_once make_basefs
        run_once make_packages
        run_once make_packages_efi
        run_once make_setup_mkinitcpio
        run_once make_customize_airootfs
    done

To build only for x86_64 bits, comment the last two paragraphs by adding a "#" at the begining of each line. After that, remove "i686" in the next lines (and ONLY in the next lines)

To build onyly for i686, comment the first two paragraphs. After that, remove "x86_64" in the next lines (and ONLY in the next lines)

Save and quit.

## 4. Run the script "build.sh" by tying the command below. If the script asks you for a selection and you don't feel confident, leave the default choice then press "Enter"
    ./build.sh -v

## 5. Once the build is done, the iso is available in the "out" folder.


## 6. Burn your brand new ISO on a DVD or flash a USB stick using dd or [Rufus](https://rufus.akeo.ie/) on Windows
