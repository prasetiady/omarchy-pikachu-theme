# Pikachu theme for Omarchy

A dark navy [Omarchy](https://omarchy.org) theme with a Pikachu-yellow accent, made for the Pokémon Night Out Pikachu wallpaper.

## Install the theme

1. To download the wallpaper, run this command:

	```bash
	curl -fL --create-dirs -o ~/.config/omarchy/backgrounds/pikachu/night-out.jpg https://30.pokemon.com/wallpapers/en/night_out_desktop_pikachu_3840x2160.jpg
	```

1. To install and apply the theme, run this command:

	```bash
	omarchy theme install https://github.com/prasetiady/omarchy-pikachu-theme.git
	```

The wallpaper is optional. Without it, Omarchy draws a background from the theme colors. To add the wallpaper later, run step 1, then run `omarchy theme set Pikachu`.

To update the theme, run step 2 again. The wallpaper stays, because it is outside the theme folder.

## Theme contents

- `colors.toml`: the palette. Omarchy generates the colors for the terminal, the bar, the window borders, and other apps from it.
- `chromium.theme`: the Chrome, Chromium, and Brave color.

## Credits

The wallpaper is © 2026 Pokémon and is not in this repository. You download it from the [Pokémon Night Out page](https://30.pokemon.com/en-us/night-out/) for your own use. Pokémon and Pikachu are trademarks of Nintendo, Creatures Inc., and GAME FREAK inc. This theme is a personal project with no affiliation.

## License

The theme files are under the [MIT License](LICENSE). The license does not cover the wallpaper or the Pokémon trademarks.
