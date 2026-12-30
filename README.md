# Homebrewery Map Label Picker

**[Open the Homebrewery Map Label Picker](https://telboy007.github.io/homebrewery-map-label-tool/)**

A free-standing, single-file browser tool for placing labels on maps, illustrations and screenshots and generating page-relative [Homebrewery](https://homebrewery.naturalcrit.com/) markup (`{{label,...}}`) to paste into your brew.

Use it for full-page maps or images that occupy only part of a Homebrewery page. Bring your own trace image; the tool starts with a blank page and does not bundle a sample map.

Local image files are processed in your browser and are not uploaded to a server by the tool. There is no account, build step or external JavaScript dependency.

![Map preview with numbered labels placed on a trace image](media/map-and-labels.png)

Example map shown in the documentation: [Snowy Fortress Checkpoint — Dice Grimorium](https://dicegrimorium.com/snowy-fortress-checkpoint-dnd-battle-map/).

## Getting started

1. Open the [live tool on GitHub Pages](https://telboy007.github.io/homebrewery-map-label-tool/). Alternatively, download [`index.html`](index.html) and open it in a modern browser.
2. In **Trace image**, choose a local map or screenshot using **Choose map or screenshot**, or enter a direct image URL and click **Load**. For the most accurate alignment, use a screenshot of just the rendered Homebrewery page.
3. Match your brew's **Page size** and **Orientation**. US Letter, A4, A3, A5, US Legal, US Tabloid, custom dimensions (mm), and **Trace image ratio** are supported. The named paper sizes offer portrait and landscape orientations.
4. Choose **Image placement**:
   - **Full page**: select **Contain** (show the whole image), **Contain (no upscale)** (also limits enlargement), or **Cover** (fill the page, cropping as needed).
   - **Part page (manual)**: use **Move / resize image** to drag and resize the image, or enter its position and width numerically. See [Partial-page images](#partial-page-images).
5. Set **Map image rotation** if the source image needs turning (0°, 90°, 180° or 270°). This is independent of the label rotation.
6. Switch to **Place labels**, choose your next label and its rotation, then click the page. Drag existing labels to reposition them.
7. Click **Copy all labels** or **Copy selected** and paste the generated markup into your brew. Expand **Required CSS**, then use **Copy CSS** to copy the matching styles into your Homebrewery Style editor or an appropriate `<style>` block.

## Features

- Click-to-place labels with optional numeric auto-increment and configurable label text (up to five characters).
- Individual label rotation (0°, 90°, 180° or 270°; default 270°).
- Drag labels or edit a selected label's text, left %, top % and rotation.
- Delete individual labels, or **Clear all** to remove every label and reset the next label to 1.
- Live cursor coordinates and crosshair, optional grid spacing (2%, 5% or 10%) and adjustable zoom.
- Fixed-position editing-mode buttons that remain stable as the cursor coordinates change.
- Adjustable output precision (0, 1 or 2 decimal places).
- Editable label CSS with a live, isolated preview on the map.
- Save, import, download, restore and copy custom label CSS.
- Generated image-placement CSS for partial-page images.
- Page-relative percentage coordinates, independent of the preview zoom or scroll position.

## Generated output

Each label is emitted as Homebrewery markup:

```
{{label,rotate270,left:42.5%,top:18.3%
{{letter 1}}
}}
```

The `rotateN` class is omitted when rotation is 0°. The coordinates are percentages of the entire Homebrewery page, not percentages of the trace image. With the default CSS, the marker is centred on that point.

![Generated Homebrewery markup and the editable Required CSS panel](media/markdown-and-css.png)

## Required CSS

Expand **Required CSS** to edit the styles used for the preview and exported markup. The default defines:

- `.page .label`: a 30px white circle with a 2px black border, positioned absolutely and centred at its coordinates.
- `.page .label.rotate90`, `.page .label.rotate180` and `.page .label.rotate270`: rotation variants that preserve centring.
- `.page .letter`: bold 21px text, white with a black text stroke.

The `.label` class is intentionally generic: you can create circles, rectangles, squares or other shapes, and change their size, colours, borders and text. Keep the class names, positioning and centring/rotation rules compatible with the generated markup.

| Control | What it does |
| --- | --- |
| **Apply CSS to map preview** | Displays labels using the CSS in the editor, including unsaved changes. On by default; the setting is remembered where browser storage is available. Turn it off to use the built-in marker style. |
| **Save CSS** | Saves your CSS in this browser using localStorage so it can be restored next time. |
| **Copy CSS** | Copies the current CSS for use in your brew. |
| **Restore default** | Restores and saves the original CSS, asking for confirmation if the editor has been changed. |
| **Download CSS** | Downloads a backup named `homebrewery-map-labels.css`. |
| **Import CSS** | Loads a `.css` or `.txt` file into the editor. Click **Save CSS** to retain it. |

Older stylesheets using only the legacy `.circle` class are migrated to the generic `.label` class when loaded, imported, saved or exported. Stylesheets already using `.label` are preserved to allow backwards-compatible aliases.

### Preview behaviour

The preview applies your CSS in an isolated layer, scaled to the selected page dimensions. The picker manages label positions and keeps its own controls separate from your styling. Labels remain draggable even when customised or rotated. If a style makes a label difficult to select, turn off **Apply CSS to map preview** to recover the built-in marker.

The preview is a lightweight approximation of Homebrewery, not a complete renderer of the brew's theme. Verify the final result in Homebrewery.

## Partial-page images

1. Choose your brew's page size and orientation, load the trace and set its rotation.
2. Select **Part page (manual)** or click **Move / resize image**.
3. Drag the image to position it, and use its corner handles to resize it proportionally. Alternatively, enter **Image left (%)**, **Image top (%)** and **Visible width (%)**. The visible height is calculated automatically. **Centre image** centres it without resizing; **Fit to page** fits it proportionally within the page.
4. Expand **Image placement CSS** and click **Copy image CSS**. Paste the CSS into your brew and apply the generated class to the image:

   ```
   ![Map](YOUR_IMAGE_URL){partialMapImage}
   ```

   The rule sets absolute positioning, percentage width, centring and rotation. Use it instead of a separate full-page image class. Rename the CSS class and its image attribute together if you need different placements on different pages.
5. Switch back to **Place labels** and place your markers.

Labels are anchored to the page, not the image. Moving or resizing the trace does not move existing labels. Position the image before adding labels for best results.

## Storage and privacy

- Local trace images, placed labels and page/image settings are held for the current session. Copy your markup and image CSS before refreshing or closing the page.
- Only saved label CSS and the CSS preview preference are persisted by the tool. Saved CSS is specific to the browser and site; it does not automatically transfer to another device, browser or local HTML copy.
- Download a CSS backup before switching between local and hosted versions. Import it into the other copy and click **Save CSS**.
- A remote image URL is loaded directly by your browser from its host. Use a direct HTTPS image URL or a local file if the remote image cannot be loaded.

## Hosting and updates

The live tool is hosted on [GitHub Pages](https://telboy007.github.io/homebrewery-map-label-tool/). The application entry point is `index.html`; updates to `main` trigger the GitHub Actions Pages deployment.

If a recently published change does not appear, check the [deployment status](https://github.com/telboy007/homebrewery-map-label-tool/actions/workflows/static.yml) and hard-refresh your browser (Cmd+Shift+R on Mac or Ctrl+Shift+R on Windows/Linux).

## Feedback

Report bugs or suggest improvements in [GitHub Issues](https://github.com/telboy007/homebrewery-map-label-tool/issues).
