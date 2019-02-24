If your toolkit/library supports this, you can have your apps run natively (without Xwayland) by setting some environment variables (you can add them to your launcher script or a session file if you're using a display manager).

You can disable Xwayland (X clients under Wayland) support by specifying `xwayland disable` in your Sway config.

## GTK3

Wayland should be selected by default. If not:

```
GDK_BACKEND=wayland
CLUTTER_BACKEND=wayland
```
Setting ```GDK_BACKEND=wayland``` however can still lead to startup crashes with some applications, e.g. [firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1416186) and chromium (as of Feb. 2019).

As of 2019-02-24 on Arch Linux `firefox-65.0.1-1` it doesn't crash and works seamlessly.

## Qt5

Wayland is used by default if `XDG_SESSION_TYPE=wayland` is set (ie. if you use a display manager). If not:

```
QT_QPA_PLATFORM=wayland-egl
```

To use your monitor's DPI instead of the default of 96 DPI:

```
QT_WAYLAND_FORCE_DPI=physical
```

## Elementary/EFL

```
ECORE_EVAS_ENGINE=wayland_egl
ELM_ENGINE=wayland_egl
```

You could set them to `wayland_shm` instead, if you want to use software rendering.

## SDL

```
SDL_VIDEODRIVER=wayland
```

## GLFW

Wayland needs to be selected at compile-time. Arch users can install `glfw-wayland`.

## Java under Xwayland

Some Java AWT applications would not display properly unless you set the following.

```
_JAVA_AWT_WM_NONREPARENTING=1
```