# Omarchy for Tern

[Tern](https://stencil.so/tern) follows your [Omarchy](https://omarchy.org) theme as you switch, including light and dark mode, tabs, sidebar, cursor, selection, and all 16 ANSI colors. Tern keeps control of window and pane transparency.

## Install

Run this on your Omarchy desktop with `tern` and `git` on your `PATH`:

```sh
tern plugin install github.com/acrogenesis/tern-omarchy
```

The current theme applies automatically. If Tern is closed, it applies the next time you open it. Run `tern plugin list` to check that `tern-omarchy` is **ready**.

Switch themes from Omarchy’s menu as usual. The plugin reads the active palette, so custom themes work too. There’s no separate theme to select in Tern and no Omarchy hook to install.

![Tern using Tokyo Night over Omarchy’s Winding Road wallpaper](screenshots/tokyo-night.webp)

| Catppuccin Latte | Hackerman |
| --- | --- |
| [![Light Tern window with the Color Fade wallpaper](screenshots/catppuccin-latte.webp)](screenshots/catppuccin-latte.webp) | [![Dark Tern window with the Synth Scape wallpaper](screenshots/hackerman.webp)](screenshots/hackerman.webp) |

## Update

```sh
tern plugin install github.com/acrogenesis/tern-omarchy --force
```

## Disable or remove

To stop syncing and restore your previous appearance, turn off **Omarchy** in **Settings → Plugins**. To uninstall, run this while Tern is open:

```sh
tern plugin remove tern-omarchy
```

## How it works

The plugin runs in the local Tern window, even when a terminal is connected to a remote host. It checks `~/.local/state/omarchy/current/theme/colors.toml` once a second and runs `omarchy theme color --all` on startup and when the palette changes. It generates `dark-omarchy.css` or `light-omarchy.css` in Tern’s `themes` directory and selects the matching appearance. It won’t overwrite a user-created file with the same name.

Screenshots show Tern 1.0 with a custom Fastfetch layout over [Omarchy’s stock wallpapers](https://github.com/omacom/omarchy-themes-backgrounds) ([wallpaper license](screenshots/BACKGROUNDS-LICENSE)).
