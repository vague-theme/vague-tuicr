<div align="center">
  <img height="80" alt="icon" src="https://github.com/vague-theme/vague/blob/main/assets/icon.png?raw=true" />
  <h1>Vague for tuicr</h1>
  <img width="1599" height="949" alt="Preview" src="https://github.com/user-attachments/assets/69aa76a7-7e02-4bab-bcff-1fbcc54052e2" />
</div>

## Usage

Clone the repo and copy both theme files into tuicr's themes directory:

```bash
git clone https://github.com/vague-theme/vague-tuicr.git \
  && cd vague-tuicr \
  && mkdir -p ~/.config/tuicr/themes \
  && cp vague.toml vague.tmTheme ~/.config/tuicr/themes/
```

On Linux and macOS the directory is `$XDG_CONFIG_HOME/tuicr/themes/` (default `~/.config/tuicr/themes/`), on Windows it is `%APPDATA%\tuicr\themes\`.

To keep the theme selected across runs, add it to `~/.config/tuicr/config.toml` (`%APPDATA%\tuicr\config.toml` on Windows):

```toml
theme = "vague"
```

For a one-off run use `tuicr --theme vague`. Inside tuicr, `:theme vague` switches for the current session and `:theme` opens the picker.

Keep `vague.tmTheme` next to `vague.toml`: the syntax theme is referenced relative to the TOML file.
