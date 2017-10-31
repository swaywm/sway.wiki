Sway is *almost* a drop-in replacement for i3, but you may have to make a few changes to get everything working correctly. Here are a few common ones:

* Use the `output` command to configure outputs instead of xrandr
* Use the `output` command to configure your wallpaper instead of feh
* Use the `input` command to configure input devices
* Use xkb environment variables to customize your keyboard layout, not setxkb
* Replace usage of `i3-msg`, `i3-lock`, and so on, with the equivalent sway tools. There is no replacement for `i3-nagbar`. However, `i3-nagbar` works with Sway if you wish to continue to use it. 
* Sway handles quotes slightly differently - commands are handled more like shell commands

## Migrating related tools

Many related tools that you may use with i3 and X11 will also work with Sway thanks to XWayland. How are some known issues with projects that be used with i3 that aren't yet ready for Sway/Wayland.

 * **pasystray**, the PulseAudio sound systray widget, may [crash under Wayland].(https://github.com/christophgysin/pasystray/issues/90)
 * **i3-raise-and-run** [needs updates to work with Sway](https://github.com/gustavnikolaj/i3-run-or-raise/issues/3).

## See Also

 * [FAQ](https://github.com/SirCmpwn/sway/wiki)
 * [Differences from i3](https://github.com/SirCmpwn/sway/wiki/Differences-from-i3)
 * The man pages (start with `man sway`)