The same accessors in the Python package `duality_config` and the npm package `duality-config`
([js/index.mjs](https://github.com/dualityvpn/config/blob/main/js/index.mjs), [js/index.d.ts](https://github.com/dualityvpn/config/blob/main/js/index.d.ts)). Install them as on [Install](Install).
The values come from the catalogue in use ([Catalogue](Catalogue)) and from the strings in this
repository ([One Dictionary](One-Dictionary)). Python also has the [Typed Catalog](Typed-Catalog).

## Products, prices, plans

| Python | npm | Returns |
|---|---|---|
| `products()` | `products()` | all products |
| `product(id=..., store_product_id=..., stripe_price_id=...)` | `product({ id, storeProductId, stripePriceId })` | one product; raises `ProductNotFound` |
| `price_usd(identifier)` | `priceUsd(identifier)` | canonical USD price |
| `stripe_price_id(identifier)` | `stripePriceId(identifier)` | current Stripe price id |
| `superseded_stripe_price_ids(identifier)` | `supersededStripePriceIds(identifier)` | replaced Stripe price ids |
| `plans()` | `plans()` | the plans document |
| `referral()` | `referral()` | referral rewards |
| `paywalls()` | `paywalls()` | the paywalls document (placements, tags) |
| `version()` | `version()` | the package version |
| `catalog_dir()` | `catalogDir()` | the directory the catalogue is read from; raises `CatalogNotFound` |
| `catalog_path(name)` | `catalogPath(name)` | one document of it (`CATALOG_FILES`); raises `CatalogNotFound` |
| `example_catalog_path()` | `exampleCatalogPath()` | directory of `examples/minimal`, the default catalogue |

`identifier` is the config product id or any store product id. `product(stripe_price_id=...)`
matches the current or a superseded price id.

## Strings

| Python | npm | Returns |
|---|---|---|
| `locales()` | `locales()` | app locales |
| `strings(locale)` | `strings(locale)` | every app string, `{key: text}` |
| `string(key, locale, **params)` | `string(key, locale, params)` | one app string |

```python
from duality_config import string, strings

string("Referral.Free.GB", "en")                       # "Free 5 GB"   5 = referral.rewardGb (the example)
string("Paywall.Feature.3", "de")                      # "Bis zu 6 Geräte"   6 = plans.premium.maxDevices
string("Subscriptions.Feature.UpTo", "en", count=4)    # "Up to 4 devices"  runtime value
string("ChangeLanguage.RestartRequired.Message", "en", arg1="German")   # "To apply German language, ..."
strings("ja")["Common.GB"]                             # "GB"
```

```js
import { string, strings } from 'duality-config';

string('Referral.Free.GB', 'en');                       // 'Free 5 GB' with the example
string('Subscriptions.Feature.UpTo', 'en', { count: 4 });
```

Rules, identical in both packages:

- A placeholder the catalogue holds a value for is filled from the catalogue in use. Which ones
  is data, not code: `localizations/app/bindings/config.json` for the app strings,
  `localizations/store/store.json` `bindings` for the store copy. Passing such a placeholder
  yourself is an error.
- Every other placeholder is a runtime value. Pass it by name: the string's `parameters[].name`
  (or `icuPlaceholders[].name`); a `%@` without declared parameters is `arg1`, `arg2`, ... in
  order. A name the string does not have is an error. A placeholder you do not pass stays as
  written (`%1$@`, `{count}`).
- ICU plural/select blocks (`{count, plural, one {day} other {days}}`, two Flutter strings) are
  returned verbatim; the client's ICU runtime evaluates them.
- Unknown key: `StringNotFound`. Unknown locale: `LocaleNotFound`. A binding to a config path that
  does not exist: `BindingError`. There is no fallback to English: every locale has every key.

## Store copy

| Python | npm | Returns |
|---|---|---|
| `store_app_name()` | `storeAppName()` | the app's store name |
| `store_locales()` | `storeLocales()` | store locales (`en-US`, `ru-RU`, `tr`, ...) |
| `store_listing(locale)` | `storeListing(locale)` | the copy of one store locale |
| `store_whats_new()` | `storeWhatsNew()` | `{<app>-<version>: {locale: text}}` |
| `store_promotional_texts()` | `storePromotionalTexts()` | `{key: {locale: text}}` |

```python
from duality_config import store_listing, store_whats_new

listing = store_listing("ru-RU")
listing["description"]                    # App Store description
listing["googlePlay"]["fullDescription"]  # Google Play full description
listing["googlePlay"]["whatsNew"]         # Google Play release notes, "" for none
listing["appStore"]["keywords"]
listing["googlePlay"]["shortDescription"] # "... Premium до 6 устройств"   6 = plans.premium.maxDevices
listing["inAppPurchases"]["bandwidth_small"]["name"]   # by config product id
store_whats_new()["ios-1.0.10"]["ru"]
```

A store locale has one key for both stores; mapping it to the App Store and Google Play language
codes is left to the tooling that pushes the copy. The in-app purchase copy is keyed by config
product id (`premium_yearly`), never by a store id: the tooling that pushes it finds the store's id
in the catalogue (`product(id=...)["stores"]["appStore"]`), and the validator fails a key that is
no product of the catalogue in use. The release texts (`texts` by App Store locale
code, or `same_as` another key) are returned with `same_as` resolved. Placeholders are filled from
the config as declared in `store.json` `bindings`; the store limits in `store.json` `limits` apply
to the filled text (the validator). The store locales whose in-app purchase descriptions are over
the limit until the owner shortens them are `store.json` `overLimitAccepted`: reported, not failed.
