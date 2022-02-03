## Troubleshooting

### How do I report issues?

We will expect three things from you: your sway version, your config file, and a debug log. Obtain your version like so:

    swaymsg -t get_version

If this doesn't work, use:

    sway -v

Obtain a debug log like so:

    sway -d 2> ~/sway.log

This will record information about sway's activity when it's running. Briefly reproduce your problem and exit sway. Upload this file, along with your config, to [gist.github.com](https://gist.github.com), and include this in a GitHub issue (or when asking for help on IRC). When preparing a debug log, make it brief - start up sway, do the minimum work necessary to reproduce the error, then close sway. Explain the steps you took in plain English in your GitHub issue as well.

If the problem isn't immediately obvious, you will likely be required to debug it yourself - we are volunteers and only have so much free time.

### I just installed sway. I can move my mouse cursor but my keyboard does not work.

Are you pressing keys that are bound to do anything? **Read the [config file](https://github.com/SirCmpwn/sway/blob/master/config.in).** If `$mod+Return` is bound to `exec alacritty` (which it is by default) - do you have alacritty installed? Try `$mod+2` or `$mod+8` - does it switch workspaces?

### I can't run anything.

Check for keyboard shortcuts in the config file to start your launcher. Are you trying to run x applications? You probably don't have [xwayland](https://wayland.freedesktop.org/xserver.html) installed. Consult your distribution's documentation for instructions on installing xwayland.

### My keyboard shortcuts do not work.

If you're running sway on top of X11, with i3 running, i3 will intercept any key presses that would otherwise be sent to sway. If you use the exact same key bindings then sway will never receive them.

### i3-dmenu-desktop does not work.

There's a [patch](https://github.com/i3/i3/pull/2265) but it cannot be merged upstream.  See [issue #511](https://github.com/swaywm/sway/issues/521) for more info.

You can still apply the patch manually though:

```sh
wget 'https://patch-diff.githubusercontent.com/raw/i3/i3/pull/2265.patch'
sudo patch -p0 /usr/bin/i3-dmenu-desktop < 2265.patch
```

### My favorite application isn't displayed right, how can I fix this?

#### Disabling client-side Qt decorations

Qt currently defaults to using the X11 backend instead of its native Wayland backend. To use the Wayland backend, set `QT_QPA_PLATFORM=wayland`. Then Qt will also draw client-side decorations for all windows, to disable this, set `QT_WAYLAND_DISABLE_WINDOWDECORATION="1"`

#### Window rules to adjust sway's borders

If you want to use a particular application's built-in window decorations over the sway borders, you can write a rule like this in your config:

    for_window [app_id="nautilus"] border none

#### Issues with Java applications

* Try to set `_JAVA_AWT_WM_NONREPARENTING=1` in your environment ([Source](https://github.com/swaywm/sway/issues/595)). You can achieve this by appending the following snippet to your `~/.profile` file:
```sh
if [ "$XDG_SESSION_DESKTOP" = "sway" ] ; then
    # https://github.com/swaywm/sway/issues/595
    export _JAVA_AWT_WM_NONREPARENTING=1
fi
```

This seems to fix blank windows and menus that are drawn at a wrong offset to the selected menu item.

#### Issues with JetBrains IDE popups/menus losing focus

Some JetBrains IDEs (including Android Studio) ship with a Java 1.8 JRE, but there are fixes included in later JRE versions that are necessary to run properly in Sway. You can instruct your IDE to use a different JRE through an invocation of the form:

```sh
STUDIO_JDK=/usr/lib/jvm/java-11-openjdk-amd64/ /opt/android-studio/bin/studio.sh
```

If you are running Sway 1.4 or earlier, you will also need to upgrade to Sway/wlroots master, as there are necessary fixes there too.

### Status icon doesn't show up

There are two standards for status icons: XEmbed and StatusNotifierItem (SNI). XEmbed is legacy and unimplemented in Sway. SNI is supported by swaybar. If your app uses XEmbed, the status icon won't show up. You should ask them to upgrade to SNI.

For network-manager-applet, see https://wiki.archlinux.org/index.php/NetworkManager#Appindicator

### I run a Linux distribution without systemd and sway does not start.

See [here](https://github.com/swaywm/sway/wiki/Running-Sway-without-systemd).

### I have a multi-gpu setup (like intel+nvidia or intel+amd) and sway does not start

Unless specified otherwise, `wlroots` will choose a card for you and you could have a similar message in sway's log:

To use a different default card (listed in `/dev/dri/`), set this environment variable before starting sway:

```sh
WLR_DRM_DEVICES=/dev/dri/card1 sway
```

It's likely that you want sway to use the integrated (Intel) card, because probably that's the only one directly connected to the laptop monitor. However, the mapping between node names in `/dev/dri/` and actual cards isn't guaranteed to be the same across reboots.

This script detects which is the device path of the integrated card and launches sway accordingly:

```sh
#!/bin/sh
val=$(udevadm info -a -n /dev/dri/card1 | grep boot_vga | rev | cut -c 2)
WLR_DRM_DEVICES="/dev/dri/card$val" sway
```

You can also configure multiple graphics cards like so:

```sh
WLR_DRM_DEVICES=/dev/dri/card0:/dev/dri/card1 sway
```

The first card is used for actual rendering, and display buffers are copied to the secondary cards for any displays connected to them.

### My GTK+3 theme isn't working

See [GTK 3 settings on Wayland](./GTK-3-settings-on-Wayland).

### After unplugging an external display, some applications appear too large on my HiDPI screen

See [wlroots issue #1119](https://github.com/swaywm/wlroots/issues/1119). This is an Xwayland bug fixed in 1.20.9.

Workaround:

1. If it does not exist, create the file  `~/.Xresources`
2. Add the following line to `~/.Xresources`:

   ```
   Xft.dpi: 96
   ```
3. Add the following line to the Sway config:
   ```sh
   exec xrdb -load ~/.Xresources
   ```

### Is an application using Xwayland?

To figure out whether an application uses Xwayland or native Wayland, you can try one of these solutions:

1. Run `xeyes` and move the mouse over the app. The eyes will only move if the window is using Xwayland.
2. Add `for_window [shell=".*"] title_format "%title :: %shell"` to your config file.
3. `swaymsg -t get_tree` dumps information about all windows.

### Mouse events (clicking, scrolling) aren't working on some of my workspaces

If your monitor layouts uses negative pixels, you're probably hitting this issue : https://gitlab.freedesktop.org/xorg/xserver/issues/899

This is a Xwayland bug. The workaround is to rearrange your workspaces to not use negative pixels.

### Xwayland DPI increases after hotplug

This is an [Xwayland bug](https://gitlab.freedesktop.org/xorg/xserver/-/issues/731). This usually results in oversized text. As a workaround, add `Xft.dpi: 96` to `~/.Xresources` and add `exec xrdb -load ~/.Xresources` to your Sway config.

### I can't open links in external applications in Firefox

If you get the message "Firefox is already running", set the environmental variable `MOZ_DBUS_REMOTE=1` (Firefox 74+, dbus required). See explanation here: [https://mastransky.wordpress.com/2020/03/16/wayland-x11-how-to-run-firefox-in-mixed-environment/](https://mastransky.wordpress.com/2020/03/16/wayland-x11-how-to-run-firefox-in-mixed-environment/)

### Android studio draws the menus in the wrong place

Try something like this:

```sh
# For Android Studio
export _JAVA_AWT_WM_NONREPARENTING=1
export STUDIO_JDK=/usr/lib/jvm/java-14-openjdk

# For Gradle
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk
```

Adjust the paths so that they point to a valid location on your system.

### GTK+ applications take 20 seconds to start

This is due to GTK+ waiting for `xdg-desktop-portal` to start via D-Bus. This times out because the D-Bus activated service doesn't know what `WAYLAND_DISPLAY` to connect to.

This can be fixed by adding the following to your configuration file:

```sh
exec systemctl --user import-environment DISPLAY WAYLAND_DISPLAY SWAYSOCK
exec hash dbus-update-activation-environment 2>/dev/null && \
     dbus-update-activation-environment --systemd DISPLAY WAYLAND_DISPLAY SWAYSOCK
```

Alternatively, set `GTK_USE_PORTAL=0` in your environment.

More details: https://github.com/swaywm/sway/issues/5732

### Wayland won't let me run apps as root

Generally speaking, running graphical applications as root is discouraged. Modern Linux distributions usually ship with a configured Polkit system which allows applications to request permissions for specific administrative actions as needed. Arch Linux wiki about Polkit is a good source of information https://wiki.archlinux.org/title/Polkit.

As a Sway user, all you probably need to do is run *any* one of the polkit auth agents. When a polkit auth agent is running you will get a prompt when an application supports Polkit and needs administrative permissions for some actions.

Auth agent exact location (and whether they are installed) depend on your distribution. Two most common agents are:
 * polkit-gnome-authentication-agent-1 (GTK/Gnome)
 * polkit-kde-authentication-agent-1 (QT/KDE)

They usually reside in `/usr/libexec` or `/usr/lib` directories. You will want to put for example following in your sway config:
`exec "/usr/libexec/polkit-gnome-authentication-agent-1"`

If the application does not support Polkit or you are running system without Polkit there is an additional fallback option if you really need to run a gui application as root: `sudo --preserve-env=XDG_RUNTIME_DIR,WAYLAND_DISPLAY <app>` or simply `sudo -E <app>`. This should be a last-resort option however.

### Clutter applications hang at startup

This is ultimately caused by Clutter's reliance on the deprecated `wl_shell` protocol. Unless/until https://gitlab.gnome.org/GNOME/clutter/-/merge_requests/5 is merged, a workaround is to set `CLUTTER_BACKEND=gdk` to have it use gdk rather than attempt to interface directly with the compositor. 

### Sway 1.6 shows garbage or a blank screen on Nouveau

Could manifest as a blank screen where windows or bars are not drawn at all, only the mouse pointer.

Could manifest an inactive display where the monitor receives no input at all.

Try setting `WLR_DRM_NO_MODIFIERS=1`.

This is due to two Nouveau bugs, fixed in these merge requests, and released in mesa 21.1.0:

- https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/8500
- https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/3724

### How can I setup keyboard volume keys?

You'll need to bind these keys in your configuration file. For instance, if you're using PulseAudio:

```
bindsym --locked XF86AudioMute exec pactl set-sink-mute @DEFAULT_SINK@ toggle
bindsym --locked XF86AudioLowerVolume exec pactl set-sink-volume @DEFAULT_SINK@ -5%
bindsym --locked XF86AudioRaiseVolume exec pactl set-sink-volume @DEFAULT_SINK@ +5%
bindsym --locked XF86AudioMicMute exec pactl set-source-mute @DEFAULT_SOURCE@ toggle
```

[SetEnvPage]: https://github.com/swaywm/sway/wiki/Setting-Environmental-Variables