- The repository holds no catalogue of a service: no real price, store id, Stripe id, manual grant
  id, placement id or paywall id. The example's are invented. A catalogue's ids are identifiers,
  not credentials, but the operator keeps them outside this repository.
- The repository holds no API key, token or password, and no code that calls a store, Stripe,
  Adapty or Telegram. The packages read local JSON files and the `DUALITY_CONFIG_CATALOG` variable.
- Whether a catalogue's ids exist in the stores, and whether the stores charge its prices, is not
  checked by anything in this repository.

See [Catalogue](Catalogue) for how an operator names its own catalogue, and the
[backend](https://github.com/dualityvpn/backend/wiki) for the service that reads it.
