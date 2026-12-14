Both packages are installed from a git tag (see [Release](Release) for how tags are made).

```
# Python (requirements.txt / pyproject)
duality-config @ git+https://github.com/dualityvpn/config.git@vX.Y.Z
```

```json
"duality-config": "github:dualityvpn/config#vX.Y.Z"
```

Then read values through the [Package API](Package-API). Without `DUALITY_CONFIG_CATALOG` the
packages read the invented example catalogue; a consumer that sells something real names its own
([Catalogue](Catalogue)).
