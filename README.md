# Shell Color Manager

GNOME Shell extension (GNOME 48) that customizes the shell's colors in light and dark mode, on top of GNOME's own style. App colors are not changed.

## Features

- **Light and dark colors**: 13 colors per mode for the top bar, dash, overview, menus, borders, Quick Settings and notifications, with undo and redo.
- **Color sets**: save, rename and swap sets, or pair a light and a dark set. Built-in: Light Default, Dark Default and Oled.
- **Visual tweaks**: transition duration, borders, no Quick Settings dimming, merged toggle arrows, calendar as card.
- **Automatic switch** between light and dark at two times of day.
- **Quick access** from the desktop menu and Quick Settings.
- **Dash to Panel** follows the top bar color.
- **Backup**: export and import everything as JSON.

## Credits

Originally derived from [Luminus](https://gitlab.com/dikasetyaprayogi/luminus-project) by dikasp. Licensed under the GPL (see COPYING).

## Install from source

```bash
git clone https://github.com/vidalwannabe/shell-color-manager.git \
  ~/.local/share/gnome-shell/extensions/shell-color-manager@vidalwannabe.github.io
glib-compile-schemas ~/.local/share/gnome-shell/extensions/shell-color-manager@vidalwannabe.github.io/schemas
```

Log out and back in, then enable it in Extensions or with:

```bash
gnome-extensions enable shell-color-manager@vidalwannabe.github.io
```
