# Pixel Embroidery

Desktop editor for pixel embroidery (vyshyvanka) patterns, written in Java with Swing. You draw an ornament on a grid, pick colors, mirror the pattern while drawing and save the result as PNG.

Made as the summer practice project in the 1st year at Kyiv-Mohyla Academy (NaUKMA), 2026.

<p align="center">
  <img src="docs/main-window.png" alt="Main window with an ornament" width="48%">
  <img src="docs/mirror-fully.png" alt="Pattern drawn in full mirror mode" width="48%">
</p>

## Features

- **Custom grid size.** On start the app asks for rows × columns, 45×45 by default. Wrong input falls back to the default.
- **Drawing on the grid.** Click a cell or drag the mouse to paint with the current color.
- **Mirror modes.** Horizontal, vertical or full mirror, applied live while you draw.
- **Color picker.** A color wheel plus a palette of ready colors. The color is read straight from the wheel pixel.
- **Recent colors.** The left toolbar keeps the last used colors without duplicates, so you don't open the picker every time.
- **PNG import and export.** Save the pattern as PNG or open an image from disk. Images of any size are centered on the grid. A sample pattern loads on start.
- **Safe clear.** The Clear button asks for confirmation first.

<p align="center">
  <img src="docs/color-picker.png" alt="Color picker dialog" width="260">
</p>

## Download

Windows build is in [Releases](https://github.com/KyrRt1n/PixelEmbroidery_Voloschenko/releases/latest): download the zip, unpack it and run `Pixel Embroidery.exe`. Java is bundled, nothing else to install.

## Run from source

Requires a JDK (any recent version). Run from the repository root, because images are loaded from `src/`:

```bash
javac -d out src/*.java
java -cp out Main
```

Or open the folder in IntelliJ IDEA and run `Main`.

## How it's built

| Class | Role |
|---|---|
| `EmbroideryGrid` | Data model: a `Color[][]` grid with `setCell`, `getCellColor`, clear, `exportToImg()` to `BufferedImage` and `importFromImg()` that centers an image and stays within bounds. |
| `GridPanel` | Draws the cells and handles mouse clicks and drags, converts pixel coordinates to cells and applies the selected mirror mode. |
| `ColorPicker` | `JDialog` with the color wheel and a palette of preset colors. |
| `Main` | Main window: top toolbar (color, mirror toggles, clear, import, export) and the left toolbar with recent colors. |

## Problems solved

- **Images of a different size.** Importing an image bigger or smaller than the grid used to shift the pattern into a corner or crash with `IndexOutOfBounds`. Now `importFromImg()` centers the image and checks the bounds.
- **Switching colors took too long.** Opening the picker for a color you just used was annoying, so there is a recent-colors list: a new color goes to the top, an existing one is not duplicated.
- **Losing work by accident.** Clear used to wipe the grid instantly. Now it shows a Yes/No confirmation.

## Stack

Java, Swing, `BufferedImage` and `ImageIO`.
