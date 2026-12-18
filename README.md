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

## Optional microSD prompts

`sd-media.json` contains the on-device setup, confirmation and result messages
for all eight languages. Keep the keys identical across locales. The rectangular
SD firmware reads this extension during its build and uses the installed NVS
language ID at runtime. Changes require updating the firmware submodule and
rebuilding. The standard 20 KiB NVS fixtures are unchanged. Never remove the
explicit warning about losing all card data or the instruction to press and hold.
