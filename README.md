# VariableStarsObserver: complete guide

*December 13, 2026*

VariableStarsObserver (VSO) is a PixInsight module that measures the magnitude of variable stars in an image and prepares the report to submit to the AAVSO. This guide covers version 5.9.0, from a first image to a multi-filter series transformed to the standard system.

## At a glance

VSO compares the light of the variable star with that of stars of known magnitude in the same image. It finds these stars itself in the catalogs of the AAVSO, the American Association of Variable Star Observers.

| Need | What VSO does |
| --- | --- |
| A single image | Identifies the stars, measures the variable, proposes a comparison star and a check star |
| A series of images | Measures each image with the same stars, computes statistics and groups the measurements |
| A graph | Plots the light curve of the series, with error bars and the check star |
| A measurement closer to the standard system | Transforms magnitudes with your coefficients, and can compute those coefficients |
| A submission to the AAVSO | Writes the report in AAVSO Extended format |

### What you need to get started

- PixInsight 1.9.6 or later.
- The update repository to add in PixInsight: `https://pixinsight.deepskyforge.com/update/variablestarsobserver/`
- A calibrated image with the observation time in its header (`DATE-OBS`).
- An astrometric solution. If it is missing, VSO offers to run ImageSolver for a single image.
- An Internet connection for the first analysis of a field.
- An AAVSO observer code, only for the report.

## Analyzing an image

A full analysis starts with a single button; VSO then picks default stars, which you can change.

1. Open the image in PixInsight.
2. Start VSO: menu **PROCESS > ImageInspection > VariableStarsObserver**.
3. Check the selected image in the **View** list.
4. If needed, adjust **Limit mag.** (limiting magnitude of the stars searched, 12 by default) and **Field of view (%)** (share of the image diagonal explored, 70% by default).
5. Click the play button ▶ in the **Variable Stars Observer** section.
6. Check the three stars selected in **Variable**, **Compare** and **Check**.
7. Read the magnitude in the table, then export the report with **Export**.

### What VSO does during the analysis

1. It checks the astrometric solution, and offers ImageSolver if it is missing.
2. It queries the VSX catalog for variable stars and the VSP service for comparison stars.
3. It detects each star in the image, near its catalog position.
4. It fits a shape model (PSF) to each star, checks its position and saturation, then measures its flux.
5. It picks the variable closest to the center, then comparison and check stars of similar magnitude.
6. It computes the magnitude of the variable and its error.

The magnitude comes from this formula, where F is the measured flux and Mc the catalog magnitude of the comparison star:

$$
M_v = M_c - 2.5 \log_{10}\left(\frac{F_v}{F_c}\right)
$$

### Section buttons

| Button | Effect |
| --- | --- |
| ▶ | Full analysis: variables and comparison stars |
| Yellow star | Searches for variable stars only |
| Green star | Searches for comparison stars only |
| Delete | Clears the stars of the selected image and those loaded from an icon |
| Transformation | Opens the transformation coefficients |
| Track View (bottom bar) | The selected image follows the active PixInsight window |

For a field wider than 180 arcminutes, the limiting magnitude is reset to 12: the VSP service refuses a fainter limit.

## Reading and checking the result

The table gives the measurement; the star list and the circles on the image show whether it is reliable.

### The measurement table

It has one column for the variable, one for the comparison star and one for the check star.

| Row | Content |
| --- | --- |
| Magnitude | Estimated for the variable, catalog value for the other two |
| Error | Estimated for the variable, catalog value for the other two |
| SNR | Measured signal-to-noise ratio |
| Inst. mag. | Instrumental magnitude: -2.5 log10(flux / exposure time) |
| B-V index | Catalog color index |

In parentheses, the check star magnitude is followed by its **difference from the measured value**. A difference close to zero is the best sign of a correct measurement.

On the right are the AAVSO chart used, the field center, the observation time, the filter, the field of view and the airmass. The word "computed" marks an airmass calculated by VSO.

### Star colors

| Color | Meaning |
| --- | --- |
| Yellow | Variable star |
| Green | Comparison star |
| Purple | Custom variable |
| Blue | Custom constant |
| Red | Unusable star: saturated, no PSF fit, misplaced or not measurable |
| Gray | Star detected but not identified |
| Black | Catalog star not found in the image |

Each fitted star has three circles: the measurement aperture, then the inner and outer edges of the sky background annulus.

### Stars not found

They are at the end of the list, with a black star and the reason. They have no circle on the image and are not used in any calculation. With the **Center** button active, clicking their row centers the image on their catalog position. Common causes: star too faint, merged with a neighbor, or inaccurate catalog coordinates.

### List buttons

| Button | Effect |
| --- | --- |
| Filter | Shows all stars, only those used, or only the others; only the display changes |
| Delete | Removes the selected stars and recomputes |
| Previous / Next | Moves to the previous or next star |
| Center | Centers and zooms the image on the current star; stays active while pressed |
| Sort | Sorts by magnitude, SNR, B-V, type or PSF parameter |
| Expand / Collapse | Expands or collapses the details of each star |
| Information | Shows the AAVSO data of the selected stars |
| Import / Export | Reads a `.vsox` catalog, or exports the raw data |

### On the image

- **Hover:** name, type, AUID, magnitude, error, SNR and reason for a rejection.
- **Click on a star in the list:** selects it. Shift adds it to the selection.
- **Click on another star:** creates a custom star.
- **Double-click:** edits the star.
- **Rectangle drawn with the mouse:** selects the stars inside it.

## Choosing your stars

The measurement relies on three roles, chosen in the **Variable**, **Compare** and **Check** lists.

| Role | What it is for | How to choose it well |
| --- | --- | --- |
| Variable | The star to measure | The target of the observation |
| Comparison | Provides the magnitude reference | Magnitude and color close to the variable, not saturated |
| Check | Verifies the comparison, without entering the calculation | Known and stable magnitude, different from the comparison |

When you change the variable, VSO proposes a new comparison and a new check star. Stars shown in red are not proposed.

### The ensemble star

An ensemble star replaces the single comparison with the average of several stars. The result depends less on the defects of any one star.

- **(ALL-STARS)** is created automatically with all comparison stars except the check star.
- **The add button**, to the right of **Compare**, creates an ensemble with the stars you tick. Its name is at most 9 characters long.
- **Double-clicking** an ensemble lets you edit it.
- **All its members must be measured.** Otherwise the ensemble turns red with the reason and cannot be used.

The magnitude, error and SNR of the ensemble are the averages of its members; its flux is their geometric mean.

### The Suggestion button

In the ensemble star window, **Suggestion** prepares an ensemble named TOP-STARS and a check star. Nothing is applied until you confirm.

- **Rejected stars:** saturated, no PSF fit, misplaced, abnormal width, too close to a neighbor (3 FWHM) or SNR below 50.
- **Stars kept:** within 1 magnitude of the variable (1.5 if fewer than four remain), with a consistent zero point.
- **Size:** at most 8 stars, balanced between brighter and fainter.
- **Fewer than 3 valid stars:** VSO proposes a single comparison.

Keep the same ensemble for a whole series: changing it from one image to the next creates false jumps in the light curve.

### Custom stars

Clicking an unidentified star lets you add it as a **variable** or a **constant**.

- **Name:** `Custom_1`, `Custom_2`… by default; unaccented letters, digits and underscore only.
- **Constant:** its magnitude in the filter band is required; V, B and the errors are optional.
- **Use:** a custom constant can serve as comparison, check star or ensemble member.

VSO checks the star as soon as you click. If it is not suitable, a message gives the reason without opening the window:

- no star within the search radius;
- star already identified;
- star too close to the edge;
- no PSF fit, no signal above the sky or not enough sky pixels;
- SNR below 5.

### Editing a catalog star

A double-click opens the **Edit star** window, filled with the star's values. After **OK**, it becomes a custom star, keeps its AUID, and the image is analyzed again without a new query.

## Filters and color images

The filter tells in which band the magnitude is measured and reported. VSO reads it from the image for a monochrome camera, and measures all three channels of a color image.

### Monochrome image: the Auto filter

With **Auto** (the default), VSO reads the `Instrument:Filter:Name` property, otherwise the `FILTER` keyword.

- It recognizes AAVSO codes (V, B, Rc, Ic…) and Johnson, Bessel and Cousins names.
- R and I without further detail become Rc and Ic.
- A channel extracted from an RGB image in batch is recognized as TR, TG or TB.
- If the filter is unknown, VSO asks you for its band. Your answer is kept until the process is reset.

You can also force a filter in the list. The image already analyzed is then measured again with the same stars.

### Color image: three channels

An image from a DSLR or a color camera must be debayered. VSO analyzes it in green, then measures red and blue with the same stars, the same PSF model and the same radii.

| Channel | AAVSO code | Catalog reference band |
| --- | --- | --- |
| Green | TG | V |
| Blue | TB | B |
| Red | TR | Rc |

- The **Filter** list chooses the channel displayed, without a new analysis.
- A comparison star unusable in one channel is rejected in all three. The console gives the reason.
- A deleted star is deleted in all three channels.
- The report contains one line per channel, with the same group.

## How VSO measures a star

VSO fits a shape model to find the position and width of the star, then measures its flux in a circle. The default settings suit most images.

### Measurement settings

| Setting | Section | Default | Role |
| --- | --- | --- | --- |
| Search radius | Star Detection | 5 px | Maximum distance between the starting position and the star |
| Saturation | Star Detection | 0.8 | Level, between 0 and 1, above which a star is saturated |
| PSF model | PSF Model and Aperture | Auto | Shape model shared by all stars in the image |
| Aperture | PSF Model and Aperture | 3.5 × FWHM | Diameter of the measurement circle |
| Annulus inner | PSF Model and Aperture | 7 × FWHM | Inner diameter of the sky annulus |
| Annulus outer | PSF Model and Aperture | 10.5 × FWHM | Outer diameter of the sky annulus |
| Camera gain | Preferences | 0 | Gain in e-/ADU; 0 uses the `EGAIN` keyword |
| Camera bits | Preferences | 16 | Camera resolution: 12, 14 or 16 bits |

The **Star Detection** section also contains **Background threshold**, the detection threshold expressed in multiples of the sky noise, and **Automatic aperture**, which adapts the fitting area to each star.

### Detection and position

- VSO starts from the catalog position and climbs to the nearest light maximum. A faint star thus stays distinct from a bright neighbor.
- After the fits, VSO removes the median offset of the field. A star still more than half a FWHM away (0.5 px minimum) is rejected.
- The **Draw catalog position** option draws a cross at the catalog position to show this offset.

### PSF model

In **Auto** mode, VSO fits the bright stars with a free Moffat function, then keeps the closest fixed model: Moffat 10, 8, 6, 4, 2.5 or 1.5. With fewer than 5 matching stars, it uses Moffat 2.5. Images in a series keep the model of the reference image.

### Aperture photometry

- The FWHM used is the median of the valid stars: **all stars in an image have the same radii**.
- The sky background is the median of the annulus, excluding pixels of neighboring stars and outliers.
- The flux is the sum of the pixels in the circle minus the sky background. Edge pixels count for the part inside the circle.
- The SNR follows the CCD equation. Without a known gain, photon noise is not counted.
- For a stacked image (`NCOMBINE`), the gain is multiplied by the number of exposures. VSO assumes an average, not a sum.

### Magnitude error

It combines the noise of the variable, 2.5 log10(1 + 1/SNR), with the uncertainty of the reference:

- **single comparison:** its own noise and its catalog error;
- **ensemble star:** the scatter of the magnitudes obtained with each of its members.

The catalog error often dominates: a comparison known to 0.07 mag limits the measurement to that precision, even with a high SNR.

## Processing a series of images

Batch processing measures every image in a folder with the stars chosen on a reference image.

1. Gather the images in a single folder. They must be calibrated, **debayered if in color, and plate-solved**.
2. Open and analyze a reference image, then choose the variable, comparison and check star.
3. In the **Batch Files** section, check the folder.
4. Set **Images per bin** if you want to average several images.
5. Click ▶ in this section.
6. Check the statistics, the light curve and the failed images.
7. Export with **Export Batch Report**.

VSO reads the files with the same extension as the reference, in natural name order (`img_2` before `img_10`). It reads them directly, without opening a window, and never modifies them.

### The displayed result

The table gives the mean, minimum, maximum and standard deviation of the magnitude, error, SNR, check star and airmass. With several filters, the section's **Filter** list chooses the filter displayed.

A high standard deviation on the **Check** row points to a measurement problem, such as a passing cloud, rather than a change in the star.

### Several filters in the same series

With the **Auto** filter, each monochrome image is measured in the band of its own filter. With another filter, all images are measured in the band of the reference. A color series gives three measurements per image: TB, TG and TR.

At the end, VSO balances the filters: each keeps as many images as the filter with the fewest, choosing those closest in time. The others are excluded from the report, but remain in the raw data export.

### Averaging images

**Images per bin** sets the number of consecutive images of the same filter combined into one report line.

| Value | Effect |
| --- | --- |
| 1 (default) | One line per image |
| 3, for example | 7 images give lines of 3, 3 and 1 images |
| All | A single line per filter |

The error of an averaged line is the larger of two values: the standard error of the mean, or the mean error of the images.

With several filters, lines of the same rank form a group, the `GROUP` field of the report. This group is what makes transformation possible.

**Lines B1 and V1 form group 1, transformed together**

```mermaid
flowchart TB
  subgraph G1["Group 1"]
    B1["Line B1 — mean of 3 images"]
    V1["Line V1 — mean of 3 images"]
  end
  subgraph G2["Group 2"]
    B2["Line B2 — mean of 3 images"]
    V2["Line V2 — mean of 3 images"]
  end
  G1 --> T1["Transformation with B-V"]
  G2 --> T2["Transformation with B-V"]
```

*Example: 6 B images and 6 V images, with 3 images per line*

### Failed images

A failed image does not stop the series. Possible causes:

- no astrometric solution: VSO never runs ImageSolver during a series;
- variable or comparison star missing, saturated or not measurable;
- comparison with no magnitude in the image's band;
- ensemble star member not measured;
- image excluded to balance the filters.

The console details each case.

## Light curve

After a series, the graph button in the **Batch Files** section opens the **Batch Light Curve** window: the magnitude of each image over time, with one color per filter and error bars.

| Option | What it shows |
| --- | --- |
| Report lines | The averaged report lines, as larger squares; transformed magnitudes if transformation was applied |
| Rejected images | Images excluded by filter balancing, as crosses |
| Check star | A second graph: measured minus catalog magnitude of the check star |
| Filter | The filter to display, if the series has several |

- Images whose measurement failed are only counted in the title.
- Images without an observation time are not plotted.
- **Export** saves the graph as PDF (A4 landscape), PNG or SVG, depending on the extension chosen.

To judge a variation, look first at the check star graph. If it is flat and the variable changes, the variation is credible.

## Transforming to the standard system

Each telescope, filter and camera combination sees colors slightly differently. Transformation corrects this effect, making your measurements comparable with those of other observers.

### What you need

- Measurements in **at least two filters**: a multi-filter series, or a color image.
- The coefficients of your equipment, imported or computed by VSO.
- The same comparison star in both filters, with its catalog magnitudes in both bands.

### Enabling it

1. Click the **Transformation** button, found in the **Variable Stars Observer** and **Batch Files** sections.
2. Enter the coefficients, import an INI file with **Import**, or compute them with **Compute**.
3. Tick **Enable transformation**, then confirm.
4. Run the series again. For a color image already analyzed, the display updates immediately.

| Mark on the button | Meaning |
| --- | --- |
| None | Transformation disabled |
| Green tick | Applicable to all filters |
| Warning | At least one filter has no coefficient or associated band |
| Dash | Not applicable: a single filter |

The button's tooltip gives the reason.

### What is transformed

| Filters in the series | Color index used | Reported band |
| --- | --- | --- |
| B, V, Rc, Ic | The first available among B-V, V-Rc, V-Ic and Rc-Ic | Unchanged |
| TB, TG, TR (color) | B-V, from the TB and TG lines | B, V, Rc |

For B-V, with B' and V' the magnitudes before transformation and the subscript c for the comparison star:

$$
\begin{aligned}
(B-V) &= (B-V)_c + T_{bv}\,\big((B'-V') - (B-V)_c\big) \\
V &= V' + T_{v\_bv}\,\big((B-V) - (B-V)_c\big) \\
B &= B' + T_{b\_bv}\,\big((B-V) - (B-V)_c\big)
\end{aligned}
$$

A transformed line carries `TRANS=YES` in the report, with the original magnitude and the coefficients in the notes. The others keep `TRANS=NO`, and the console gives the reason. VSO does not transform a measurement made in a single filter.

### The coefficients

VSO handles 19 coefficients, with the names and INI format of the AAVSO Transform Generator. Those for B-R and B-I, as well as Tr\_vi, are kept but not used in the calculation.

### Computing your coefficients

The **Compute** button calculates them from images of a standard field, for example M67 or NGC 7790.

1. Prepare calibrated, plate-solved images of the same field, taken on the same night: in color, or in at least two bands.
2. Add their folder with **Add folder**.
3. Click **Measure**: VSO retrieves the standard stars and measures them.
4. Examine the fitted line for each coefficient. Clicking a point excludes the star or brings it back.
5. Confirm with **OK**: the ticked coefficients replace the old ones.

**Quality conditions:**

- At least 8 stars and a color range of 0.5 mag for a coefficient.
- A warning appears below 20 stars or 1 mag of range, for a FWHM under 2 px, an airmass above 1.5 or images from several nights.
- Stars that are saturated, misplaced, with SNR below 50 or too close to another are not used.
- Stars more than 3 sigma from the line are rejected.
- With fewer than 8 standard stars, VSO uses the ordinary comparison stars and warns you: the result is less precise.

Color images give only Tbv, Tb\_bv, Tv\_bv and Tr\_bv. **Export graph** saves the points of the lines as CSV.

## AAVSO report and exports

VSO writes the report on your computer; you submit it yourself, from the AAVSO website and with your account.

### Creating and submitting the report

1. Enter your observer code and observation type in the preferences: CCD, DSLR or PEP.
2. Open the preview with the report button. The **Table** tab shows the fields, the **Text** tab the final file.
3. Save with **Export**, or **Export Batch Report** for a series.
4. Click **Submit**: the AAVSO submission page opens in your browser.
5. Upload the file.

**My Photometry** opens your observations in the AAVSO database.

### Points to check

| Field | VSO behavior |
| --- | --- |
| Date | `undefined` if `DATE-OBS` is missing: correct it in the file before submitting |
| Airmass | `AIRMASS` keyword, otherwise computed from the observing site and time, otherwise `na` |
| CNAME | AUID or name of the comparison; `ENSEMBLE` for an ensemble star |
| GROUP | Number shared by the lines of the different filters of the same group |
| TRANS | `YES` if the line is transformed |
| NOTES | Instrumental and reference magnitudes, aperture radii, number of images, coefficients |

### Exporting raw data

The CSV button of the star list writes all the details, for a spreadsheet or a script. After a series, every image is included, even failed ones.

| File | Content |
| --- | --- |
| `name-images.csv` | One line per image: filter, time, measurement settings, chosen stars, result, error |
| `name-stars.csv` | One line per star and per image: catalog, role, magnitudes, measurements, reason for rejection |
| `name-psf.csv` | One line per PSF fit, with all its parameters |
| `name-report.csv` | The report lines of a series or a color image, before and after transformation |
| `name.vsox` | Custom stars, ensemble stars and catalog responses |

The CSV files are UTF-8, with a comma as separator and a period as decimal mark. VSO never reads them back. The `.vsox` file, however, can be re-imported: it lets you analyze the same field again **without an Internet connection**. The import brings back custom stars, but not ensemble stars: to keep those, use an icon.

## Icons, settings and preferences

A process icon keeps your settings and your stars, to repeat the same analysis on another image of the field.

### What an icon contains

- The detection and measurement settings, the filters and the number of images per line.
- The chosen variable, comparison and check star.
- Custom stars and ensemble stars.
- The transformation and its coefficients.
- The catalog responses, if the **Save catalog data into icons** option is ticked.

Applying the icon to an image opens VSO and starts the analysis with these stars. If one of them is missing or not measurable, VSO offers an automatic choice or cancellation.

- VSO does not run in the global context.
- Icons created before version 5.1.0 are not compatible.

### Working offline

VSO reuses responses already received when they cover the field, with the same catalog and the same limiting magnitude. To keep them from one session to the next, use an icon with catalog data, or a `.vsox` file.

### Preferences

The preferences button, in the bottom bar, opens these settings:

| Setting | Role |
| --- | --- |
| Your Observer Code | AAVSO observer code, written in the report |
| Observation type | CCD, DSLR or PEP |
| Photometry | Aperture photometry, the only method offered |
| Camera gain, Camera bits | Conversion to electrons for the SNR calculation |
| Save catalog data into icons | Keeps catalog responses in new icons |

### Reset

The **Reset** button restores the default settings and clears the filters. It keeps the observer code, the observation type, the camera gain and resolution, and the transformation with its coefficients.

### Detailed messages

In the PixInsight console, `VariableStarsObserver --debug=on` shows the details of the queries and of the star selection. `--debug=off` turns them off.

## Network and personal data

VSO never sends your images and contains no analytics. It queries only two AAVSO services, over HTTPS.

| Service | Use | Data sent |
| --- | --- | --- |
| `vsx.aavso.org` (VSX) | Variable stars in the field | Field center, radius, limiting magnitude |
| `apps.aavso.org` (VSP) | Comparison stars, chart, standard stars | Field center, field size, limiting magnitude |

- **Browser:** the Chart, My Photometry, Submit and Open URL buttons open an AAVSO page, only when you click.
- **Observer code:** it is written in the report. It is sent only by My Photometry, in the page address.
- **ImageSolver:** this PixInsight script may download star catalogs according to its own settings.
- **Files:** VSO writes only where you ask it to, and never modifies images.

## Common problems

The PixInsight console almost always gives the exact cause; here are the most common cases.

| Problem | Likely cause | What to do |
| --- | --- | --- |
| Black star, not found | Too faint, or inaccurate catalog position | Click its row with Center active, then create a custom star on the right star |
| Red star, saturated | Exposure too long | Choose a fainter star; lower Saturation if the camera saturates earlier |
| Red star, position rejected | Wrong identification or double star | Choose another comparison |
| Red star, no signal | Star lost in the noise | Expose longer or stack |
| No comparison stars | Limiting magnitude too low or field too small | Increase Limit mag. or Field of view |
| Large deviation on the check star | Poor comparison, interfering neighbor or clouds | Change the comparison, or try an ensemble star |
| High error despite a good SNR | Catalog error of the comparison | Choose a better-known comparison |
| Failed image in a series | No astrometric solution | Solve it with ImageSolver, then run again |
| Transformation not applied | Single filter, or missing coefficient | Read the button's tooltip and the console |
| Date `undefined` in the report | `DATE-OBS` missing | Correct the date before submitting |

The **Search radius** is expressed in pixels. Increasing it finds stars farther from their catalog position, but raises the risk of picking a neighbor. Return to 5 px after a test.

### Help and links

- [VSO website](https://www.deepskyforge.com/vso/index.html)
- [Report a problem](https://github.com/DeepSkyForge/VariableStarsObserver4PixInsight/issues)
- [Discussion on the PixInsight forum](https://pixinsight.com/forum/index.php?threads/new-process-variable-stars-observer-vso.25159/)
- [AAVSO Extended format](https://www.aavso.org/aavso-extended-file-format/)
- [Filters accepted by the AAVSO](https://www.aavso.org/filters/)
- [AAVSO Guide to CCD/CMOS Photometry with Monochrome Cameras](https://www.aavso.org/ccd-camera-photometry-guide): differential photometry, uncertainties and transformation (chapter 6)
- [AAVSO DSLR Observing Manual](https://www.aavso.org/dslr-camera-photometry-guide): photometry with a DSLR or a color camera
- [Transform Generator (TG)](https://www.aavso.org/tg): computing transformation coefficients and INI format
- [VSP API](https://www.aavso.org/api-vsp): charts and photometry of comparison stars
- [Access to AAVSO resources, including the VSX API](https://www.aavso.org/node/80898): AAVSO forum thread, as there is no official VSX documentation
