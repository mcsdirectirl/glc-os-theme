# Install GLC-OS Night Shift

## 1. Copy the files

Put the theme folder in your vault:

```
<your vault>/.obsidian/themes/GLC-OS Night Shift/
```

It must hold both `theme.css` and `manifest.json`. The folder name and the
`name` in `manifest.json` must stay `GLC-OS Night Shift`.

Put the four snippet files in:

```
<your vault>/.obsidian/snippets/
```

Copy `welcome/00 GLC WELCOME.md` to the top of your vault. The `00 ` prefix
puts it first in the file list.

## 2. Turn it on

1. Open Obsidian and your vault.
2. Go to Settings - Appearance - Themes.
3. Choose **GLC-OS Night Shift**.
4. In Settings - Appearance - CSS snippets, turn on all four:
   `glc-components`, `glc-chrome`, `glc-crt`, `glc-issue-mode`.

If you use the font settings in the theme, set them in Settings - Appearance:

| Setting | Font |
| --- | --- |
| Interface font | Sora |
| Text font | Chakra Petch |
| Monospace font | JetBrains Mono |

Accent colour: `#c7fa5a`.

## 3. Try the parts

- Cards: a list inside a `[!hud]` callout.
- Hero: `<div class="glc-hero">` with a `.glc-kicker` line.
- Stats: `<div class="glc-stat-row">` with `.glc-stat` blocks.
- Cream page: add `cssclasses: glc-issue` to a note.
- Wide page: add `cssclasses: glc-wide`.
- Home page: add `cssclasses: glc-home`. This also hides the inline title.

## Turn parts off

- No scanlines: turn off `glc-crt`.
- No cream skin: turn off `glc-issue-mode`.
- No folder colours: turn off `glc-chrome`.

The theme works without the snippets. The snippets need the theme for the
colour tokens.
