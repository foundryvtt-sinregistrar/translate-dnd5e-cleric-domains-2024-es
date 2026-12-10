# D&D 2024 — Cleric Domains: Spanish Translation

[Español](README.md) | **English**

<p align="center">
  <img src="docs/foundry/assets/banner-cleric-domains.webp" alt="D&D5e Cleric Domains: Spanish Translation">
</p>

![Foundry minimum](https://img.shields.io/badge/Foundry_min-14.367%2B-green) ![Foundry verified](https://img.shields.io/badge/Foundry_verified-14.371-blue) ![dnd5e minimum](https://img.shields.io/badge/dnd5e_min-6.0.3%2B-blue) ![dnd5e verified](https://img.shields.io/badge/dnd5e_verified-6.1.2-blue) ![Babele minimum](https://img.shields.io/badge/Babele_min-2.9.1%2B-orange) ![PHB 2024 required](https://img.shields.io/badge/PHB_2024-required-orange)

![Foundry VTT](https://img.shields.io/badge/Foundry_VTT-14.367%2B-green)
![dnd5e](https://img.shields.io/badge/dnd5e-6.0.3%2B-blue)
[![Latest release](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es?label=release)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases/latest)
[![Total downloads](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/total?label=total%20downloads)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases)

Babele translation for **D&D 2024 — Cleric Domains**. It translates the three compendium folders and all 19 documents by stable ID, without duplicating or replacing base-module content.

## Status

Version **1.14.3** was verified with Foundry VTT **14.371**, D&D5e **6.1.2**, Cleric Domains **1.14.2**, Babele **2.9.1**, and Player’s Handbook 2024 **3.0.0**.

## Requirements

- Foundry VTT 14.367 or newer.
- The dnd5e system 6.0.3 or newer.
- `dnd5e-2024-cleric-domains` 0.0.2 or newer. Use 1.14.2 for the Tempest fixes.
- The official PHB 2024 module, version 2.2.0 or newer.
- Babele 2.9.1 or newer.

## Installation

Install the module from Foundry using this manifest:

```text
https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/releases/latest/download/module.json
```

## Activation and use

Enable this translation, the base module, Babele, PHB 2024, and dnd5e. Select Spanish as Foundry's language and reload the world. Imported copies do not synchronize automatically.

In the Tempest Domain, **Recordatorio de vuelo** is the Stormborn activity. Wrath of the Storm retains the choice of lightning or thunder and half damage on a successful save.

## Updating

Update the base module first and then this translation. The translation preserves original stable IDs, so it does not modify advancements, UUIDs, or stored mechanical data.

## Included content

It translates visible values in `source`, activities, `range`, `target`, and effects. The visible `Subclass Features` heading becomes `Rasgos de subclase` without changing advancements or their IDs.

## Limitations

Only visible fields are translated; base-module mechanical data remains intact.

## Support and contributions

Report issues in the [translation repository](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-cleric-domains-2024-es/issues).

## Development

The complete ID contract is in the base module's `LOCALIZATION.md`. Before publishing, run `npm test`; it compares the 19 entries, three folders, and all nested IDs against `dnd5e-2024-cleric-domains/data/`.

## Screenshots

The three Cleric domains included in the translation:

![Knowledge, Nature, and Tempest Domains](docs/foundry/assets/three-cleric-domains.png)

Choosing a Cleric domain when the character reaches level 3, with the Spanish translation enabled:

![Level 3 Cleric domain selector in Spanish](docs/foundry/assets/screenshots/Cleric-level3-choise-school-es.png)

The same screen with the base compendium in English:

![Level 3 Cleric domain selector in English](docs/foundry/assets/screenshots/Cleric-level3-choise-school-en.png)

See also the [public Foundry package description](docs/foundry/description-foundry.html).

## License and credits

See [LICENSE.md](LICENSE.md) and [CHANGELOG.md](CHANGELOG.md). Published releases contain the installable ZIP, an external `module.json`, and `SHA256SUMS.txt`.
