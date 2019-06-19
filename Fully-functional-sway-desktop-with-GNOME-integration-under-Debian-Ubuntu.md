## Introduction

**Note**: These instructions are community maintained and are not supported by sway.

This page is intended to help you set up a fully-functional sway desktop environment integrated with GNOME under Debian 10/Ubuntu. Features that will be covered:

- GNOME integration, so that you can run GNOME apps and use GNOME settings to manage the network.
- Working notifications with `mako`.
- Nice application launcher and exit menu using `fzf` and `kitty`
- Taking of screenshots, optionally selecting a region, using `grim` and `slurp`
- Manual and automatic screen locking using `swayidle` and `swaylock`
- Volume control with multimedia keys
- Laptop screen brightness adjustment using `brightnessctl` and bound to keyboard keys
- Nice status bar using `Waybar`

These instruction were tested under Debian 10 (Buster), but should also work under Ubuntu with minimal modifications.

## Install sway

To do a basic install of sway under Debian 10, follow the instructions on the page [Debian-10-(Buster)-Installation](./Debian-10-(Buster)-Installation). They should also work with minimal modifications under Ubuntu.

Then make a local copy of the default configuration, in order to customize it:

```
mkdir ~/.config/sway
cp /usr/local/etc/sway/config ~/.config/sway/config
```

## Install mako

Mako is a lightweight Wayland notification daemon. Let's install it from source:

```
cd ~/sway-src
git clone https://github.com/emersion/mako.git
cd mako
git checkout v1.3
meson build
sudo ninja -C build install
```

If you want to customize mako:

```
mkdir ~/.config/mako
editor ~/.config/mako/config  # or open with your gui editor
```

Personally I use the settings specified here: <https://raw.githubusercontent.com/davidrios/configs/master/dot-config/mako.config>, which are self-explanatory.

Now edit `~/.config/sway/config` and add the line `exec mako` somewhere, to start mako with sway. I find it easier to put it right after the `Variables` section.