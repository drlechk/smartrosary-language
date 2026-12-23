# SmartRosary Language

Device language definitions for SmartRosary NVS language partitions.

This repository owns the canonical fixture definitions used to generate
`nvs-lang-*.bin` packages and to drive device-language previews in companion
tools. The language editor owns editing, import/export, NVS encoding, CRC
validation, and BLE upload behavior; this repository owns the strings and
metadata.

<a href="https://buymeacoffee.com/drlechk"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" width="180"></a>

## Contents

- `fixtures.js` registers the browser fixture loader used by the language
  editor.
- `fixtures/*.js` contains one SmartRosary NVS language fixture per language.

Current fixture languages are `de`, `en`, `es`, `fr`, `it`, `la`, `pl`, and `pt`.

## Generate Published Binaries

From the language editor repository:

```sh
node scripts/generate-language-binaries.mjs ../smartrosary-web-installer/lang
```

The editor script reads definitions from this sibling repository by default.
Set `SMARTROSARY_LANGUAGE_DIR` to use a different checkout.

## Consumers

- `smartrosary-language-editor` reads this repository when editing and
  generating language binaries.
- `smartrosary-web-installer` publishes generated `lang/nvs-lang-*.bin`
  packages.
- `smartrosary-app` downloads the published installer packages.
- `smartrosary-mockups` and `smartrosary-howto` keep preview fixture copies
  synced from this repository for standalone static pages.

## License and credits

Credit **SmartRosary and its contributors**. Noncommercial forks and changes are permitted with attribution. See [LICENSE](LICENSE) and [third-party credits and dependencies](README-LICENSES.md).

## Language v1.49 and microSD setup

The NVS fixtures retain all menu and static prayer text, including the complete
mystery titles. Keys `l069` through `l079` contain the optional SD setup dialog
in order (setup, initialize, format, later, warning, erase, cancel, busy,
success, error, unformatted). Keep the erase warning explicit in every language.

The optional second lines (keys `m11i` through `m54i`) are omitted.
The 20 mystery titles and all static prayer text remain in the fixtures.

The card settings page uses l080–l087 for the title, used, free, total, card information, erase, configure and the non-destructive rescan prompt. Keep the physical erase confirmation separate from this prompt.

## Device menu definitions in 1.50 and 1.51

All eight fixtures include the following additional language blobs.

| Key | Menu | Constraints |
| --- | --- | --- |
| `l088` | Switch off on USB removal | At most two lines |
| `l089` | Open Wi-Fi hotspot | One line |
| `l090` | Wi-Fi failure | One line |
| `l091` | Connected to the Companion app (1.51) | One short line, at most 30 characters |

Use UTF-8 and keep each value below 96 bytes. The SD-Karte firmware reads the installed values first. Keep `usb-power.json` and the title and error in `hotspot.json` aligned for older build tools. Use the editor generator above to validate all eight 20 KiB NVS partitions. Update the firmware and installer language pins together when publishing the new version. Release builds with earlier language partitions still have compiled fallback labels.

## Prayer picker (1.52)

The round and rectangular builds use the following UTF-8 blobs in `lang`.
The original `mS` order, full mystery titles and five-part texts remain available to all clients.

| Keys | Content |
| --- | --- |
| `l092` through `l095` | Joyful, Luminous, Sorrowful, Glorious. Seven lines per key, with the short group name, weekdays and five short titles in prayer order. |
| `l096`, `l097`, `l098` | Divine Mercy, Peace and no mystery |
| `l099`, `l100` | From the start and Pray |
| `l101` | Further prayers, second page on round displays |

Use a single line for each of the last six keys. The intention label and scheduler suffix still follow the existing intention options. Firmware generates matching fallback strings for older partitions. Verify both rectangular orientations and the 240 and 466 pixel round displays before changing a label.

## Device navigation (1.54)

The five builds share seven line-based labels. Keep the line order unchanged.
The menu reads each group from the installed language. Missing or malformed
groups use the matching translation compiled from these fixtures.

| Key | Lines in display order |
|---|---|
| `l102` | Menu, history, settings, Wi-Fi, SD, sound, vibration, device info |
| `l103` | Display, sound and voice, power, date and time, info, date and time format |
| `l104` | History, averages, total times, mysteries, decades |
| `l105` | Screen, wallpaper, rotation, tones, voice, playback, startup, shutdown, unplug USB, on, off, never, intentions, auto, pray, back, resume, preset, new, powered off, powered on |
| `l106` | Calibrate touch, start, reset, cancel, save, retry, check |
| `l107` | Tap the targets, confirm save, confirm reset, inaccurate taps, save error |
| `l108` | Diagnostics title, hide expired intentions (subtitle) |
| `l109` | Sound theme, preview, muted, busy, reopen |

`sound-themes.json` contains the twelve localized theme names in audio manifest order.
The firmware build reads these as two groups of six. They stay outside the 20 KiB NVS image.

Keep one nonempty label per line and each group under 192 UTF-8 bytes.
The intention list uses the short mystery names from `l092` through `l095`.

### SD information (firmware 2.02)

`sd-files.json` supplies the firmware build with labels in the order total files,
wallpapers, voice packages, sound themes, other files, archived files and backups.
Keep all eight locales and the same order. Archived files are a subset of the
total. Each completed SD backup contributes one file to the total.
This companion resource does not change the NVS language partition.

### SD setup (firmware 2.03)

`sd-setup.json` supplies two six-line fallback groups for the SD models.
Keep the order and limit each group to 191 UTF-8 bytes including newlines.
The installed partition still supplies the warnings and button labels.
Optional groups l112 and l113 take precedence when present. Language 1.54
stays unchanged because the additional groups exceed its 20 KiB partition.

| Key | Lines in display order |
|---|---|
| `l112` | Hold to erase, check card, format FAT32, mount, create folder, verify writes |
| `l113` | Missing or swapped card, device memory, format, mount, write, delayed operation |

### Diagnostics and SD backup

`device-panels.json` supplies the firmware fallback for all eight languages.
Optional NVS text groups override the corresponding group when complete.
The 20 KiB language partition and version 1.54 stay unchanged.

| Key | Lines in display order |
|---|---|
| l114 | Free, battery, system, charging, yes, no, charge limit |
| l115 | Backup, create, restore, empty, hold to replace, saved |
| l116 | Invalid archive, storage error, scope, file collision or no space |
| l117 | Estimated equivalent charge cycles on diagnostic-capable S3 devices |

## Expired intentions (1.57)

Firmware 2.14 pairs the existing intentions heading in line 13 of `l105` with the second line of `l108` for the settings switch. The first line remains the diagnostics label. Older partitions keep their installed diagnostics title and receive the switch text from the compiled translation. All eight partitions remain 20 KiB.

## Separate format settings (1.56)

Firmware 2.13 uses the sixth line of `l103` for the separate format page in Settings. The first five lines keep their indices. The two captions still come from `l118`. With an older five-line `l103`, firmware 2.13 keeps the installed lines and supplies the last one from the compiled translation. The partition size and stored format values are unchanged.

## History and clock formats (1.55)

Firmware 2.10 reads the 21 lines of `lang/l118` from the installed language
partition. Lines 1–7 name the weekdays starting on Sunday. Lines 8–19 are
the month abbreviations from January to December. The final two lines label
the time and date selectors. Keep axis labels at most three characters and
the complete group below 192 UTF-8 bytes. The firmware generates its fallback
from the same fixtures for older partitions. Existing key assignments and the
20 KiB partition layout remain unchanged.

The German upload retry, Spanish update retry, and clock warnings in German,
Spanish, French and Italian are shorter to fit the partition. All other
existing values remain unchanged.
