This page is intended as a guide for those who wish to build the HEAD of Sway and wlroots for testing or development purposes. If you are an end-user, this page isn't relevant to you.

# Dependencies
You're going to need the following to get started:
* git
* gcc
* [meson](https://mesonbuild.com/)
* [ninja](https://ninja-build.org/)

You'll also need the dependencies, which you can find in the [README](https://github.com/swaywm/sway/blob/master/README.md). 
* On Debian-based distros, library packages are commonly suffixed by `-dev`
* On Fedora/RHEL, library packages are commonly suffixed by `-devel`
* On Arch Linux, there are convenient `sway-git` and `wlroots-git` package bundles, which contain everything you'll need to compile their respective projects

Avoid package bundles on distros other than Arch Linux, as they are usually outdated.

# Variables
_If you're not using bash or don't want to add the paths below to your `.bashrc`, you can paste these lines into your terminal to set the variables for the current terminal session only._

Ensure that `/usr/local/bin` is in your `PATH` by executing `echo $PATH`. If it isn't, open the `.bashrc` file located in your home directory and add:

```
export PATH=/usr/local/bin:$PATH
```

Ensure that your `PKG_CONFIG_PATH` contains `/usr/local/lib/pkgconfig` and `/usr/local/lib64/pkgconfig` by executing `echo $PKG_CONFIG_PATH`. If it doesn't, open the `.bashrc` file located in your home directory and add: 

```
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH
export PKG_CONFIG_PATH=/usr/local/lib64/pkgconfig:$PKG_CONFIG_PATH
```

Ensure that your `LD_LIBRARY_PATH` contains `/usr/local/lib/` and `/usr/local/lib64/` by executing `echo $LD_LIBRARY_PATH`. If it doesn't, open the `.bashrc` file located in your home directory and add: 

```
export LD_LIBRARY_PATH=/usr/local/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/local/lib64/:$LD_LIBRARY_PATH
```

Execute `source ~/.bashrc` to update the variables for your current terminal session.

# Compiling
You're now ready to compile wlroots, which is the Wayland compositor library used by Sway. 
* Clone the [`wlroots`](https://github.com/swaywm/wlroots) repository with git
* Execute `meson build`, which will create the `build` directory
* Execute `sudo ninja -C build install` to build and install wlroots
* Verify that either `/usr/local/lib` or `/usr/local/lib64` contain `libwlroots.so`

Now that wlroots is built and installed, you can build Sway.
* Clone the [`Sway`](https://github.com/swaywm/sway) repository with git
* Execute `meson build`, which will create the `build` directory
* Execute `sudo ninja -C build install` to build and install wlroots
* Verify that `/usr/local/bin` contains the `sway`, `swaybar`, `swaylock`, etc. binaries

Since Sway and wlroots development moves quite fast, it's common to have issues compiling Sway if your installed version of wlroots is behind. As a first step of compile error troubleshooting, pull, build, and reinstall wlroots.