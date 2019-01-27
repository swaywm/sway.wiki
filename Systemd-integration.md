# Systemd --user manager integration

On Linux distributions based on systemd, it can also be used to manage and supervise user services (the so called **--user** manager). Some general examples for services supervised by it are gpg-agent, pulseaudio, dbus, etc (more and more Gnome and KDE services). In the case of **sway**, such services may be waybar, swayidle, mako, and similar.

In order to enable this integration we need to configure a sway session target that will also bind to the standard [graphical-session.target](https://www.freedesktop.org/software/systemd/man/systemd.special.html#graphical-session.target) user target. Then, services can have `WantedBy=sway-session.target` or `WantedBy=graphical-session.target` to be started with either sway, or any graphical session (including Gnome or KDE)¹.

Here is the required sway-session.target unit, that must be placed either in `~/.config/systemd/user/sway-session.target` for the user, or globally in `/etc/systemd/user/sway-session.target` for all users (distributions would place it in /usr):
```
[Unit]
Description=sway compositor session
Documentation=man:systemd.special(7)
BindsTo=graphical-session.target
Wants=graphical-session-pre.target
After=graphical-session-pre.target
```

The next two lines should go to /etc/sway/config.d/10-systemd which is included in the default config or just pasted at the end of the users config itself. The idea is to import the sway environment variables into the systemd --user manager, and then start the `sway-session` user target:
```
exec systemctl --user import-environment
exec systemctl --user start sway-session.target
```

So, when the user logs in via sddm or getty², the --user manager is automatically started (by pam_systemd and logind), and then when sway runs it will update the environment variables of the --user manager, and start the target, which will instruct systemd to start and supervise all the other services with the appropriate environment. You can have both wayland or X11 services started like this.

## Example service units for other programs

### waybar

An example service file for waybar that will start waybar as part of the sway session, and stop it when graphical-session.target stops:
```
# ~/.config/systemd/user/waybar.service or /etc/systemd/user/waybar.service
[Unit]
Description=Highly customizable Wayland bar for Sway and Wlroots based compositors.
Documentation=https://github.com/Alexays/Waybar/wiki/
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=/usr/bin/waybar

[Install]
WantedBy=sway-session.target
```
and then enable and start it with `systemctl --user enable --now waybar.service`.

If you want waybar to start for any graphical session, you could replace the `WantedBy=` directive with `WantedBy=graphical-session.target` before enabling it (although it might not make sense to use waybar with gnome or i3).


### swayidle

```
[Unit]
Description=Idle manager for Wayland
Documentation=man:swayidle(1)
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=/usr/bin/swayidle -w \
        timeout 300 'swaylock -f -c 000000' \
        timeout 600 'swaymsg "output * dpms off"' \
                resume 'swaymsg "output * dpms on"' \
        before-sleep 'swaylock -f -c 000000'

[Install]
WantedBy=sway-session.target
```


### mako

```
[Unit]
Description=A lightweight Wayland notification daemon
Documentation=man:mako(1)
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=/usr/bin/mako

[Install]
WantedBy=sway-session.target
```


## End notes

- ¹ Gnome and KDE might not have graphical-session.target integration on all distributions
- ² sway is not supervised by the --user manager yet