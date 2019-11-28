**These guides are user-contributed and not supported by SirCmpwn.** Most distributions have a Sway package available in the official repositories. Here's some info for the ones that don't:

## Debian / Ubuntu

### Manual installation

* [Installation guide](https://github.com/swaywm/sway/wiki/Debian-installation-guide) for Debian 9 stable (Stretch).
* [Installation guide](https://github.com/swaywm/sway/wiki/Debian-10-(Buster)-Installation) for Debian 10 stable (Buster).

### Installation from package

There is an [unsupported PPA `ppa:samoilov-lex/sway`](https://launchpad.net/~samoilov-lex/+archive/ubuntu/sway) that includes a `sway` package which is compatible with Ubuntu 19.04+. Run following commands (as root) in order to install Sway from the PPA:

```
add-apt-repository ppa:samoilov-lex/sway
apt update
apt install sway
```

## Fedora

[Quick guide](https://nationpigeon.com/compiling-sway-on-fedora-29/) to building sway on Fedora 29. 

Various COPRs are available, e.g. https://copr.fedorainfracloud.org/coprs/gumieri/sway/

## Arch

To install sway on Arch Linux run:

```
sudo pacman -S sway
```

There is also extra documentation available that can be found here: https://wiki.archlinux.org/index.php/Sway

An AUR package fetching the latest commit is available: https://aur.archlinux.org/packages/sway-git/. Always upgrade `wlroots-git` when upgrading `sway-git`.