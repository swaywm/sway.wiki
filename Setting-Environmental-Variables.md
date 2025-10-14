
How you set variables will depend on how sway was started. 
The explanation below was based on these [sources][webref1]

Environment variables are inherited from the process that starts sway. You need to set variables there.

**Some of the possible options are:** 
- display/login manager: check the documentation.
- login shell: export them there before launching sway.
- systemd user service: use the EnvironmentFile= key and an environment file.
- Distro-specific mechanisms.

## Login Manager

### PAM
You can set environment variables through `pam_env`, however they will be set system-wide, including across different sessions and users.  
There are two ways you can configure PAM to load environment variables, by editing `/etc/security/pam_env.conf` or `/etc/environment`.

Example for `/etc/security/pam_env.conf` (`QT_QPA_PLATFORMTHEME` being the variable we want to edit, `qt5ct` being the value we want to set): 
```
QT_QPA_PLATFORMTHEME DEFAULT=qt5ct
```

Example for `/etc/environment` consisting of the same variable/value:
```
QT_QPA_PLATFORMTHEME=qt5ct
```

~You could also edit `~/.pam_environment` the same way you would with `/etc/environment`~, however this is disabled by default since [PAM 1.4.0][webref3a], and slated for removal since [PAM 1.5.0][webref3b] (2020). It is recommended that you do not rely on it.

For more information about this approach, see [this ArchWiki page][webref4].

## Systemd User Service

If sway is launched as systemd user service, You can set variables using the [environment.d][webref-envd] mechanism. Environment variables set there will be read by the --user systemd, and since everything is started in its hierarchy variables will properly propagate.
This will not work with some login managers.

For more info: ```man environment.d```  

[Example with sddm as login manager][webref2], GDM also support environment.d

## Distro-Specific Solutions

### Fedora

Starting with Fedora 38, the `sway-config-fedora` package is available. Which provides a desktop session file `/usr/share/wayland-sessions/sway.desktop` for Display Managers, that invokes the session script `/usr/bin/start-sway`, also included in the package. This session script sources both the system-global `/etc/sway/environment` and the user-specific `$HOME/.config/sway/environment` files, if it exists. Any env variables defined there will be visible by every program launched by sway.
The session script also claims to import the environment maintained by systemd, but I have not tested this.

Note: Fedora also ships the `sway-config-upstream` package, which does not provide support for defining env variables. I believe `sway-config-fedora` is installed by default only with the sway spin. I had to manually install it.

Tested on: FC42 (vanilla desktop, not a spin), with LightDM.

## Login Shell
If you launch sway from your login shell, your ~/.zprofile or ~/.profile should work.

Certain session scripts may also read these files, but it varies. 

## Setting Variables in the Sway Config does NOT work

Variables defines in the sway config file via `set $foo bar`, are unrelated to environment variables. 
You cannot define env variables this way.

Calling `exec sh -c 'export FOO=bar'` only defines an env var in a sub-shell that immediately exits. This has no effect on any processes launched later.


[webref1]: https://www.reddit.com/r/swaywm/comments/eewutx/how_to_set_environment_variables_before_starting/
[webref2]: https://github.com/gdamjan/sway-setup
[webref3a]: https://github.com/linux-pam/linux-pam/releases/tag/v1.4.0
[webref3b]: https://github.com/linux-pam/linux-pam/releases/tag/v1.5.0
[webref4]: https://wiki.archlinux.org/title/Environment_variables#Using_pam_env
[webref-envd]: https://man.archlinux.org/man/environment.d.5