**These guides are user-contributed and not supported by SirCmpwn.** Most distributions have a Sway package available in the official repositories. Here's some info for the ones that don't:

## Debian / Ubuntu

### Manual installation

* [Sway install script](https://gist.github.com/nathanross/c962de32be11a93d0444) for Debian 8 oldstable (Jessie).   
* [Installation guide](https://github.com/swaywm/sway/wiki/Debian-installation-guide) for Debian 9 stable (Stretch).
* [Installation guide](https://github.com/swaywm/sway/wiki/Debian-10-(Buster)-Installation) for Debian 10 stable (Buster).

### Installation from package

There is an [unsupported PPA `ppa:samoilov-lex/sway`](https://launchpad.net/~samoilov-lex/+archive/ubuntu/sway) that includes a `sway` package which is compatible with Ubuntu 19.04+. Run following commands (as root) in order to install Sway from the PPA:

```
add-apt-repository ppa:samoilov-lex/sway
apt update
apt install sway
```

Another [old PPA `ppa:s.noack/ppa`](https://launchpad.net/~s.noack/+archive/ubuntu/ppa) includes a `sway` package which is compatible with Debian (stable and testing) and Ubuntu (all versions since including the last LTS release). **Please don't use it, the sway version there is outdated.**

## Fedora

[Quick guide](https://nationpigeon.com/compiling-sway-on-fedora-29/) to building sway on Fedora 29. 

Various COPRs are available, e.g. https://copr.fedorainfracloud.org/coprs/gumieri/sway/