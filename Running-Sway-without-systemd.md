_Note: This page applies to Sway-1.0 with wlroots and does not apply to 0.15_

Sway makes use of systemd's logind to handle sessions and allows sway to run without elevated privileges. This is the recommended way to use Sway.

However, we understand that not everybody is using a systemd-based distro, so sway has alternate ways to handle this.

Please note the non-logind way of using sway sees considerably less developer attention than using logind and you're more likely to run into issues. Please mention if you're not using logind in any support requests.

# elogind

[`elogind`](https://github.com/elogind/elogind) is a project to take systemd's logind and separate it into an external program that can be run without the rest of systemd. This is the recommended way for users not using systemd.

To use `elogind`, wlroots should be compiled with `-Dlogind-provider=elogind`, or it will try to use `libsystemd` instead.

For example:
```
meson build -Dbuildtype=debugoptimized -Dlogind=enabled -Dlogind-provider=elogind
ninja -C build
sudo ninja -C build install
```

Make sure elogind is running and configured correctly before starting sway. Refer to your distribution's documentation for details.

# seatd

[`seatd`](https://github.com/kennylevinsen/seatd) is an open-source seat manager, i.e. a piece of software that manages processes' access to shared resources such as input and output devices, without the need for them to be root in order to acquire the needed privileges. On some distributions (e.g. Artix runit) `elogind` does not work with Sway, for some reason, so this instead can be used.

In order to use `seatd`, install the packages `seatd` and `seatd-<init-system>` (replace `<init-system>` with the init system in use, e.g. `seatd-runit`, `seatd-openrc`, etc.). Notice that this will uninstall `elogind-<init-system>` since the two packages are in conflict. After that, add the user that needs to launch Sway to the `seat` group (with `usermod -aG seat <user>`), and remember to logout in order for this to take effect.
You might need to enable the seatd service: `systemctl enable --now seatd`

Sway should be correctly starting with `seatd`. If this is not the case, it may be needed to set the global variable `LIBSEAT_BACKEND=seatd`.

# seatd-launch

If you don't want to enable the seatd service, it's possible to wrap the Sway command line inside `seatd-launch`:

```shell
seatd-launch -- sway
```

This will start a dedicated seatd instance for Sway, and will stop seatd when Sway exits.

# Direct via setuid ([sway < 1.8](https://github.com/swaywm/sway/commit/e5728052b59f))

_Note: Attempting to run sway this way without this being configured correctly will probably leave your computer in an unresponsive state, requiring a reboot_

To have sway run as root in order to gain access to the resources you need, you must set the setuid bit on the sway executable:
```
chmod +s /usr/bin/sway
```

Sway will fork into a minimal slave process to keep these privileges, while dropping its own. As with any program, using setuid has serious security implications.

# Tips and Tricks

## Archlinux without systemd/elogind
In order to automatically keep the extra privileges after a sway installation/upgrade, add the following pacman hook to `/etc/pacman.d/hooks`:
```
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = sway
Target = sway-git

[Action]
Description = Applying setuid-bit to sway
When = PostTransaction
Exec = /usr/bin/chmod +s /usr/bin/sway
```