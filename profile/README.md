<p>
  <a href="https://ph-composer.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal-dark@2x.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal@2x.png" />
      <img alt="PH-Composer" src="https://raw.githubusercontent.com/ph-composer/ph-composer-design-system/main/design-system/assets/lockups/lockup-suite-horizontal@2x.png" width="280" />
    </picture>
  </a>
</p>

PH-Composer is a free, open-source Passive House modeling toolkit for SketchUp, built for Phius and METr workflows. The `.skp` file holds the full building model (envelope geometry, assemblies, windows, thermal bridges, shading, spaces, climate, programs, and mechanical equipment) and exports HBJSON and METr files.

[Website](https://ph-composer.com) ·
[Download alpha (.rbz)](https://github.com/ph-composer/ph-composer-skp/releases/latest/download/ph_composer.rbz) ·
[Documentation](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/.index.md) ·
[Design System](https://ph-composer.com/ph-composer-design-system/) ·
[Contact](mailto:phtools@bldgtyp.com)

<p>
  <a href="https://github.com/ph-composer/ph-composer-skp">
    <img src="https://raw.githubusercontent.com/ph-composer/ph-composer.github.io/main/public/img/screenshots/zones-overview.webp" alt="PH-Composer Zones panel beside SketchUp 2026 showing a multi-level building coloured by surface type" width="100%" />
  </a>
</p>

## Repositories

| Repository | Purpose |
| --- | --- |
| [`ph-composer-skp`](https://github.com/ph-composer/ph-composer-skp) | Flagship SketchUp extension for authoring Phius passive building models and exporting HBJSON and METr files. |
| [`ph-composer-design-system`](https://github.com/ph-composer/ph-composer-design-system) | Shared design tokens, SketchUp panel component guidelines, and the Open Floorplan brand kit ([live gallery](https://ph-composer.com/ph-composer-design-system/)). |
| [`ph-composer-library-provider-example`](https://github.com/ph-composer/ph-composer-library-provider-example) | Example SketchUp extension showing how to register a third-party Library provider through PH-Composer's public contract. |
| [`ph-composer.github.io`](https://github.com/ph-composer/ph-composer.github.io) | Public website source deployed to [ph-composer.com](https://ph-composer.com). |

## Status

PH-Composer for SketchUp is in public alpha, currently tested only on macOS with SketchUp 2026. Windows and the SketchUp 2023 floor are not yet verified. See [`planning/STATUS.md`](https://github.com/ph-composer/ph-composer-skp/blob/main/planning/STATUS.md) for current feature and platform acceptance records.

PH-Composer is an authoring interface and does not run energy calculations itself. You still need a valid METr subscription license to run simulations in METr.

## Get involved

- **Test on a real model:** Install the [latest alpha `.rbz`](https://github.com/ph-composer/ph-composer-skp/releases/latest/download/ph_composer.rbz) following the [install guide](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/HELP.md) and open an issue in [`ph-composer-skp`](https://github.com/ph-composer/ph-composer-skp/issues).
- **Contribute or extend:** Start with the [development guide](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/DEVELOPMENT.md) and [Developer Certificate of Origin](https://github.com/ph-composer/ph-composer-skp/blob/main/docs/DCO.md), or use [`ph-composer-library-provider-example`](https://github.com/ph-composer/ph-composer-library-provider-example) to build a custom Library provider or exporter.
- **Reach out:** Email [phtools@bldgtyp.com](mailto:phtools@bldgtyp.com).

Public repositories are licensed under [AGPL-3.0-or-later](https://github.com/ph-composer/ph-composer-skp/blob/main/LICENSE). The **PH-Composer** name and **Open Floorplan** mark are reserved for official releases (see the [trademark policy](https://github.com/ph-composer/ph-composer-design-system/blob/main/design-system/brand.md#4-name-and-trademark-policy)). PH-Composer is an independent open-source project started by [BLDGTYP, LLC](https://www.bldgtyp.com), independent of Phius, C3RRO, PH-Tools, and Trimble. SketchUp is a trademark of Trimble Inc. PH-Composer is neither endorsed nor sponsored by Trimble.
