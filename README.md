# hyprlock
Hyprland's simple, yet multi-threaded and GPU-accelerated screen locking utility.

## Features
 - Uses the ext-session-lock protocol
 - Support for fractional-scale
 - Fully GPU accelerated
 - Multi-threaded resource acquisition
 - Blurred screenshot as the background
 - Native fingerprint support (using libfprint's dbus interface)
 - Some of Hyprland's eyecandy: gradient borders, blur, animations, shadows, etc.
 - Broken LCD effect: progressive screen glitch effect triggered by laptop lid open
 - and more...

## Broken LCD Effect

A full-screen post-processing effect that simulates a broken LCD screen. The effect progressively worsens with each keystroke and auth failure, and can be triggered automatically when opening the laptop lid.

### Visual elements
 - Horizontal block displacement (glitch bands)
 - RGB channel shift (chromatic aberration)
 - Vertical colored interference lines
 - Random flickering
 - Dead pixels (bright/dark clusters)
 - CRT scanline overlay

### Configuration
```ini
general {
    broken_lcd = 1                        # enable broken LCD effect (0/1)
    broken_lcd_severity_inc = 0.03        # severity increase per keystroke
    broken_lcd_severity_fail = 0.15       # severity increase per auth failure
    broken_lcd_lid = 1                    # activate effect on laptop lid open
    broken_lcd_start_severity = 0.7       # starting severity when lid opens (0.0-1.0)
}
```

When `broken_lcd_lid` is enabled, hyprlock monitors `/sys/class/acpi/button/lid/LID/state` and activates the effect when the lid opens. The effect severity animates from 0 to `broken_lcd_start_severity`. Closing the lid resets the effect. Normal (non-lid) locks start clean.

## How it looks

![](https://i.ibb.co/8Bd98BP/20240220-00h12m46s.png)

## Docs / Configuration
[See the wiki](https://wiki.hyprland.org/Hypr-Ecosystem/hyprlock/)

## Arch install
```sh
pacman -S hyprlock # binary x86 tagged release
# or
yay -S hyprlock-git # compiles from latest source
```

## Building

### Deps
You need the following dependencies

- cairo
- hyprgraphics
- hyprlang
- hyprutils
- hyprwayland-scanner
- mesa (required is libgbm, libdrm and the opengl runtime)
- pam
- pango
- sdbus-cpp (>= 2.0.0)
- wayland-client
- wayland-protocols
- xkbcommon

Sometimes distro packages are missing required development files.
Such distros usually offer development versions of library package - commonly suffixed with `-devel` or `-dev`.

### Building

Building:
```sh
cmake --no-warn-unused-cli -DCMAKE_BUILD_TYPE:STRING=Release -S . -B ./build
cmake --build ./build --config Release --target hyprlock -j`nproc 2>/dev/null || getconf _NPROCESSORS_CONF`
```

Installation:
```sh
sudo cmake --install build
```
