Redshift adjusts the color temperature of your screen according to your surroundings. This may help your eyes hurt less if you are working in front of the screen at night. Redshift does not support Wayland since it offers no way to adjust the color temperature but there is a workaround.

There is a [fork of redshift](https://github.com/minus7/redshift/tree/wayland) by [Minus7](https://github.com/minus7) with Wayland wlr-gamma-control protocol support.

It has not yet been packaged for any major distibution but there is an [AUR package](https://aur.archlinux.org/packages/redshift-wlr-gamma-control-git/). That leaves all non-Arch users with no other choice than to build from source, the instructions to which can be found [here](https://github.com/minus7/redshift/blob/wayland/CONTRIBUTING.md) in the contribution guide which I believe is the actual build guide of the original redshift project but seeing that the developer decieded to keep it mean that it works nonetheless.

**Note that the redshift package from your package manager break this package so if you have it already installed, uninstall it first and then proceed with building this package.**