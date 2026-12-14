`fetch/fetch.sh` ([source](https://github.com/dualityvpn/config/blob/main/fetch/fetch.sh)). Used by the [backend](https://github.com/dualityvpn/backend/wiki),
[site](https://github.com/dualityvpn/site/wiki), [iOS](https://github.com/dualityvpn/ios/wiki) and
[Flutter](https://github.com/dualityvpn/flutter/wiki) builds. Its CI job is described on [Tests](Tests).

`fetch/fetch.sh` puts in place what a repository's `deps/downloads.lock` lists: public files checked by
SHA-256, public archives, the operator's private assets (or the stand-ins from `deps/placeholders/`) and
the private payment providers. How a lock file is written, and every variable the script reads,
are in the comment at its top.

It is not part of the Python or npm package. The backend, site, iOS and Flutter repositories each
hold a byte-for-byte copy as `deps/fetch.sh`, because a build runs it first, on a fresh clone,
before anything else is downloaded. Each of them has a CI job that compares its copy with
`fetch/fetch.sh` on `main` here and fails when they differ. CI here runs `shellcheck` and `sh -n`
on it.

To change it: edit `fetch/fetch.sh` here, merge, then copy it over `deps/fetch.sh` in each of the
four repositories in one pull request per repository.
