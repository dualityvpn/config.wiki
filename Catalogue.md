Where the catalogue comes from. Its accessors are on [Package API](Package-API) and
[Typed Catalog](Typed-Catalog); the example is in [examples/minimal](https://github.com/dualityvpn/config/blob/main/examples/minimal), the
schemas in [schema/](https://github.com/dualityvpn/config/blob/main/schema).

The catalogue is three documents in one directory: `products.json`, `plans.json` and
`paywalls.json` (`CATALOG_FILES`; schemas in `schema/`). This repository has no catalogue of a
service: the operator keeps its own elsewhere, and each consumer names the directory.

| Key | Where | What it does |
|---|---|---|
| `DUALITY_CONFIG_CATALOG` | environment of the consuming process, or of a tool | directory of the catalogue that both packages and every tool read. Unset or empty: `examples/minimal`, the example shipped in both packages |

Where the catalogue is read from is decided in one place, `catalog_dir()` (npm `catalogDir()`):
the directory the variable names, else `example_catalog_path()` / `exampleCatalogPath()`. When the
variable is set:

- the directory must exist and hold `products.json` and `plans.json`, or the first read fails
  with `CatalogNotFound` naming the directory and the missing document;
- `paywalls.json` is required where it is read: `paywalls()`, the validator, the generators
  and the Adapty exports fail at start with `CatalogNotFound` without it. A service that reads
  products and plans only can keep those two documents.

`python -m duality_config.tools.validate --catalog DIR` overrides the variable for one run (and
for the generators that run starts). `InstalledConfig.forget()` drops everything read, so a
process that changes the variable reads the new directory. The strings and the store copy always
come from this package; their numbers are filled from the catalogue in use.

A consumer that sells something real sets the variable in every environment that shows or
charges a price (production, staging, release builds); without it, it runs on the example's
invented prices and ids. A release build of an app passes `--require-own-catalog` to the
generators, which then refuse the example.

## The example catalogue

`examples/minimal` is a catalogue of the full shape with invented values; it is the default. It
has the config ids code relies on (seven products, and what each gives: access level, type,
period, backend package), the plan keys (`free`, `basic`, `premium`, `oneTime`), the placement
names (`onboarding`, `trafficOut`) and the paywall tags; the store copy quotes the sizes of the
three data packs by config id (`store.json` `bindings`). Every store id, Stripe id, manual grant,
offer id, placement id and paywall id contains `example`; prices and numbers are invented.

It holds each optional shape once or more, so code paths and consumers' tests can select a product
by what it is: a Stripe test-mode copy, a superseded price, a Telegram Stars price (a monthly
subscription), an Adapty manual grant for Basic and for Premium, subscriptions with an App Store
trial and with a Google Play-only trial, and three one-time data packs.

## Checking a catalogue

```bash
python -m duality_config.tools.validate --all --catalog /path/to/catalog   # schemas, rules, generators
DUALITY_CONFIG_CATALOG=/path/to/catalog python -m pytest tests -m catalogue
DUALITY_CONFIG_CATALOG=/path/to/catalog python -m duality_config.tools.generate --all --require-own-catalog
```

The first two hold a catalogue to the rules the example passes. What only one catalogue can
state (that its trials are what the stores have, which product the bot sells, which paywall a
placement shows) belongs with that catalogue.
