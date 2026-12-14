The paywall document of the catalogue ([Catalogue](Catalogue)), the `Paywall.*` strings
([One Dictionary](One-Dictionary)) and their rules in
[localizations/app/rules/paywall.json](https://github.com/dualityvpn/config/blob/main/localizations/app/rules/paywall.json). Generator output
for the apps is on [Generators](Generators).

The Adapty paywall layouts hold no text. Every text element is a custom tag (`<PW_TITLE/>`,
`<PW_F1/>`, ...) that the app fills at runtime with an app string in the device's language; prices
come from Adapty's own product tags (`<PROD_PRICE/>`), so the amount shown is always the store's.

`paywalls.json` of the catalogue holds:

| Field | Content |
|---|---|
| `placements` | per placement name (`onboarding` on the first Connect, `trafficOut` when the free traffic is used up): the Adapty placement id, its products in display order with the one highlighted first, the key of its title, and the id of the Adapty paywall assigned to it (null until there is one) |
| `titleTag` | `PW_TITLE`, which each placement maps to its own title |
| `tags` | every other tag a layout contains and the `Paywall.*` key it shows. A tag with `product` (the trial line, the saving badge) has runtime placeholders the app fills from that product in the store; it resolves to an empty string where the product has no such offer |

The generators turn it into `DualityConfig.Paywall` (Swift; tag -> string key, `Placement` cases
with the placement id as raw value) and `ConfigPaywallPlacement` / `ConfigPaywall` (Dart; tag ->
ARB key, the getter name on `S`). `placement.tags` is the full map for one placement, title
included.

The free trial of each subscription is `trial` in `products.json`, per store, as the store has it
(`{"appStore": "P14D", "playStore": null}`), or null. A Google Play trial names the offer that
carries it (`playStoreOfferId`).

The validator holds the `Paywall.*` copy to these rules, in every locale (the lengths and the
claims are data: `localizations/app/rules/paywall.json`):

- every key exists in every locale and has a length in `maxLength`;
- each string fits its length in `maxLength` (template characters; a title 40, a feature 40, a
  button 24);
- no claim of its locale's `forbiddenClaims`, written per language: "unlimited", "without
  limits", "free VPN", "all devices" and their translations. Premium has no traffic limit and the
  copy says so in those words; the device count is `{premiumDevices}`, bound to `plans.premium.maxDevices`;
- no number (no server count); a number the config holds is a binding;
- every `Paywall.*` key is shown by a tag or a title, and every key a tag names exists.

## Adapty exports

To fill a layout's fallbacks once, export the English texts in Adapty's localisation import
format:

```bash
python -m duality_config.tools.generators.adapty_tsv   # -> dist/adapty/paywall_fallback_en.tsv
```

UTF-8, tab-separated, columns `id` (the tag), `Screen` (the placement id) and `en`; config numbers
are filled in. The tags the app fills from the store get an empty fallback. `dist/` is not
committed.

The texts live in the paywall itself, in every locale, so changing one needs no app release. The
legacy Builder exports a locale as `en.csv` (columns `id`, `name`, `value`); that English export of
the paywall built with tags is the template. It holds the paywall's own element and product ids,
so it is kept with the operator's catalogue, not here. To change a text, edit the app strings,
then:

```bash
python -m duality_config.tools.generators.adapty_csv --placement <placement id> --template en.csv
# -> dist/adapty/<placement id>/<locale>.csv; in Adapty: Localization > Import, all files at once
```

Both exports read the paywalls of the catalogue in use (`--paywalls` names another file).

In the export a custom tag reads `</PW_F1/>` and a product tag `</PRICE/>` (`<PROD_PRICE/>`) or
`</OFFER_NUMBER_OF_PERIOD/>` (`<OFFER_FULL_DURATION/>`). Tag rows and their `-adp-fallback` rows
get the locale's text, the trial line keeps its product tags, link texts get
`Paywall.Terms/Privacy/Restore`, prices and URLs are copied. `</PW_SAVE/>` stays a tag the apps
fill from the store prices. A locale must exist in the paywall before its file is imported; Adapty
has no Armenian, so `hy.csv` is not imported. If the layout changes, export `en.csv` again (before
importing English texts over the tags) and replace the template.
