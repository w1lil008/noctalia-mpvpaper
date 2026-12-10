# Noctalia Video Wallpaper

This version of `noctalia/mpvpaper` pauses for fullscreen and maximised Niri columns, battery power, and the Power Saver profile. The two power settings are independent. Requires Noctalia with plugin API 54 or later and `mpvpaper`.

## Install from a local checkout

```sh
gh repo clone w1lil008/noctalia-mpvpaper
cd noctalia-mpvpaper
noctalia msg plugins source add wallpaper-local path "$PWD"
noctalia msg plugins enable noctalia/mpvpaper
```

If you already have a local drop-in with the ID `noctalia/mpvpaper`, Noctalia gives the drop-in precedence over configured sources.

Based on Noctalia’s MIT-licensed [Video Wallpaper plugin](https://github.com/noctalia-dev/official-plugins/tree/3050ee4/mpvpaper). See [plugin documentation](mpvpaper/README.md) for its settings and IPC commands.
