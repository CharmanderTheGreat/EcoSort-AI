# EcoSort AI

A web-based waste sorting helper that tells the user which bin an item belongs in.
ELECT IT-E1 Final Project, aligned with SDG 12 (Target 12.5).

## Group 3

- Robinol, Albert Lawrence B.
- Schofield, Luke Edward G.
- Marapoc, Avryl Rohmer T.
- San Juan, Dwayne Lawrence S.
- Leosala, Steven James P.

## Current status

This is a UI and logic prototype. There is NO trained model yet. Classification is simulated:
the "Demo mode" dropdown on the Scan screen decides the result. On "Random", the result is
picked at random and has nothing to do with the photo. Confidence values are fixed samples.
Do not present these results as real AI output.

## How to run

1. Extract the zip.
2. Open `index.html` in Chrome, Edge, or Safari. No installation or internet is needed.
3. For live camera on a phone, host the folder over HTTPS (for example, GitHub Pages).
   Phones usually block the camera for files opened directly.
4. If the camera is unavailable, use Gallery or the shutter button to pick a photo.

## Files

- `index.html` - the whole app (HTML, CSS, JavaScript)
- `assets/icon.svg` - app icon template (placeholder)
- `README.md` - this document

## Screens

| Screen | What it does |
| --- | --- |
| Home | Total estimated value, points, Scan, Upload, Segregation Guide, editable price list |
| Scan | Light-mode camera with frame guide, Gallery, shutter, Flip, Flash |
| Result | Photo, confidence, bin, disposal steps, Save button, value estimate |
| Saved Lists | Filters, sort menu (newest, oldest, value high to low, value low to high), delete with undo, clear all, CSV export, empty state |
| Pop-ups | Uncertain Classification, delete confirmation, save and undo notices |

The bottom navigation bar is on every screen and highlights the current section.
A result screen counts as part of Scan.

## How to use

1. Tap Scan Waste Now (or Upload From Gallery).
2. Center one item in the frame and tap the green button.
3. Read the bin and disposal steps.
4. Tap Save at the upper right if you want to keep the result. Tap again to remove it.
   Nothing is saved automatically.
5. For recyclable items, enter the quantity to get the estimated value.

To test the uncertain pop-up, choose "Unclear photo (test popup)" in Demo mode.

## Value estimate

Formula: estimated value = price per piece x quantity

| Item | Price per piece (PHP) | Assumption |
| --- | --- | --- |
| Plastic bottle (PET) | 0.40 | about 20 g, about 20 per kg |
| Soda can | 0.80 | about 15 g, about 55 per kg |
| Carton box | 1.50 | about 300 g, about 5 per kg |

These are rough initial figures based on older and mixed published junk shop prices plus
assumed item weights. Ask a local junk shop, then update the Junk shop price list on the Home screen.
New prices apply to new scans; saved items keep the price they were saved with.

## Navigation

- The in-app Back (and the phone or browser back button) undoes navigation in reverse order,
  like a stack: the last screen opened is the first one closed.
- The Scan tab remembers the last result. Leave and return and the same photo is still there.
  Scan Next Item or Scan Waste Now starts a fresh camera.
- Home, Scan, and Result fit one screen without page scrolling. Only the segregation guide area
  on Home scrolls if the screen is small.
- On Saved Lists, the title, filters, and sort stay in place; only the items scroll.
- After saving, a bar appears with Done and Go to Saved Lists. It closes by itself after 6 seconds.

## App icon

The icon at the top left of Home (and the browser tab icon) is a placeholder template.
Replace `assets/icon.svg` with the team icon. Keep the file name, a square 512 x 512 canvas,
and the main artwork inside the inner 384 x 384 area. To use a PNG instead, change the two
`assets/icon.svg` references in `index.html`.

## Design rules

- Gray buttons are disabled and cannot be clicked. Clickable secondary buttons are white with a dark outline.
- Quantity uses minus and plus buttons; minus is disabled at 1.
- Every selected state (navigation tab, filter, sort option) uses the same green.
- The Save button has no color until the item is saved, then it turns green.
- Sorting by value places non-recyclable items at the value of zero.
- Blue, green, black, and purple mark the four categories. Purple is this app's own label for e-waste, which goes to a collection point and not a regular bin.
- Disposal steps are in Taglish.

## Data and privacy

- Photos stay on the device and are never uploaded.
- Saved items are kept in the browser's local storage, with a small copy of each photo.
- Clearing browser data deletes the list. Storage space is limited.
- No names, accounts, or locations are collected.

## Points

Each saved item counts as 10 points. Removing an item removes its points.

## Adding the real model

1. Train an image model in Teachable Machine. Use one class per item
   (for example: pet, can, box, banana, sachet, battery, charger) plus a "not waste" class.
2. Export it as TensorFlow.js and place the files in a `model` folder.
3. Add the TensorFlow.js and Teachable Machine scripts. Save local copies so it works offline.
4. Replace the body of `classify(canvas)` so it returns `{ key, conf }`, where `key` matches
   an entry in `ITEMS` and `conf` is 0 to 100. Results below 70 show the uncertain pop-up.
5. Set `MODEL_READY` to true in `index.html`. This hides Demo mode and shows AI LIVE READY.
6. Serve over HTTP or HTTPS, because model files cannot be loaded from a direct file open.

## For the model developer

Everything below is fake until replaced. Search `index.html` for `TODO(MODEL)`.

1. `classify(canvas)` ignores the photo. The item comes from the Demo mode dropdown or at random.
2. Every `conf` value inside `ITEMS` (96, 98, 93, 94, 91, 92, 90) is a hard-coded sample percentage.
   The "% Match" on screen comes from these. A real model must return its own confidence.
3. `MODEL_READY` is false, so the app shows DEMO MODE. Set it to true after connecting the model.
4. Return `{ key, conf }`. `key` must match an `ITEMS` entry name, and unknown keys (for example a
   "not waste" class) show the Uncertain popup. `conf` is 0 to 100.
5. The 70 percent threshold is hard-coded in `analyze()` as `r.conf<70`.
6. The canvas passed to `classify` is the shrunken photo (max 360 px). Resize it to the model input.
7. Categories are now four: Recyclable, Biodegradable, Residual, E-Waste. The dataset needs
   e-waste classes.

## Not yet done

- Real model, dataset, training settings, and accuracy testing.
- Full offline install for a hosted version (service worker).
- Speed and accuracy targets in the Phase 1 report are not yet measured.

## Change from the Phase 1 report

Functional Requirement 10 says confident results are saved automatically. The app now saves
only when the user taps Save. Update the report to match.

The app now has a fourth category, E-Waste. Update Functional Requirement 3, the flow diagram,
the wireframe, and the dataset plan in the report to match.
