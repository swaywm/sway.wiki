Sway wiki. Contribute improvements, please.

## Differences from i3

Several [i3](https://i3wm.org/) features [remain to be implemented](https://github.com/SirCmpwn/sway/issues/2).

* Runs natively on [Wayland](https://wayland.freedesktop.org/) (duh)
* You can use your `floating_modifier` to resize and move tiled windows
* Sway includes the features of the i3-gaps patches
* Sway handles things like output configuration (rather than something like xrandr)
* Sway supports multiple non-modifier keys when assigning key bindings
* The default keybindings in sway are different from those in i3. Read your sway config to learn them, or copy over your i3 config to use what you're used to.
* Sway handles your wallpaper
* Sway handles input configuration (man sway-input)
* Sway is documented through man pages, rather than the website
* A few i3 commands only make sense on X11 and aren't present in sway
* You may occasionally run into minor inconsistencies between sway syntax and i3 syntax. Just tweak your commands to be a bit more explicit if necessary
* i3lock forks into the background when run. For swaylock, this behavior has to be explicitly requested via `-f`

## FAQ

### Insert any question here

Update both sway and wlc and then try again. Look through [known issues](https://github.com/SirCmpwn/sway/issues) in sway. Look through [known issues](https://github.com/Cloudef/wlc/issues) in wlc. Did you read the man pages? We ship detailed man pages, start with `man sway`. Read your config file, too. And read the log.

### Nvidia

You must use the open source [Nouveau](https://nouveau.freedesktop.org/) drivers; Nvidia's proprietary binary drivers are not supported.

### I just installed Sway. I can move my mouse cursor but my keyboard doesn't work.

Are you pressing keys that are bound to do anything? **Read the [config file](https://github.com/SirCmpwn/sway/blob/master/config).** If `$mod+Return` is bound to `exec urxvt` (which it is by default) - do you have Urxvt installed? Try `$mod+2` or `$mod+8` - does it switch workspaces?

### Enable logging

    sway -d 2> ~/sway.log

Upload this file to a pastebin and include it in bug reports, requests for support, etc.

### How do I configure sway?
```shell
mkdir -p ~/.config/sway
cp /etc/sway/config ~/.config/sway/
$EDITOR ~/.config/sway/config
```
Read `man 5 sway` for more information about the config.


### How do I configure multihead?

If you have several displays, you can configure them in your sway config file using the `output` command. `man 5 sway` and look for `output`.

### Why can't I run anything?

Are you trying to run x applications? You probably don't have [xwayland](https://wayland.freedesktop.org/xserver.html) installed. Consult your distribution's documentation for instructions on installing xwayland.

### Why don't any of my keyboard shortcuts work?

If you're running sway on top of X11, with i3 running, i3 will intercept any key presses that would otherwise be sent to sway. If you use the exact same key bindings then sway will never receive them.

### Why is my keyboard layout wrong?

You have to set the keyboard layout before starting sway, e.g. ```XKB_DEFAULT_LAYOUT=de sway```  
It is also possible to set other options known from ```setxkbmap``` with the environment variables ```XKB_DEFAULT_MODEL```, ```XKB_DEFAULT_LAYOUT```, ```XKB_DEFAULT_VARIANT```, ```XKB_DEFAULT_OPTIONS```. 
This example enables switching between the american layout, and the german layout without dead keys with ```Alt-Shift```.
```
export XKB_DEFAULT_LAYOUT=us,de
export XKB_DEFAULT_VARIANT=,nodeadkeys
export XKB_DEFAULT_OPTIONS=grp:alt_shift_toggle
sway
```

### How do I set the keyboard repeat delay and rate?

Set the environment variables ```WLC_REPEAT_DELAY```/```WLC_REPEAT_RATE``` to the delay/rate in milliseconds before starting sway.

### How do I set my wallpaper? feh doesn't work!

See output configuration options in `man 5 sway`. tl;dr: `output HDMI-A-1 bg ~/wallpaper.png stretch`

### How do I take a screenshot?

Read `man swaygrab`.

### How do I configure swaybar?

Add a `bar` section to your config:
```shell
# swaybar
bar {

}
```
See also: [Configuring i3bar](https://i3wm.org/docs/userguide.html#_configuring_i3bar) and [i3bar compatibility](https://github.com/SirCmpwn/sway/issues/343).

### How do I configure my touchpad (or other input devices)?
Run `swaymsg -t get_inputs` to find the name of the input device that you want to configure, then add an `input` section to your config. Example config:
```
input <device name> {
    tap enabled
    natural_scroll disabled
    dwt enabled
}
```
See `man sway-input` for all available options.

### i3-dmenu-desktop does not work!

There's a [patch](https://github.com/i3/i3/pull/2265) but it cannot be merged upstream.
See [issue #511](https://github.com/SirCmpwn/sway/issues/521) for more info.

You can still apply the patch manually though:

```bash
$ wget 'https://patch-diff.githubusercontent.com/raw/i3/i3/pull/2265.patch'
$ sudo patch -p0 /usr/bin/i3-dmenu-desktop < 2265.patch
```

### My favorite application isn't displayed right, how can I fix this?

#### X-applications
* [Debugging improperly displayed X-applications](https://github.com/SirCmpwn/sway/wiki/Debugging-improperly-displayed-X-applications)


#### Disabling client-side GTK3 decorations
Try one of the following:
* Install a patched GTK3 which removes *CSD* by default (check out what your distro offers; [AUR](https://aur.archlinux.org/packages/?K=gtk3%20csd))
* Patch the application to remove decorations. See [gtk_window_set_decorated](https://developer.gnome.org/gtk3/stable/GtkWindow.html#gtk-window-set-decorated)
* Make an upstream pull-request, that makes decorations optional at runtime.

#### Disabling client-side Qt decorations
Qt currently defaults to using the X11 backend instead of its native Wayland backend. To use the Wayland backend, set `QT_QPA_PLATFORM=wayland`. Then Qt will also draw client-side decorations for all windows, to disable this, set `QT_WAYLAND_DISABLE_WINDOWDECORATION="1"`

#### Window rules to adjust sway's borders
If you want to use a particular application's built-in window decorations over the sway borders, you can write a rule like this in your config:

    for_window [id="nautilus"] border none

#### Blank window in Java application.

* Try to set `_JAVA_AWT_WM_NONREPARENTING=1` in your environment. [Source](https://github.com/SirCmpwn/sway/issues/595)

### Build sway against local wlc

* Build wlc as described [here](https://github.com/Cloudef/wlc#building)
* Inside your sway source folder, tell `cmake` to build against your local version of wlc.

```bash
# build sway
$ cmake \
    -DWLC_LIBRARIES=path/to/wlc/target/src/libwlc.so \
    -DWLC_INCLUDE_DIRS=path/to/wlc/include .
$ make
```

### Display configuration

#### How do I do it without `xrandr`?

`man 5 sway` and look for the `output` commands.

#### How do I rotate my display?

Rotation is not currently supported. This needs to be implemented in WLC. See https://github.com/Cloudef/wlc/issues/86.

### I run an [Arch Linux based distribution without systemd.](https://wiki.parabola.nu/OpenRC) How can I automagically apply the setuid-bit on sway after each upgrade?

Put this [pacman hook](https://wiki.archlinux.org/index.php/Pacman#Hooks) in `/etc/pacman.d/hooks/sway-setuid.hook` (you may need to create the `hooks` folder first):
```
[Trigger]
Operation = Install
Type = Package
Target = sway

[Trigger]
Operation = Upgrade
Type = Package
Target = sway

[Trigger]
Operation = Install
Type = Package
Target = sway-git

[Trigger]
Operation = Upgrade
Type = Package
Target = sway-git

[Action]
Description = Applying setuid-bit to /usr/bin/sway
When = PostTransaction
Exec = /usr/bin/chmod +s /usr/bin/sway
```

### How do I configure urxvt transparency?

urxvt transparency requires "real transparency" settings. Add this to your `.Xresources` and reload via `xrdb ~/.Xresources`:
```
URxvt*depth: 32
URxvt*background: rgba:0000/0000/0200/c800
```

Be aware that this configuration will conflict with the `URxvt.reversevideo` and if you enable the reversevideo option, the text will become transparent instead of the background.

### I have a multi-gpu setup (like intel+nvidia or intel+amd) and sway does not start

Unless specified otherwise, `wlc` will choose a card for you and you could have a similar message in sway's log:
```
...
10/11/16 20:05:08 - [main.c:43] [wlc] Activating tty
10/11/16 20:05:08 - [main.c:41] [wlc] Connector 0 is not connected or has no modes
10/11/16 20:05:08 - [main.c:41] [wlc] Connector 1 is not connected or has no modes
10/11/16 20:05:08 - [main.c:43] [wlc] become active
10/11/16 20:05:08 - [main.c:43] [wlc] Cleanup wlc
10/11/16 20:05:08 - [handlers.c:911] Compositor is ready, executing cmds in queue
10/11/16 20:05:08 - [main.c:43] [wlc] Closing Xwayland
10/11/16 20:05:08 - [main.c:43] [wlc] Closed drm
10/11/16 20:05:08 - [main.c:43] [wlc] Restoring vt 1 (0x4) (fd 0)
```

Try with a different default card (listed in `/dev/dri/`), for example:
```
WLC_DRM_DEVICE=card1 sway
```

### I'm not using logind but still want DBus/PolKit/power management to work. What can I do?

If you're using ConsoleKit2, launch sway using
```
exec ck-launch-session dbus-launch --sh-syntax --exit-with-session sway
```

Alternatively, you could omit the `ck-launch-session` part.

