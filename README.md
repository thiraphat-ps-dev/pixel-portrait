# Pixel Portrait

Turn a photo into a pixel-art avatar. Crop it, choose a grid and a palette, dither, then fix the pixels that matter by hand. The photo never leaves your browser.

**Live:** https://thiraphat-ps-dev.github.io/pixel-portrait/

One HTML file. No build step, no dependencies, no network requests.

## How it works

1. **Load a photo.** Choose a file, drop one on the page, or paste from the clipboard. Large photos are shrunk to 1024 px first.
2. **Crop.** Drag the photo to move the square and zoom with the slider or the wheel. A face that fills the square keeps more detail than a whole upper body.
3. **Pixels.** Pick a grid from 16 × 16 to 64 × 64 and a palette:
   - **From the photo**: 2 to 24 colors chosen by k-means clustering in Oklab
   - **Night city**: the colors of [commit-city](https://github.com/thiraphat-ps-dev/commit-city), for a matching profile
   - **Warm 8**, **Green 4**, **Grey 4** and **Black and white**
4. **Dither** (optional): ordered 4 × 4 Bayer or error diffusion, with an amount.
5. **Adjust** brightness, contrast, saturation and sharpening.
6. **Touch up.** Pencil, fill and picker, with undo and redo. Hand edits are kept when you change the palette, the dither or the adjustments. They are cleared when you change the grid size.
7. **Export** a PNG at 256, 512 or 1024 px, or an SVG with one rectangle per horizontal run of color.

Keyboard: `P` pencil, `F` fill, `I` picker, `G` grid, `Ctrl/Cmd+Z` undo, `Ctrl/Cmd+Shift+Z` redo.

## Details

- Each cell is the **area average** of every photo pixel under it, computed in linear light. A cell half black and half white comes out `#bcbcbc`, not `#808080`, which is what the eye sees from a distance.
- Colors are matched to the palette by distance in **Oklab**, so the nearest color is the nearest to the eye rather than the nearest in RGB.
- **Sharpen** is an unsharp mask on lightness at grid resolution. Eyes, eyebrows and glasses frames are thin and dark, and averaging washes them out at 32 × 32; sharpening pulls them back. It does not invent detail that is not there, so expect to redraw the eyes by hand at small sizes.
- Transparent areas of a PNG stay transparent, and so does any part of the crop outside the photo.

## Limits

- Small grids lose fine features. That is the nature of 32 × 32, and the reason the pixel editor exists.
- Fixed palettes with no skin-like tones, such as Night city, render faces in stylised colors.
- The PNG is exact only when the export size is a multiple of the grid. Otherwise each cell is rounded to whole pixels, so a 48 × 48 grid exported at 512 px gives a 528 px image.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. The photo is decoded and processed in the tab, and nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4185
```

## License

MIT
