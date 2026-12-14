CI: [.github/workflows/ci.yml](https://github.com/dualityvpn/config/blob/main/.github/workflows/ci.yml). Tests: [tests/](https://github.com/dualityvpn/config/blob/main/tests).
How to change what they check is on [Changing Things](Changing-Things).

CI (`.github/workflows/ci.yml`) runs these on every push and pull request, on Python 3.10 and 3.13
with Node 20. Run them locally the same way:

```bash
pip install -r requirements-dev.txt
python -m duality_config.tools.validate --all        # schemas, the rules, generator output parses
python -m duality_config.tools.validate --all --catalog /path/to/catalog   # the same for another catalogue
python -m pytest tests -q                              # on the example catalogue
python -m duality_config.tools.check_packages          # build wheel + npm tarball, compare the built packages
```

The tests cover:

- schema validity; no inner versions;
- every product has every store id; a store id or Stripe price id belongs to exactly one product;
- a Google Play trial names its offer; the in-app purchase copy names products of the catalogue;
- every locale has exactly English's keys, English's placeholders and parameter declarations, and
  no key names a platform;
- no literal number in a string unless it is on an explicit allowlist with a reason
  (`tests/test_localizations.py`, and `tests/test_store_localizations.py` for the store copy, whose
  allowlist also names the copy that contradicts the config);
- every binding resolves and the rendered string follows a changed config value;
- the paywall copy rules and `paywalls.json` consistency (`tests/test_paywalls.py`);
- a manual grant id belongs to one product, and an access level has one grant;
- the store copy fits the store limits;
- generator output equals what the packages return;
- the npm package returns exactly what the Python package returns for every product, identifier,
  price id, string and store text.

The tests marked `catalogue` state rules every catalogue satisfies (schemas, unique ids, products
and plans agree, Stars payout close to the USD price, trials, paywalls, strings and generator
output follow the catalogue, Python/npm parity); they run on the catalogue in use, so they hold an
operator's own catalogue to the same rules ([Checking a catalogue](Catalogue#checking-a-catalogue)). Tests
without the marker do not depend on the catalogue (strings, store copy, packaging) or are about
the example itself. No test pins a value of one catalogue.

`check_packages.py` repeats the comparison on the built wheel (installed alone in a fresh venv) and
the packed npm tarball, which is what catches a data file missing from a package. Nothing in CI or
the tests uses any store API; whether the ids exist in the stores is not checked here.
