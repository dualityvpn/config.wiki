Generator sources: [duality_config/tools/generators](https://github.com/dualityvpn/config/blob/main/duality_config/tools/generators).
The generated files are committed by the [iOS](https://github.com/dualityvpn/ios/wiki) and
[Android](https://github.com/dualityvpn/flutter/wiki) apps. The paywall output and the Adapty
exports are on [Paywalls](Paywalls).

```bash
python -m duality_config.tools.generate --all                       # into generated/<platform>/
python -m duality_config.tools.generate --platforms ios --output-dir /path/out
python -m duality_config.tools.generate --all --dry-run             # list the files, write none
python -m duality_config.tools.generate --all --require-own-catalog # a release build of an app
```

Run from the repository root, or with the package importable (`PYTHONPATH=<checkout>`, or the
installed wheel). Platforms: `ios`, `flutter`.

The generators read the catalogue `catalog_dir()` resolves, so with `DUALITY_CONFIG_CATALOG` set
they generate for that catalogue, and without it for the example. `--require-own-catalog` fails
when the catalogue in use is the package's example: a release build of an app passes it so that it
never ships example ids. A missing directory or document fails before anything is generated.

| Platform | Output | Placeholders |
|---|---|---|
| iOS | `<locale>.lproj/Localizable.strings` for every app locale, `DualityConfig.swift` | kept (`%1$@`); the app fills them at runtime |
| Flutter | `intl_<locale>.arb` for every app locale (getter = key in lower camel case), `product_config.dart` | kept (`{count}`); the app fills them at runtime |

Generated files are not committed here; the apps commit them, so a change to a
string, a config number or a generator shows in their diff. The tests run every generator on the
catalogue in use and check that every file is written.

`DualityConfig.swift` has one `DualityConfig.Product` case per product (raw value = App Store
product id, with `gbLimit`, `internalPackageId` and the App Store free `trial`), every numeric or
boolean field of each plan and of `referral` as a constant (`DualityConfig.Plans.Basic.maxDevices`,
`DualityConfig.Referral.rewardGb`), and the paywalls (`DualityConfig.Paywall`).

`product_config.dart` has every product (config id, Play Store id, access level, period, GB,
Google Play free trial) as `enum ConfigProduct`, the same plan and referral constants
(`ConfigBasicPlan.maxDevices`, `ConfigReferral.rewardGb`), and the paywalls
(`ConfigPaywallPlacement`, `ConfigPaywall`).

Each app commits its file, fills the placeholders from it and keeps no product id, plan number or
placement id of its own. Both apps get the same constants under the same names: which fields
become constants and how a config name becomes an identifier is decided once, in
`duality_config/tools/generators/app_config.py`. Every plan of `plans.json` is emitted, with every
field that is an integer, a boolean or a decimal number; strings, lists and nested objects are not,
so a plan without such a field (`oneTime`) has no block. A name that would be a reserved word of
the target language, or two names that would become one identifier, fail the generator.
