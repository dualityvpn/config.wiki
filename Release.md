Changes are recorded in [CHANGELOG.md](https://github.com/dualityvpn/config/blob/main/CHANGELOG.md). Consumers install a tag as on
[Install](Install).

1. Bump `version` in `package.json`; add a section to `CHANGELOG.md`.
2. Merge to `main` with CI green.
3. Tag `vX.Y.Z` on `main` and push the tag.
4. Bump the tag in each consumer.

Nothing is published from CI; a release is the git tag. Semantic versioning: major for a removed
or renamed accessor, key or field; minor for additions; patch for corrected values.
