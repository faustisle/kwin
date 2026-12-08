# Global tearing fork of KWin

This is a fork of KWin that adds a **global tearing** mode. When enabled, KWin
requests asynchronous presentation for ordinary composited desktop frames,
including the desktop, windowed applications, panels, notifications, animations,
workspace transitions and cursor updates.

Global tearing does not require a fullscreen window, a tearing-protocol request,
a window rule, or a particular focused application. It still depends on the
output and DRM driver advertising async page-flip support; if async presentation
is rejected, KWin falls back to synchronized presentation.

## Tested with

- KDE Plasma 6.8.3 / KWin 6.8.3
- Plasma Login Manager 6.8.3
- Arch Linux with Intel i915 (Intel UHD Graphics 620), atomic KMS and async page flips

Both the regular Plasma global-tearing session and the AeroThemePlasma
global-tearing session were tested with this setup.

## Build

Install the same build dependencies as your distribution's KWin package, plus
CMake and Ninja. Use the KDE Frameworks, Qt, Plasma and KDecoration versions that
match the KWin branch being built.

```sh
cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DKDE_INSTALL_LIBEXECDIR=lib \
    -DKDE_INSTALL_LIBDIR=lib

ninja -C build
```

## Install

Installing directly over the system KWin is easiest to test, but keep your
distribution's original KWin package available for rollback. Prefer a test VM or
a locally built distribution package.

Stage the installation first:

```sh
DESTDIR="$PWD/stage" ninja -C build install
```

Or install system-wide:

```sh
sudo ninja -C build install
```

Log out and back in after installing so the new KWin is loaded.

## Usage

### Persistent configuration

```ini
[Compositing]
ForceTearing=true
```

Or from a terminal:

```sh
kwriteconfig6 --file kwinrc --group Compositing --key ForceTearing true
qdbus6 org.kde.KWin /KWin reconfigure
```

### Environment override

```sh
KWIN_FORCE_TEARING=1 kwin_wayland
```

This is useful for testing or for enabling tearing only for a specific session.

### Separate Plasma session

A session-scoped setup leaves normal Plasma untouched. Create a wrapper:

```sh
#!/bin/sh
export KWIN_FORCE_TEARING=1
exec /usr/lib/plasma-dbus-run-session-if-needed /usr/bin/startplasma-wayland "$@"
```

Install it as `/usr/local/bin/startplasma-tearing`, then add a session entry:

```ini
[Desktop Entry]
Type=Application
Name=Plasma (Global Tearing)
Comment=Plasma Wayland with KWin global tearing
Exec=/usr/local/bin/startplasma-tearing
TryExec=/usr/local/bin/startplasma-tearing
DesktopNames=KDE
```

Save it as
`/usr/local/share/wayland-sessions/plasma-tearing.desktop`, then log out and
select **Plasma (Global Tearing)** in the login manager.

For a session-scoped setup, keep `ForceTearing=false` in `kwinrc` so normal
Plasma sessions do not enable global tearing.

### AeroThemePlasma session

AeroThemePlasma installs its own launcher at `/usr/bin/startatp-wayland` and a
session entry at `/usr/share/wayland-sessions/aerothemeplasma.desktop`. Create a
wrapper that keeps Aero's environment but enables global tearing:

```sh
#!/bin/sh
export KWIN_FORCE_TEARING=1
export XDG_SESSION_TYPE=wayland
export XDG_CURRENT_DESKTOP=KDE

# Avoid inheriting the greeter's display variables, which can make KWin choose
# the Wayland or X11 backend instead of DRM during the session switch.
unset WAYLAND_DISPLAY
unset DISPLAY

exec /usr/bin/startatp-wayland "$@"
```

Install it:

```sh
sudo install -m 0755 /path/to/startatp-tearing /usr/local/bin/startatp-tearing
```

Back up the original Aero session entry and replace it:

```sh
sudo cp -a /usr/share/wayland-sessions/aerothemeplasma.desktop \
    /usr/share/wayland-sessions/aerothemeplasma.desktop.orig
```

```ini
[Desktop Entry]
Type=Application
Name=AeroThemePlasma (Global Tearing)
Comment=KDE Plasma running AeroThemePlasma with KWin global tearing
Exec=/usr/local/bin/startatp-tearing
TryExec=/usr/local/bin/startatp-tearing
DesktopNames=KDE
X-KDE-PluginInfo-Version=6.8.0
```

Save it as `/usr/share/wayland-sessions/aerothemeplasma.desktop`, then log out
and select **AeroThemePlasma (Global Tearing)**.

AeroThemePlasma's installer may overwrite this session entry or install its own
system libraries on update. Keep the original session file and your distribution
packages available for rollback, and reapply the wrapper after Aero updates.

### Verify

Enable the **Show FPS** desktop effect. A working global-tearing session shows
`Tearing` instead of `VSync`. KWin's journal also reports presentation mode
changes:

```sh
journalctl --user -u plasma-kwin_wayland -b | grep -i "presentation mode"
```

## Notes

- Global tearing overrides `AllowTearing`, fullscreen eligibility, window rules
  and `wp_tearing_control_v1` hints while `ForceTearing`/`KWIN_FORCE_TEARING` is
  active.
- The cursor and other overlay content are composed into the primary framebuffer
  so async commits contain only the primary plane. The cursor therefore remains
  visible without the hardware cursor plane.
- Direct scanout is disabled while global tearing is active on an output.
- Outputs without async page-flip capability continue to use synchronized
  presentation.
