# Pikachu theme for Omarchy

A dark navy [Omarchy](https://omarchy.org) theme with a Pikachu-yellow accent, made for the "Pokémon Night Out" Pikachu wallpaper.

## Install the theme

To install the theme with its wallpaper, do these steps in order:

1. To download the wallpaper, run this command:

	```bash
	curl -fL --create-dirs -o ~/.config/omarchy/backgrounds/pikachu/night-out.jpg https://30.pokemon.com/wallpapers/en/night_out_desktop_pikachu_3840x2160.jpg
	```

	The command saves the 3840x2160 Pikachu desktop wallpaper from the [Pokémon Night Out page](https://30.pokemon.com/en-us/night-out/) to `~/.config/omarchy/backgrounds/pikachu/`. Omarchy reads the wallpapers for the Pikachu theme from this folder.

1. To install and apply the theme, run this command:

	```bash
	omarchy theme install https://github.com/prasetiady/omarchy-pikachu-theme.git
	```

	Omarchy clones the repository to `~/.config/omarchy/themes/pikachu` and applies the theme as Pikachu, with the wallpaper.

## Add the wallpaper later

The wallpaper is optional. If you skip step 1, the theme still works. Omarchy then draws a background from the theme colors, with the Omarchy logo in the accent yellow on the navy background.

To add the wallpaper after you install the theme, do these steps:

1. Run the download command from step 1.
1. To apply the theme again with the wallpaper, run `omarchy theme set Pikachu`.

## Update the theme

To get the latest version from the repository, run the install command from step 2 again. The command replaces `~/.config/omarchy/themes/pikachu` with a new clone and applies the theme again.

The wallpaper stays after an update. It is in `~/.config/omarchy/backgrounds/pikachu/`, outside the theme folder.

The install command deletes the installed copy before it clones the repository. If the clone fails, no copy stays installed. Run the command again when your network connection works.

## Theme contents

The repository root is the theme folder. It holds these files:

- `colors.toml`: the palette. Omarchy generates the colors for the terminal, the bar, Hyprland window borders, btop, Neovim, VS Code, and other apps from this file.
- `chromium.theme`: the Chrome, Chromium, and Brave theme color, written as `r,g,b`. The value `28,35,52` is `#1c2334`, the background navy `#131c33` with 4% of the accent yellow `#f2cf55` mixed in. Omarchy writes this color to the browser managed policy, which can ask for your `sudo` password.

The theme has no `backgrounds` folder. Omarchy gets the wallpaper from `~/.config/omarchy/backgrounds/pikachu/`.

The palette is soft on purpose, for long reading sessions. The background is navy `#131c33`, and the text is off-white `#d5dbea` at 12.2:1 contrast. Each pastel terminal color has at least 6.8:1 contrast on the background. The active window border uses the Pikachu-yellow accent `#f2cf55`.

## Credits

The wallpaper is © 2026 Pokémon. Pokémon and Pikachu are trademarks of Nintendo, Creatures Inc., and GAME FREAK inc. The Pikachu theme is a personal project and has no affiliation with these companies.

The repository does not include the wallpaper. You download it from the [Pokémon Night Out page](https://30.pokemon.com/en-us/night-out/) for your own use.
