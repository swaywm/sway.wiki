If your toolkit/library supports this, you can have your apps run natively (without XWayland) by setting some environmental variables (you can add them to your launcher script or a session file (if you're using a dm)).

Beware: clipboard synchronization between X and Wayland is not yet implemented.

## GTK+ (3.0+)
```
GDK_BACKEND=wayland
CLUTTER_BACKEND=wayland
```

GTK+3 renders CSD (client-side decorations) under the wayland by default. To disable them, apply the following patch to GTK+: `[https://aur.archlinux.org/cgit/aur.git/plain/gtk3-make-csd-optional.patch?h=gtk3-optional-csd](https://aur.archlinux.org/cgit/aur.git/plain/gtk3-make-csd-optional.patch?h=gtk3-optional-csd)` and set:
```
GTK_CSD=0
```

## Qt5
```
QT_QPA_PLATFORM=wayland-egl
```
Qt5 renders CSD (client-side decorations) under the wayland backend by default. To disable them, set the following.
```
QT_DISABLE_WINDOWDECORATION=1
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

## Java
Some Java AWT applications would not display properly unless you set the following.
```
_JAVA_AWT_WM_NONREPARENTING=1`
```