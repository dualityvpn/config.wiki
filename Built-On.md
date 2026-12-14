The published packages import the Python and Node standard libraries only. The tools below build
and check the repository (`pyproject.toml`, its `dev` dependency group).

| Component | What it does here | Upstream | Licence |
|---|---|---|---|
| Hatchling | builds the wheel and bundles the data files | [pypa/hatch](https://github.com/pypa/hatch) | MIT |
| build | builds the wheel in `check_packages.py` | [pypa/build](https://github.com/pypa/build) | MIT |
| jsonschema | validates the data against `schema/` | [python-jsonschema/jsonschema](https://github.com/python-jsonschema/jsonschema) | MIT |
| pytest | runs `tests/` | [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | MIT |
| JSON Schema | format of `schema/*.schema.json` | [json-schema.org](https://json-schema.org) | see upstream |

Formats the generators write for: [Flutter ARB](https://github.com/google/app-resource-bundle)
files, Apple `.strings` files, and the localisation import files of [Adapty](https://adapty.io)
paywalls.

See [Architecture](Architecture) for how the data is bundled into the packages.
