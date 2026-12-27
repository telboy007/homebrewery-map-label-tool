# Homebrewery Map Label Picker

A single-file browser tool for placing labels on a map and generating page-relative [Homebrewery](https://homebrewery.naturalcrit.com/) markup (`{{label,...}}`) to paste into your brew.

Images stay in your browser. Nothing is uploaded, and there is no build step or dependency.

![Map preview with numbered labels placed on a trace image](media/map-and-labels.png)
Public domain map used: https://dicegrimorium.com/snowy-fortress-checkpoint-dnd-battle-map/

## Usage

1. Open `map-label-picker.html` in any modern browser.
2. In the **Trace image** panel, load a map with **Choose map or screenshot** (local file) or by pasting an image URL and clicking **Load**.
3. Set the **Page size**: US Letter, A4, A3, A5, US Legal, US Tabloid, or Custom (width/height in mm).
4. Choose **Image placement**:
   - **Full page**: choose a fit mode (e.g. Contain).
   - **Part page (manual)**: drag the image or its corner handles in image-move mode, or type exact left/top/width values. **Centre image** and **Fit to page** reset the position.
5. Set **Map image rotation** (0, 90, 180 or 270 degrees) if the source image needs turning.
6. Switch to **Place labels** and click the page to drop a label. Drag labels to reposition them.
7. Copy the generated markup into your Homebrewery document, and the CSS into a `<style>` block.

## Features

- Click-to-place labels with optional auto-numbering and a configurable next label (up to 5 characters).
- Per-label rotation (0, 90, 180, 270 degrees; default 270).
- Drag labels, or edit the selected label's text, left %, top % and rotation numerically.
- Delete one label, or **Clear all** (resets numbering to 1).
- Live cursor coordinates and crosshair, plus an optional grid (2%, 5% or 10% steps).
- Adjustable output precision (decimal places).
- Editable label CSS with a live preview on the map.
- Copy buttons for all labels, the selected label, the label CSS and the image placement CSS.
- Positions are percentages of the page, not screen pixels, so they stay accurate at any zoom.

## Generated output

Each label is emitted as Homebrewery markup:

```
{{label,rotate270,left:42.5%,top:18.3%
{{letter 1}}
}}
```

The `rotateN` class is omitted when rotation is 0.

![Generated Homebrewery markup and the editable Required CSS panel](media/markdown-and-css.png)

## Required CSS

Expand **Required CSS** in the tool. The textarea is editable, so you can adapt the styling to your own Homebrewery theme. The default defines:

- `.page .label`: a 30px white circle with a 2px black border, absolutely positioned and centred on its coordinates
- `.page .label.rotate90`, `.rotate180`, `.rotate270`: rotation variants
- `.page .letter`: bold 21px text, white with a black text stroke

Keep the positioning and class names compatible with the generated markup.

| Control | What it does |
| --- | --- |
| **Apply CSS to map preview** | Draws the labels on the map using your CSS (on by default, and the setting is remembered). Turn it off to use the built-in style. |
| **Save CSS** | Saves your CSS in this browser (localStorage) so it is restored next time. |
| **Copy CSS** | Copies the current CSS to paste into a `<style>` block in your brew. |
| **Restore default** | Replaces your CSS with the original (asks for confirmation). |
| **Download CSS** | Saves the CSS as `homebrewery-map-labels.css` as a backup. |
| **Import CSS** | Loads a `.css` or `.txt` file into the editor. Click **Save CSS** to keep it. |

A status line shows unsaved changes. If browser storage is unavailable, use **Download CSS** to keep a backup.

### Preview behaviour

The custom CSS is applied as CSS only (never parsed as HTML). Labels stay draggable even with large or rotated styles. If your CSS hides a label or places it off the page, a normal-sized target remains at its stored position.

## Partial-page images

With **Part page (manual)**, expand **Image placement CSS** to copy a `.page img.partialMapImage` rule (absolute position, width %, translate and rotate). Apply it to your image, e.g. `{partialMapImage}`. Rename the class for different placements.

## Notes

- The image URL option requires the remote server to allow the image to be loaded.
- Positions assume Homebrewery's `.page` element is the positioning context.
