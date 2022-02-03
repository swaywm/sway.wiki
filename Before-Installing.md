## Before installing

### Nvidia users

All proprietary graphics drivers are unsupported. This includes the Nvidia proprietary driver. The open source [Nouveau](https://nouveau.freedesktop.org/) driver is required instead. Tip: buy your hardware with open source support in mind.

### Login managers

Some login managers support Wayland, and others don't. If you have issues starting sway and you use a login manager, your first step should be disabling the login manager and running sway as described by `man 1 sway`. If it works, report the bug to your login manager, not to sway.

- For a small list of compatible login managers, see the [login manager list on the useful addons page](https://github.com/swaywm/sway/wiki/Useful-add-ons-for-sway#log-in-managers).

You can start sway automatically without a login manager, for example, by adding this to your `.bash_profile` (`.zlogin` or `.zprofile` for Zsh):

```bash
# If running from tty1 start sway
[ "$(tty)" = "/dev/tty1" ] && exec sway
```

For Fish, create the file ``~/.config/fish/conf.d/sway.fish``
```bash
# If running from tty1 start sway
set TTY1 (tty)
[ "$TTY1" = "/dev/tty1" ] && exec sway
```