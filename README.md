# Fluorescence Cell Counter

A browser-based tool for viewing fluorescence microscopy images, marking cell bodies manually, and exporting channel counts. Images are processed in the browser. [Open the hosted app](https://fluorescence-cell-counter-rgc.chiaki-vv.chatgpt.site).

## Run locally

From this directory, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in a browser. The app uses plain HTML, CSS, and JavaScript with no build step.

## Features

- Manual annotation of cell bodies in one or two fluorescence images.
- Individual-channel and overlay views with zoom, brightness, and contrast controls.
- Original image colors or selectable red, green, blue, and magenta display colors.
- Marker addition, selection, deletion, and undo.
- PNG export with optional count markers and CSV export of channel counts and the B/A percentage.

## Usage

1. Select an image for Channel A, Channel B, or both. Use registered images of the same dimensions for overlay comparisons.
2. Choose display colors, open the images, and click cell bodies to add markers.
3. Select a marker to delete it or use Undo to correct a count.
4. Export the image as PNG or the counts as CSV.

With matching image dimensions, markers added in Channel B also contribute to Channel A. Overlay clicks add shared markers to both channels. Review channel assignments by visual inspection.

Images are processed locally in the browser. Supported image formats include PNG, JPEG, and 8- or 16-bit TIFF with LZW or no compression. The first TIFF page is used.

## License

This software is available under the [MIT License](LICENSE). Citation metadata is available in [CITATION.cff](CITATION.cff).
