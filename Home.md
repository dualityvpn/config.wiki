The reader of Duality VPN's product catalogue and its interface strings, as one installable
package for Python and npm.

This repository holds the code and the strings that the
[backend](https://github.com/dualityvpn/backend/wiki), the [site](https://github.com/dualityvpn/site/wiki),
the Telegram bot and the [iOS](https://github.com/dualityvpn/ios/wiki) and
[Android](https://github.com/dualityvpn/flutter/wiki) apps read instead of keeping copies, and is
one of the six repositories the running service is built from (the sixth is the
[node](https://github.com/dualityvpn/node/wiki)). The product catalogue (products, prices, plans,
paywalls) is read from a directory the consumer names; the only catalogue in this repository is
an invented example, read when none is named (see [Catalogue](Catalogue)).

## Features

| What | Mechanism |
|---|---|
| Catalogue | read from the directory `DUALITY_CONFIG_CATALOG` names: products with USD price, period, free trials and store ids; free, basic and premium plans, one-time data packs, referral rewards; Adapty paywall placements. Without the variable, the example in `examples/minimal` ([Catalogue](Catalogue)) |
| Strings | app strings in 21 locales, one dictionary for both apps, every key in every locale; App Store and Google Play copy in 21 store locales ([One Dictionary](One-Dictionary)) |
| Two packages, one API | Python `duality_config` and npm `duality-config` (ESM, Node only) return the same values; the tests compare every accessor ([Package API](Package-API)) |
| Numbers in one place | a string that quotes a config number holds a placeholder bound to the config path; the tests reject literal numbers |
| Typed catalog | Python only: products, plans and the free plan's grant as typed objects with the lookups of a purchase ([Typed Catalog](Typed-Catalog)) |
| Generators | iOS `.strings` and `DualityConfig.swift`, Flutter `.arb` and `product_config.dart`, Adapty exports ([Generators](Generators), [Paywalls](Paywalls)); a validator holds a catalogue and the strings to their rules ([Tests](Tests)) |
| Build downloads | `fetch/fetch.sh`, the one script the backend, site, iOS and Flutter repositories copy to `deps/fetch.sh` to put in place what their `deps/downloads.lock` lists ([fetch.sh](Fetch-Script)) |

## Pages

- [Architecture](Architecture): the repository layout and how the data is read.
- [Install](Install): installing both packages from a git tag.
- [Package API](Package-API): products, prices, plans, strings and store copy.
- [Typed Catalog](Typed-Catalog): the Python catalogue as typed objects.
- [One Dictionary](One-Dictionary): the shared app strings and the usage check.
- [Catalogue](Catalogue): where the catalogue is read from, the example, checking your own.
- [Generators](Generators): iOS and Flutter output.
- [Paywalls](Paywalls): paywall tags, copy rules and Adapty exports.
- [fetch.sh](Fetch-Script): the build download script the other repositories copy.
- [Changing Things](Changing-Things): what to edit for a price, a string, a language, a paywall.
- [Tests](Tests): CI, local checks and what the tests cover.
- [Release](Release): versioning and tags.
- [Built On](Built-On): build tools and formats.
- [Privacy and security facts](Privacy-and-security-facts)

Code: [github.com/dualityvpn/config](https://github.com/dualityvpn/config) ·
[CHANGELOG.md](https://github.com/dualityvpn/config/blob/main/CHANGELOG.md) (what each version added; the first public version is 1.21.1) ·
[Licence: GPL-3.0](https://github.com/dualityvpn/config/blob/main/LICENSE). The licence covers the code and the data files. The Duality VPN
name, logo and artwork are not licensed under it; no artwork is in this repository.
