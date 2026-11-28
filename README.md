# Fluorescence Cell Counter

A browser-based tool for viewing fluorescence microscopy images, marking cell bodies manually, and exporting channel counts. Images are processed in the browser. [Open the hosted app](https://fluorescence-cell-counter-rgc.chiaki-vv.chatgpt.site).

## Run locally

From this directory, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in a browser. The app uses plain HTML, CSS, and JavaScript with no build step.

## Manual counting workflow

1. Open the images for Channel A and Channel B. For the retinal example, use RBPMS for A and EGFP for B. Choose Original (file colors), Red, Green, Blue, or Magenta independently for each channel. Original displays the decoded RGB or grayscale image with the current brightness and contrast adjustments. The selection updates the on-screen image, marker colors, and PNG exports immediately. Markers use contrasting colors, including red on green, with a dark outline in the viewer and PNG exports. For RGB inputs, each pixel’s intensity is the maximum of its red, green, and blue values. The app overlays images by pixel coordinates. Use pre-registered images of the same dimensions.
2. Inspect each fluorescence channel and use the overlay to compare the same locations. Click individual cell bodies to record markers based on visual assessment. Adjust display zoom, brightness, or contrast to inspect the images.
3. Clicks in Channel A add A markers. With both images loaded at the same size, a click in Channel B also records the cell in A. An available A marker within 4 pixels is reused when present. In the overlay view, clicking an unmarked location adds a shared marker to both channels. Channel assignment follows these controls and does not independently verify fluorescence in either channel.
4. Click an existing marker to select it. Use **Delete selected marker**, the Delete key, or **Undo** to correct a count. Select **Export CSV** to save the two channel totals and their ratio for the field.
5. For each retina, group fields by retinal region: **Peripapillary**, **Midperipheral**, or **Peripheral**. Sum the EGFP-positive and RBPMS-positive cell-body counts separately within each region. Calculate regional transduction efficiency as 100 × regional EGFP count / regional RBPMS count. Use a double-positive numerator only when the observer verified both signals in the same cell bodies.

The CSV contains filenames, counts for each channel, and the B / A percentage. The percentage is blank when either channel is absent or the Channel A count is zero.

## Regional aggregation and summary statistics

Aggregate exported field counts by retina and region. In the retinal dataset, the filename labels `center`, `middle`, and `peri` correspond to Peripapillary, Midperipheral, and Peripheral, respectively. Region assignments follow the recorded sampling locations.

For each region, calculate one efficiency value per retina from the summed counts. Report the mean and sample standard deviation (SD) across these retina-level values. Exclude retinas without observations in the corresponding region and report the number of contributing retinas for each region. For the completed dataset, the sample sizes are 4, 5, and 6 retinas for Peripapillary, Midperipheral, and Peripheral, respectively.

An Overall value for each retina can be calculated from all analyzed fields in that retina. Interpret Overall values with the sampling coverage, since the represented regions and numbers of fields vary between retinas.

## Suggested manuscript wording

> RBPMS-positive and EGFP-positive cell bodies were identified by visual inspection of individual-channel and overlaid fluorescence images of the same retinal fields in the peripapillary, midperipheral, and peripheral regions. Using a custom-developed manual counting tool (see Code availability), each identified cell body was marked on the image, and cell counts were tallied. For each retina, RBPMS-positive and EGFP-positive cell-body counts were summed separately across the analyzed fields within each region. Regional transduction efficiency was estimated by dividing the total number of EGFP-positive cell bodies by the total number of RBPMS-positive cell bodies in the corresponding region and multiplying by 100.

> Regional transduction efficiencies are presented as mean ± SD across retinas. Four, five, and six retinas contributed to the analyses of the peripapillary, midperipheral, and peripheral regions, respectively.

## License

This software is available under the [MIT License](LICENSE). Citation metadata is available in [CITATION.cff](CITATION.cff).
