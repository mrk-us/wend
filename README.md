# Wend

Wend is a variable sans serif with curved arms and legs on K and R, a sweeping curved tail on Q, and a longer, rounder tail on y.

There are two families. They share every letter except five:

- Wend is the plain family.
- Wend Tail adds sculpted tails and ears to a, d, g, q, and u.

Each family is a variable font with weights from 100 (Thin) to 900 (Black), upright and italic. Wend includes 2,958 upright glyphs and 2,922 italic glyphs, covering Latin, Greek, and Cyrillic.

## Files

- `fonts/variable`: four variable TTF files for desktop installation.
- `fonts/web`: four variable WOFF2 files and `wend.css` for websites.
- `dist/Wend-1.0.zip`: packaged release archive.
- `OFL.txt`: license.

## Install

Open the four files in `fonts/variable` and choose Install. On macOS, Font Book opens them. The families appear as "Wend Variable" and "Wend Tail Variable".

## Use on a website

Copy `fonts/web` to your site, then:

```html
<link rel="stylesheet" href="fonts/web/wend.css">
```

```css
body {
  font-family: "Wend", system-ui, sans-serif;
}
```

## Options

- U-shaped y: enable OpenType feature `cv15`, or add the class `wend-round-y` on the web.
- OpenType features include tabular numbers (`tnum`), slashed zero (`zero`), open digits (`ss01`), single-story a (`cv11`), and contextual arrows (`calt`).

Wend is drawn at display proportions, suited to headlines and interface text. For long passages at small sizes, add a little letter spacing.

## Licence

Built upon Inter. Licensed under the SIL Open Font License 1.1, in `OFL.txt`. You may use, embed, change, and share the fonts, including in commercial work. You may not sell the font files on their own, and a changed version needs a new name.
