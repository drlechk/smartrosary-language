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
