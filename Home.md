# Welcome to the lhOS wiki!

## Why did I do this?
I love Arch Linux. Very stable and fast, you always get the most recent packages on your system.

More than everything, package management is soooooooooooooooooooooooooooooo pleasant.
For exemple, I used Debian before Arch. The most annoying thing is that when you want a package which is not in the Debian's repos, you have to add the new repo in /etc/apt/sources.list, import the key, and pray that it works when you refresh your package's list.

With Arch, this belong to the past! You want to install a package (chromium for example)?

    pacman -S chromium

You want to install a non-free package, or something not in Arch's repo? Use the magic tool "yaourt" to install [almost everything you want!](https://aur.archlinux.org/packages/)

    yaourt -S google-chrome minecraft filebot

With Arch Linux, you have to install everything, from the kernel to the user interface. It's difficult at the beginning, but by this way, you get the perfect Linux system: yours!

## What's inside?
I'm here to share my Linux system, actually working on a Lenovo T540p.

It includes Gnome for the user interface, Wayland as display protocol, and linux 4.8, the lastest stable kernel available. I've also included:
- The bootloader Refind instead of Grub. Refind is for advanced users, so if you are not, please run "pacman -S grub" at the end of the installation.
- Guake as drop-down terminal. Yakuake is the most used but it requires some KDE dependencies and i don't want that.
- My favorites Gnome extension as "Dash to dock" to have a dock like in macOS, "Arch Linux update indicator", or "Topicon Plus" to move legacy icons to the top on the screen. Run the "Gnome Tweaks" app to see the complete list
- Bumbleblee and nvidia non-free drivers to play games.

## If you have any question, just ask!