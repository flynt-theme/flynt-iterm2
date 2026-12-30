# Flynt for iTerm2

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [iTerm2](https://iterm2.com).

![Flynt light and dark](assets/screenshot.png)

## Install

Double-click `themes/flynt-dark.itermcolors` or `themes/flynt-light.itermcolors` to import, or use **iTerm2 - Settings - Profiles - Colors - Color Presets - Import**.

Then select **Flynt Dark** or **Flynt Light** from the Color Presets dropdown.

## Building from source

Themes are generated from [`theme.itermcolors.tmpl`](theme.itermcolors.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.itermcolors.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
