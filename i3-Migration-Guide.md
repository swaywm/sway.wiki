Sway is *almost* a drop-in replacement for i3, but you may have to make a few changes to get everything working correctly. Here are a few common ones:

* Use the `output` command to configure outputs instead of xrandr
* Use the `output` command to configure your wallpaper instead of feh
* Use the `input` command to configure input devices
* Use xkb environment variables to customize your keyboard layout, not setxkb
* Replace usage of `i3-msg`, `i3-lock`, and so on, with the equivalent sway tools
* Sway handles quotes slightly differently from i3. If in doubt, sway commands are more like shell commands than i3.

See also:

[FAQ](https://github.com/SirCmpwn/sway/wiki)

[Differences from i3](https://github.com/SirCmpwn/sway/wiki/Differences-from-i3)

The man pages (start with `man sway`)