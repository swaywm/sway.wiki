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

## Sway

To do a basic install of sway under Debian 10, follow the instructions on the page [Debian-10-(Buster)-Installation](./Debian-10-(Buster)-Installation). They should also work with minimal modifications under Ubuntu.

Then make a local copy of the default configuration, in order to customize it:

```
mkdir ~/.config/sway
cp /usr/local/etc/sway/config ~/.config/sway/config
```

## Screen locking

To configure manual and automatic screen locking, we'll be using Sway's own swaylock and swayidle. Install then both from source:

```
sudo apt install libpam0g-dev

# swaylock
cd ~/sway-src
git clone https://github.com/swaywm/swaylock.git
cd swaylock
git checkout 1.4
meson build
sudo ninja -C build install

# swayidle
cd ~/sway-src
git clone https://github.com/swaywm/swayidle.git
cd swayidle
git checkout 1.3
meson build
sudo ninja -C build install
```

Now edit `~/.config/sway/config` and add the following example settings to start swayidle with Sway, and so enable auto locking and monitor poweroff:

```
exec swayidle -w \
         timeout 600 'swaylock -f -c 000000' \
         timeout 300 'swaymsg "output * dpms off"' \
              resume 'swaymsg "output * dpms on"' \
         before-sleep 'swaylock -f -c 000000'
```

I find it easier to put it right after the `Variables` section. The arguments are quite self-explanatory.

You can also set a key combination to trigger a screen lock, like for example by adding this line to sway's config:

```
bindsym $mod+Shift+Alt+l exec swaylock -c 000000
```

## Notifications with mako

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

Here is an example configuration:
```
anchor=bottom-right
border-radius=5
default-timeout=10000
height=500
width=400
```

Now edit `~/.config/sway/config` and add the line `exec mako` somewhere, to start mako with sway.