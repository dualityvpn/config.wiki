How the repository is laid out and how the packages read it. For the API see
[Package API](Package-API); for the catalogue directory see [Catalogue](Catalogue).

```
examples/minimal/           the example catalogue, read when DUALITY_CONFIG_CATALOG is not set:
  products.json               7 products: price, store ids (App Store, Play, Stripe, custom stores), free trials
  plans.json                  free / basic / premium / one-time packs, referral rewards
  paywalls.json               Adapty paywall placements, their products, the custom tags of the layouts
localizations/app/          app strings of both apps, 21 locales (ar de el en es fr hi hy id it ja kk ky
                            pl pt ro ru tr uk uz vi), the same keys in each
  bindings/config.json      which placeholder of which string is filled from the catalogue
  rules/paywall.json        the longest each Paywall.* string may be, the claims each locale must not make
localizations/store/        App Store and Google Play copy
  store.json                app name, store character limits, placeholder bindings
  locales/<locale>.json     listing, and in-app purchase copy by config product id, 21 store locales
  whats_new/                release notes, one file per <app>-<version>
  promotional_text/         promotional text per release
schema/                     JSON Schemas for the above
duality_config/             the Python package:
  catalog/                    the catalogue as typed objects and its lookups
  strings/                    typed views of the localisation documents
  rules/                      the rules a configuration must satisfy, one class each
  tools/                      validate, generate (generators/: one module per output), check_packages, dump_api
js/index.mjs, js/index.d.ts       the npm package and its types
tests/                      pytest suite
```

Browse: [examples/minimal](https://github.com/dualityvpn/config/blob/main/examples/minimal) ·
[localizations](https://github.com/dualityvpn/config/blob/main/localizations) · [schema](https://github.com/dualityvpn/config/blob/main/schema) ·
[duality_config](https://github.com/dualityvpn/config/blob/main/duality_config) · [js/index.mjs](https://github.com/dualityvpn/config/blob/main/js/index.mjs) ·
[js/index.d.ts](https://github.com/dualityvpn/config/blob/main/js/index.d.ts) · [tests](https://github.com/dualityvpn/config/blob/main/tests)

- Consumers read values at runtime and never copy an id, a price or a number. The consumers are
  the [backend](https://github.com/dualityvpn/backend/wiki), the
  [site](https://github.com/dualityvpn/site/wiki), the Telegram bot, and the
  [iOS](https://github.com/dualityvpn/ios/wiki) and [Android](https://github.com/dualityvpn/flutter/wiki)
  apps (the apps through their [generated files](Generators)).
- The data has one copy. The wheel bundles `examples/minimal/`, `localizations/`, `schema/` and
  `package.json` under `duality_config/_data/` with the same relative paths (and the tools:
  `duality_config.rules`, `duality_config.tools`, which importing `duality_config` does not load);
  in a checkout the package reads the repository root. The npm package lists the same files in
  `package.json` `files`.
- The catalogue is read from one place: `catalog_dir()` / `catalogDir()` (see
  [Catalogue](Catalogue)). The packages, the generators, the Adapty exports, the validator and
  the tests all go through it.
- There is one version: `version` in [package.json](https://github.com/dualityvpn/config/blob/main/package.json). `pyproject.toml` reads it,
  `version()` returns it, and no data file has a version of its own ([Release](Release)).
- The published packages have no dependencies ([Built On](Built-On)).
