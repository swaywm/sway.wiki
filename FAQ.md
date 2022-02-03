## FAQ

### Before asking questions...

Update both sway and wlroots and then try again. Look through [known issues](https://github.com/swaywm/sway/issues) in sway and [known issues](https://github.com/swaywm/wlroots/issues) in wlroots. Did you read the man pages? Start with `man sway`. Read your config file, too. And read the log.

### How do I get rid of title bars on applications?

Use the `default_border` command in your config. `default_border normal` shows title bars, whereas `none` and `pixel` do not. The `border` command operates on the currently focused window only. `default_border` is a setting, `border` is an action.

Note that `default_border` only affects new windows. Even after reloading sway, you will need to close and re-open any windows you do not wish to see the title bar on.

### Where are my tray icons?

Initial tray icon support for swaybar was merged with [#3249](https://github.com/swaywm/sway/pull/3249) pull request. Missing features are tracked in [#3799](https://github.com/swaywm/sway/issues/3799).

### How do I configure urxvt transparency?

urxvt transparency requires "real transparency" settings. Add this to your `.Xresources` and reload via `xrdb ~/.Xresources`:

```
URxvt*depth: 32
URxvt*background: rgba:0000/0000/0200/c800
```

Be aware that this configuration will conflict with the `URxvt.reversevideo` and if you enable the reversevideo option, the text will become transparent instead of the background.

You may wish to add `exec xrdb ~/.Xresources` to your sway config to configure this on startup.

### I'm not using logind but still want DBus/PolKit/power management to work.

What can I do?

If you're using ConsoleKit2, launch sway using

```sh
exec ck-launch-session dbus-launch --sh-syntax --exit-with-session sway
```

Alternatively, you could omit the `ck-launch-session` part.

### xbacklight

xbacklight is, as the name would imply, a tool for X. Instead, you can use [brightnessctl](//github.com/Hummer12007/brightnessctl), [brillo](https://gitlab.com/cameronnemo/brillo), [light](//github.com/haikarainen/light) or just directly manipulate `/sys/class/backlight`.

For instance:

```
bindsym --locked XF86MonBrightnessDown exec brightnessctl set 5%-
bindsym --locked XF86MonBrightnessUp exec brightnessctl set 5%+
```

### Which terminal emulator can I use?

You can use either X- or Wayland-native terminal emulator with little difference in terms of functionality.

[Alacritty](https://github.com/jwilm/alacritty), [Kitty](https://sw.kovidgoyal.net/kitty/), or [foot](https://codeberg.org/dnkl/foot) will use Wayland without additional configuration. You can use VTE-based terminals like GNOME Terminal. X-based `urxvt` is another popular option.

### Why am I getting `Error on line XX […] Unknown key`?

In your config, you should replace at line XX `bindsym` by `bindcode`.

### Locale-specific configuration tricks

#### Workspace switching on the French layout

Because French number keys only produce numbers when Shift is pressed (or Caps Lock is active), you'll need to setup key bindings with the various special characters under the numbers (&, é, ", etc):

```
bindsym $mod+ampersand workspace 1
bindsym $mod+eacute workspace 2
bindsym $mod+quotedbl workspace 3
bindsym $mod+apostrophe workspace 4
bindsym $mod+parenleft workspace 5
bindsym $mod+minus workspace 6	# +section on Apple keyboards
bindsym $mod+egrave workspace 7
bindsym $mod+underscore workspace 8	# +exclam on Apple keyboards
bindsym $mod+ccedilla workspace 9
bindsym $mod+agrave workspace 10
```

#### Key bindings on a dual US/Russian layout

If you have configured your keyboard with a US and a Russian layout (`input * xkb_layout us,ru`), your bindings using Latin script letters won't work when the Russian keyboard is active (for instance, `$mod+f` won't work, because you can't produce the letter `f` with the Russian layout).

To make key bindings work regardless of the currently active layout, you can use `bindsym --to-code`:

```
bindsym --to-code {
    $mod+b splith
    $mod+v splitv
}
```