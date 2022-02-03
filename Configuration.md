## Configuration

The suggested location for the sway configuration file is `~/.config/sway/config`. To begin configuring sway, create this directory and copy the default config.

```sh
mkdir -p ~/.config/sway
cp /etc/sway/config ~/.config/sway/
$EDITOR ~/.config/sway/config
```

Read the default config - it has comments that explain what each option does. Read `man 5 sway` for more information about each config command.

### Display configuration

Sway manages displays for you, **xrandr** should not be used.

Run `swaymsg -t get_outputs` to get a list of output names. Then use the `output` command to arrange your displays.

For detailed information, check the manual. Run `man 5 sway-output`.

#### Multihead

Managing multiple monitors is simple through the use of multiple `output` commands.

e.g., if we want to have a monitor with \<name\> HDMI1 and a resolution of 1920x1080, and to the right of it a laptop monitor with \<name\> eDP1 and a resolution of 1600x900; the following two commands can be placed in your config file:

```
output HDMI1 pos 0 0 res 1920x1080
output eDP1 pos 1920 0 res 1600x900
```

Take a note that you might want to change the focus of monitor on sway launch. Add this to your sway config:
```
focus output <name-or-identifier>
```
or
```https://wiki.archlinux.org/index.php/NetworkManager#Appindicator
exec swaymsg focus output <name-or-identifier>
```
so it doesn't trigger on reload.

For more details read `man 5 sway-output`.

#### Clamshell Mode
AKA Closed Display mode. This mode is where your laptop lid is closed and you have external monitor(s) as outputs. As of Sway 1.1 you can use switch events to drive certain functionality, such as disabling an output upon a laptop lid being closed. Pass your laptop output name into the following, which can by found with: `swaymsg -t get_outputs` for example `eDP-1`.

```
set $laptop <laptop_output_identifier>
bindswitch --reload --locked lid:on output $laptop disable
bindswitch --reload --locked lid:off output $laptop enable
```

However, when reloading sway while using clamshell mode, the displays may reset (i.e. both displays will be enabled). To stop this, save this bash script:

```
#!/usr/bin/bash
if grep -q open /proc/acpi/button/lid/LID/state; then
    swaymsg output <LAPTOP> enable
else
    swaymsg output <LAPTOP> disable
fi
```

Replace `<LAPTOP>` with the name of the display.

To make sure this script runs whenever Sway is reloaded, add this line to your sway config:

```
exec_always /path/to/script.sh
```

#### HiDPI

HiDPI can be enabled via `output` and its **scale** option.

`output <name> scale <I>`

&lt;I&gt; is the integer scaling factor (usually 2 for HiDPI screens)

If scaling is active, it has to be considered when defining relative positions. For example, if the scaling factor for the left monitor (HDMI1) is 2, the relative position for the right output has to be divided by 2. This example is illustrated by the configuration below:

```
output HDMI1 scale 2
output HDMI1 pos 0 0 res 3200x1800
output eDP1 pos 1600 0 res 1920x1080
```

Note that the x-pos of eDP1 is 1600 = 3200/2.

**Fractional scaling**

Fractional scaling is supported but is not recommended. Your display does not have fractional pixels - and if you enable fractional scaling we cannot display your windows faithfully, and your image quality will be degraded. You should instead choose the integer scale factor appropriate for your display and configure your software's font size as necessary. If you still want to use fractional scaling, it is as simple as e.g. `output <name> scale 1.5`.

#### Display rotation

`output <name> transform 90` will rotate output `<name>` by 90 degrees clockwise.  Read `man 5 sway-output` and search for `transform` to see other options, like flipping across an axis.

For automatic display rotation via a built-in accelerometer, see [rot8](https://github.com/efernau/rot8).

#### Redshift equivalent

[Redshift](http://jonls.dk/redshift/) adjusts the color temperature of your screen according to your surroundings. This may help your eyes hurt less if you are working in front of the screen at night. Unfortunately, Redshift does not support Wayland. There's an open pull request with a patch to support Wayland: https://github.com/jonls/redshift/pull/663.

However, there is a fork of Redshift called [gammastep](https://gitlab.com/chinstrap/gammastep) which does have Wayland support. On Arch Linux, it is available as an [official package](https://www.archlinux.org/packages/community/x86_64/gammastep/).

Another alternative is [wlsunset](https://git.sr.ht/~kennylevinsen/wlsunset), which is more lightweight.

### Input configuration

A list of input devices is available by running `swaymsg -t get_inputs`. Use the identifier for the device you want to configure in your config file:

```
input <identifier> {
    # ...config options...
}
```

Nothing prevents having multiple configurations for different specific devices:

```
# default layout
input "1:1:AT_Translated_Set_2_keyboard" {
   xkb_layout us
}

# custom layout for an external keyboard
input "1452:591:Custom_Keyboard" {
   xkb_layout YourCustomLayout
}
```

See `man 5 sway-input` for a summary of the available options.

#### Keyboard layout

```
input "type:keyboard" {           # or input <identifier>
    xkb_layout us,de
    xkb_variant ,nodeadkeys
    xkb_options grp:alt_shift_toggle
}
```

See `man 7 xkeyboard-config` for options you can use with the `xkb_layout`, `xkb_model`, `xkb_options`, `xkb_rules`, and `xkb_variant` commands. Separate multiple options with commas.

User-specific settings such as symbols will be loaded from their respective directories in `~/.xkb/` or `$XDG_CONFIG_HOME/xkb/`.

**Examples**:

* Make caps lock work as escape: `xkb_options caps:escape`
* Swap escape and caps lock: `xkb_options caps:swapescape`
* Make caps lock work as control: `xkb_options ctrl:nocaps`
* Swap left alt and super, *and* set caps lock to escape: `xkb_options altwin:swap_lalt_lwin,caps:escape`

Note that to trigger several options, you need to list them separated with a comma, e.g. `xkb_options caps:escape,altwin:swap_lalt_lwin`; if you instead write several `xkb_options`-lines, only the last one will take effect.

#### Load custom xkb keymap file (since [#3999](https://github.com/swaywm/sway/issues/3999))
```
input "type:keyboard" {           # or input <identifier>
    xkb_file ~/.config/xkb/custom
}
```

#### Keyboard repeat delay and rate

```
input "type:keyboard" {           # or input <identifier>
    repeat_delay 500
    repeat_rate 5
}
```

#### Load a modified custom xkb keymap (xmodmap equivalent)

See [#4250](https://github.com/swaywm/sway/issues/4250#issuecomment-711222006)

If you just want to change a couple of keymappings, you can create your own by overriding the keymappings of your usual layout.

```
input type:keyboard {

  # Modified programmer Dvorak. File at ~/.xkb/symbols/dvp_alt_gr_remapped_to_super
  xkb_layout "dvp_alt_gr_remapped_to_super"

  # Capslock key should work as escape key
  # See /usr/share/X11/xkb/rules/xorg.lst for options
  xkb_options caps:escape

  repeat_delay 250
  repeat_rate 45
}
```

The entirety of `~/.xkb/symbols/dvp_alt_gr_remapped_to_super`:

```
default partial alphanumeric_keys
xkb_symbols "basic" {
        include "us(dvp)"
        name[Group1] = "Modified programmer Dvorak";
        key <RALT> { [ Super_L, Super_R ] };
};
```

The full documentation on how to override keymappings is available [at this link](https://www.charvolant.org/doug/xkb/html/node5.html). Here a [slightly digested version](https://git.sr.ht/~jman/dotfiles/tree/refs/heads/master/xkb/README.md) with a practical commented example.

#### Libinput config options

```
input <device name> {
    left_handed enabled
    tap enabled
    natural_scroll disabled
    dwt enabled
    accel_profile "flat" # disable mouse acceleration (enabled by default; to set it manually, use "adaptive" instead of "flat")
    pointer_accel 0.5 # set mouse sensitivity (between -1 and 1)
}
```

See `man 5 sway-input` for all available options.

### Wallpapers

Feh and similar tools do not work on Wayland. Sway supports setting wallpapers through the `output` command, using the **bg** option:

e.g. `output HDMI-A-1 bg ~/wallpaper.png stretch`

See output configuration options in `man 5 sway-output`.

Also, see [[ https://github.com/swaywm/sway/wiki/Useful-add-ons-for-sway ]] for more ideas.

### Swaybar configuration

Swaybar supports most of the same features as i3bar, and is configured in the
same way. Add a `bar` section to your config:

```
bar {
    # ...bar options..
}
```

For the full list of options, see `man 5 sway-bar`.
