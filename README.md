# Kanji Workspaces

[Omarchy](https://omarchy.org) bar workspaces as Japanese numerals: 一 二 三 四 五 六 七 八 九 十.

![Kanji Workspaces](preview.png)

All ten workspaces are always listed. The active one is drawn in the theme's
accent color, and empty ones are dimmed. It needs a font with Japanese
characters, such as Noto Sans CJK.

## Install

```bash
omarchy plugin add https://github.com/D4RK0N3dev/omarchy-kanji-workspaces.git --enable
omarchy plugin disable omarchy.workspaces
```

The second command hides the stock workspaces so you don't see both.

## Remove

```bash
omarchy plugin enable omarchy.workspaces
omarchy plugin remove d4rk0n3.workspaces
```

Goes well with the [Murasaki theme](https://github.com/D4RK0N3dev/omarchy-murasaki-theme).

## License

[MIT](LICENSE). Based on Omarchy's own workspaces widget.
