The app strings both apps read, in `localizations/app/` ([browse](https://github.com/dualityvpn/config/blob/main/localizations/app)).
Their accessors are on [Package API](Package-API); the apps get them through the
[Generators](Generators) ([iOS](https://github.com/dualityvpn/ios/wiki),
[Android](https://github.com/dualityvpn/flutter/wiki)).

The iOS and the Android app read the same keys from `localizations/app/`, in the same locales, and
every locale has every key: the apps ship all of them and show no English in another language. A
key names a feature, never an app (no `Flutter.*`, no `iOS.*`); a string only one app shows has a
feature's name like the others. Two keys with the same text and the same meaning are one key; the
same words in different roles (an action and the heading of its confirmation) stay two. The
`Paywall.*` keys are the paywall's own copy, with its own rules ([Paywalls](Paywalls)), even
where an app screen says the same words.

Each app names a key its own way, mechanically: SwiftGen makes `Loc.Dashboard.ButtonTitle.connect`
of `Dashboard.ButtonTitle.Connect`, the Flutter generator `dashboardButtonTitleConnect` (the key in
lower camel case, `FlutterArb.arb_key`). There is no table of names.

The validator and the tests hold every locale to English's keys and reject a key that names a
platform. Whether every key is shown by an app is a property of the apps' code, so it is checked
against their checkouts, not against a list kept here:

```bash
python -m duality_config.tools.string_usage --ios ../ios --android ../android
DUALITY_IOS_DIR=../ios DUALITY_ANDROID_DIR=../android python -m pytest tests/test_string_usage.py
```

It prints one row per key (the locales that lack it; whether iOS, Android, or this package's
paywall and Adapty exports reference it) and exits 1 when a locale lacks a key or no one references
one. iOS references are read from the app's SwiftGen output and Swift sources, Android references
from its Dart sources through the same `arb_key` rule the generator uses.
