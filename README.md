# Image to font

Turns a picture of an alphabet into an installable OpenType font (.otf), entirely in the browser.

## Use it

Open `index.html` in a browser. There is nothing to build or install, but you need an internet connection the first time, because the page loads [opentype.js](https://github.com/opentypejs/opentype.js) and its interface font from a CDN.

1. Choose, drop or paste an image of your alphabet.
2. Check that each label matches the letter in its box. Select a box to relabel, join, cut or remove it.
3. Adjust smoothing and spacing, and type in the yellow area to test the font.
4. Name the font and download it.

Your image is processed in the browser and isn't uploaded.

## Tips

- Use a flat scan or straight-on photo, with a gap between every letter.
- Dark on light, light on dark, and transparent backgrounds all work.
- For punctuation, type the characters in reading order in the box on the right.

## How it works

1. Evens out shadows, then separates ink from paper with an automatic threshold.
2. Finds connected shapes, follows faint stroke ends, groups shapes into rows, and joins dots to the stem they sit over.
   If letters touch, it reads each row as a chain of pieces and keeps the cuts that best match the expected alphabet, at any letter width.
3. Traces outlines with marching squares, detects corners, and fits Bézier curves.
4. Sets size, baseline and spacing from the letters, then writes the font with opentype.js.

## Limits

- One style per font, in a single color.
- No kerning pairs.
- Touching letters are separated automatically, but where strokes truly overlap the cut is a best guess. Check those boxes.
