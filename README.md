# Quaternion Color theme (Zed)

A Zed port of the [Quaternion](https://github.com/AaronKutch/quaternion_theme) VSCode theme.
Designed with the Rust programming language in mind, but should work with many other languages.

## Installing

This is a Zed extension. To use it locally:

1. Open Zed.
2. Open the command palette and run `zed: install dev extension`.
3. Select this `zed_quaternion_theme` directory.
4. Open the theme selector (`theme selector: toggle`) and pick **Quaternion**.

## Recommended settings

Zed handles bracket-pair colorization, rulers, and whitespace rendering through
`settings.json` (open with `zed: open settings`). The bracket colors below mirror the
VSCode theme's pool:

```jsonc
{
  "theme": "Quaternion",
  "buffer_font_family": "Input Mono",
  "buffer_font_size": 14,
  "cursor_blink": true,
  "wrap_guides": [100],
  "show_wrap_guides": true,
  "soft_wrap": "bounded",
  "preferred_line_length": 100,
  "show_whitespaces": "trailing"
}
```

## Color palette (CIELAB)

```text
#RRGGBB CIELAB(L, A, B) color: use
#171717 (7.74, 0, 0)   eigengrau: background
#777777 (50, 0, 0)     gray: comments
#a0a0a0 (66, 0, 0)     gray-white: variables
#00b2ff (66, 0, -128)  blue: keywords
#00cb9d (66, -128, 0)  cyan: types, strings
#2ab90f (66, -64, 64)  green: constants, string punctuation
#c49d00 (66, 0, 128)   yellow: punctuation
#ff8080 (68, 48, 23)   peach: functions
#ff2adc (66, 96, -32)  magenta: other
#a35bff (66, 96, -128) purple: other
```
