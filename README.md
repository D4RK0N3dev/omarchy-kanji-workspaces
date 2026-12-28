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

## Hiragana or katakana

To read the active number in hiragana (いち, に, さん) or katakana (イチ, ニ, サン)
instead of kanji, set `script`:

```bash
omarchy bar set d4rk0n3.workspaces script hiragana
```

It takes `kanji` (the default), `hiragana` or `katakana`. `kana` works too and
means hiragana here. The other workspaces show as digits, to save space.

![Hiragana workspaces](assets/hiragana.png)

## Remove

```bash
omarchy plugin enable omarchy.workspaces
omarchy plugin remove d4rk0n3.workspaces
```

## Goes well with

- [Murasaki](https://github.com/D4RK0N3dev/omarchy-murasaki-theme): the dark violet theme this was made for
- [Kotoba](https://github.com/D4RK0N3dev/omarchy-kotoba): a Japanese word of the day in the bar

## License

[MIT](LICENSE). Based on Omarchy's own workspaces widget.
