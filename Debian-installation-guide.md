<span style="color:red;">Preface: These instructions don't currently work, as "this will need libjson-c-dev >= 0.13 which is currently not in debian buster"</span>

Note: these instructions are community-maintained, are not supported by sway, and *are known to be outdated*.

This document will guide you through installing sway on Debian stretch (stable). Please edit this page if you spot inaccuracies or grammar errors.

We'll first need to install a recent version of Wayland:

````
 sudo apt-get install libgles2-mesa-dev libdrm2 libdrm-dev libegl1-mesa-dev xwayland
````
Change 'http://http.debian.net/debian' to your mirror of choice.

Next we'll install [Wlc](https://github.com/Cloudef/wlc) and its dependencies:
````
sudo apt-get install cmake build-essential libinput10 libinput-dev libxkbcommon0 libxkbcommon-dev libudev-dev libxcb-image0 libxcb-image0-dev libxcb-composite0 libxcb-composite0-dev libxcb-xkb1 libxcb-xkb-dev libgbm1 libgbm-dev libdbus-1-dev libsystemd-dev zlib1g-dev libpixman-1-dev libxcb-ewmh-dev wayland-protocols git

git clone https://github.com/Cloudef/wlc.git
cd wlc
git submodule update --init --recursive
mkdir target
cd target
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DSOURCE_WLPROTO=ON ..
make
sudo make install
````
**TODO: Installing packages using make install is NOT the Debian way of doing things, and could break the system!**

Read here: https://wiki.debian.org/DontBreakDebian#Don.27t_.27make_install.27

Instructions should either be updated to be installed to /usr/local prefix instead, or somehow make wlc library run locally along with the sway binary. Alternatively use `checkinstall`to debianize it. 

Note: libxcb-emwh-dev is not included as a dependency in the install script, but I found that CMake refused to generate the necessary files without it. On Debian Jessie systems, substitute `libinput10` for `libinput5`.

Finally, we can install sway itself.

Note: If `apt-get install` tries to use lots of bandwidth and space, please try adding ` -o APT::Install-Recommends=0 -o APT::Install-Suggests=0` at the end of the command, to skip downloading optional dependencies.

````
sudo apt-get install meson libelogind-dev libpcre3 libpcre3-dev libcairo2 libcairo2-dev libpango1.0-0 libpango1.0-dev asciidoc libjson-c3 libjson-c-dev libcap-dev xsltproc libpam0g-dev
git clone https://github.com/SirCmpwn/sway.git
cd sway/
git checkout 1.0
meson build # this will need libjson-c-dev >= 0.13 which is currently not in debian buster
ninja -C build
sudo ninja -C build install
````

Note: Installing libgdk-pixbuf2.0-0 and libgdk-pixbuf2.0-dev helped me get rid of a pixbuf2.0 required but not found error message on a fresh install of Debian 9.6.

Now we can run 'sway' inside an active X session to try it out!

To prevent your desktop environment from starting up on boot you'll need to disable the Systemd target that starts it. [This article](https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal) is good reading material to learn more about the following commands.

First let's require some information about our system:
````
>> systemctl get-default
graphical.target
>> systemctl list-dependencies graphical.target
graphical.target
● ├─accounts-daemon.service
● ├─exim4.service
● ├─gdm.service
● ├─gdomap.service
● ├─irqbalance.service
● ├─minissdpd.service
● ├─speech-dispatcher.service
● ├─systemd-update-utmp-runlevel.service
● └─multi-user.target
●   ├─anacron.service
●   ├─atd.service
●   ├─avahi-daemon.service
●   ├─cron.service
●   ├─cups-browsed.service
●   ├─cups.path
●   ├─dbus.service
●   ├─exim4.service
●   ├─gdomap.service
●   ├─irqbalance.service
●   ├─minissdpd.service
●   ├─ModemManager.service
●   ├─networking.service
●   ├─NetworkManager.service
●   ├─pppd-dns.service
●   ├─rc-local.service
●   ├─rsyslog.service
●   ├─speech-dispatcher.service
●   ├─systemd-ask-password-wall.path
●   ├─systemd-logind.service
●   ├─systemd-update-utmp-runlevel.service
●   ├─systemd-user-sessions.service
●   ├─basic.target
●   │ ├─-.mount
●   │ ├─alsa-restore.service
●   │ ├─alsa-state.service
````

The gdm.service is responsible of starting up your current desktop environment (try 'man gdm3'). Note the the multi-user.target is responsible for essential services like network management. The rest of the direct dependencies of graphical (the services between multi-user and graphical above) were not really useful to me and so I decided to configure multi-user.target as being the new default. By doing this, Gnome will not start up and instead you'll be presented with a terminal login on boot. After logging in you can run 'sway' to start up your new window manager!

````
systemctl set-default multi-user.target
````







