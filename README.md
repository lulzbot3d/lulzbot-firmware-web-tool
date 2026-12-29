# LulzBot Firmware Web Tool

A static browser application for selecting and flashing LulzBot printer firmware. The flasher supports ATSAM3X8E boards with BOSSA/SAM-BA (`.bin`) and AVR boards with STK500v2 (`.hex`).

## Run locally

Use a local web server rather than opening the HTML file directly. Web Serial requires a secure context, and browsers treat `localhost` as secure. From the repository root, run:

```powershell
cd outputs
python -m http.server 8000 --bind 127.0.0.1
```

Then open <http://localhost:8000/index.html> in a Chromium-based browser such as Chrome or Edge. Stop the server with **Ctrl+C**.

## Choose firmware

In Step 1, either:

- Select **Find firmware by printer and options** to open the firmware selector. Download a match with **Download firmware**, or choose **Use this firmware** to return it to the flasher; or
- Select **Choose a local file on this PC** to use a `.bin` or `.hex` file from your computer.

The selector reads configuration data from `firmware-configurations.json`. Catalog firmware is downloaded from the paths listed on `firmware.lulzbot.com`; the selected image is loaded into the browser before flashing. The local file picker remains available for `.bin` and `.hex` images stored on the user's computer.

If the web app is hosted on a different domain from `firmware.lulzbot.com`, the firmware host must allow cross-origin requests from the app so the browser can load image bytes for flashing.

For local development, if the browser blocks that remote request, the flasher falls back to a same-name image in the optional `outputs/firmware/` folder and labels it as a local test copy.

The catalog is based on Cura LE 4.13 mappings, plus the supplied PlatformIO build environment list. Active build entries appear first, followed by legacy firmware entries. Three catalog filenames were not present in the live firmware directory when it was checked; those entries are marked unavailable and cannot be downloaded from the selector yet.

## Flashing workflow

1. Select a catalog configuration or local firmware image.
2. Connect the printer in Step 2. For `.bin` firmware, a printer running Marlin is reset at 1200 baud; select its newly enumerated BOSSA bootloader port when prompted in Step 3. A printer already in BOSSA mode can be selected directly. For `.hex` firmware, select the printer's Marlin serial port.
3. Confirm that the firmware matches the printer and configuration, then erase, flash, and verify.

The flasher checks the controller before enabling firmware writes. Keep the printer powered and connected during erase, write, and verify.

## Project files

- `outputs/index.html` — main interface and flashing workflow
- `outputs/firmware-selector.html` — printer, toolhead, and option selector
- `outputs/firmware-configurations.json` — firmware catalog and compatibility mappings
- `outputs/bossa-bundle.js` — browser BOSSA implementation
- `outputs/avr-stk500v2.js` — browser STK500v2 programmer and Intel HEX parser
- `outputs/firmware/` — optional local test files; ignored by Git
- `outputs/THIRD-PARTY-NOTICES.txt` — bundled code license notices
- `work/prototype.js` — standalone prototype application script
