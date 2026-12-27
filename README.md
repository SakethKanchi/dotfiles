# Linux Desktop Dotfiles

Personal Linux desktop configuration for an i3 session with Polybar, Picom, and a Tokyo Night palette.

## What is in `config/`

| Area | Configuration |
| --- | --- |
| Session and desktop | [i3](config/i3/), [Picom](config/picom/), [Dunst](config/dunst/), [Rofi](config/rofi/), [GTK 3](config/gtk-3.0/), [dconf](config/dconf/) |
| Bars and widgets | [Polybar](config/polybar/), [Eww](config/eww/), [Cava](config/cava/), [btop](config/btop/) |
| Terminal and files | [Alacritty](config/alacritty/), [Kitty](config/kitty/), [ranger](config/ranger/), [Starship](config/starship.toml) |
| Audio | [PulseAudio](config/pulse/) |

## Use it

Install the applications you want to use, back up their existing settings, and copy the corresponding files from `config/` into `~/.config/`. Review any monitor names, paths, and shortcuts before restarting the session. Fonts and themes are stored separately under [fonts](fonts/) and [usr/share/themes](usr/share/themes/).

The optional [Polybar weather script](config/polybar/scripts/weather.py) needs Python `requests` and `OPENWEATHER_API_KEY` in Polybar's environment. Set the city ID in the script to match your location.

## Credits

The Polybar theme files credit [rototrash](https://github.com/rototrash). The Picom configuration names the [jonaburg fork](https://github.com/jonaburg/picom) for effects. The weather script credits krive001 for language support.
