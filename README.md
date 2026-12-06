# WG5EEK AIOC & OpenTNC Web Flasher

Independent MIT-licensed fork of [NA6D Flash](https://github.com/legonigel/na6d-flash).

Web flasher (after GitHub Pages deployment): https://mjwgeek.github.io/na6d-flash/

- Supports native AIOC 1209:7388 and CM108 emulation 0D8C:000C.
- Requires the AIOC six-byte feature report and valid magic before configuration writes.
- Supports AIOC DFU runtime interface 6 and STM32 bootloader.
- Keeps the original AIOC and OpenTNC firmware downloads and test interface.
- No upstream analytics scripts or cookie consent tracking.

CM108 support is pending physical hardware testing. Windows may require WinUSB for DFU runtime interface 6 or STM32 BOOTLOADER; never replace the audio, HID, or serial drivers with WinUSB. If HID feature reports fail, use the displayed report diagnostics rather than reflashing blindly.

## Build / deployment

Run `npm ci` and `npm run build`. The static website is generated in `dist/`. GitHub Pages should use GitHub Actions as its source.

## Open Source Attributions and Licenses

This repository integrates code from the following third-party projects:

- **[webdfu](https://github.com/devanlai/webdfu)** by Devan Lai: A WebUSB-based Device Firmware Upgrade (DFU) protocol implementation. Used for browser-based firmware uploading (`src/dfu.js`, `src/dfuse.js`). Licensed under the [ISC License](https://spdx.org/licenses/ISC.html) (included in the headers of the respective files).
- **[FileSaver.js](https://github.com/eligrey/FileSaver.js)** by Eli Grey: A client-side file-saving library. Used for downloading firmware backups (`src/FileSaver.js`). Licensed under the [MIT License](https://github.com/eligrey/FileSaver.js/blob/master/LICENSE.md) (included in the header of the file).
