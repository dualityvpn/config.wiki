Python only: `duality_config.catalog` ([source](https://github.com/dualityvpn/config/blob/main/duality_config/catalog)). It is what the
[backend](https://github.com/dualityvpn/backend/wiki) uses to resolve a purchase. The plain
accessors of both packages are on [Package API](Package-API); the catalogue directory is on
[Catalogue](Catalogue).

`duality_config.catalog` gives the same products and plans as typed objects, with the lookups a
service does on a purchase. The npm package does not have this module.

```python
from duality_config.catalog import InstalledConfig

catalog = InstalledConfig.catalog()
entry = catalog.resolve_product("prod_...", "stripe", base_plan_id="price_...")
entry.access_level, entry.internal_package_id, entry.price_usd

catalog.get_by_config_product_id("premium_monthly")
catalog.get_by_stripe_price_id("price_...")   # current or superseded
catalog.get_telegram_stars_products()
catalog.get_voucher_products()                # the subscriptions a voucher key can give
catalog.get_manual_grant_by_access_level("premium")

levels = InstalledConfig.access_levels()      # paid levels of the plans, lowest first
levels.is_paid("premium"); levels.highest(["basic", "premium"])

grant = InstalledConfig.plans().free_grant    # FreePlanGrant of plans.free
grant.welcome_gb, grant.recurring_mb, grant.recurring_ttl_days
```

The npm package types the same fields: `plans().plans.free` is a `FreePlan` (`welcomeGb`,
`recurringMb`, `recurringTtlDays`, numbers).

| Name | What it is |
|---|---|
| `InstalledConfig` | `products()`, `plans()`, `documents()`, `catalog()`, `access_levels()` of the catalogue in use (`DUALITY_CONFIG_CATALOG`, else the example), read once per process; `forget()` makes it read again |
| `ProductCatalog` | lookups by store product id, Stripe price, config id and access level; the payment methods and their stores (`get_payment_method`, `payment_method_stores`), every custom store (`custom_stores`); built by `CatalogBuilder` |
| `CatalogEntry` | one sellable form of a product. A product gives up to three: as it is sold, as it is granted by hand from the Adapty dashboard (`stores.adapty`), and as its Stripe test-mode copy (`stores.stripe.testMode`) |
| `AccessLevels` | the paid access levels and their order: `is_paid`, `rank`, `highest` |
| `CatalogDocuments` | every document of a catalogue, typed: `products`, `plans`, `referral`, `paywalls` |
| `FreePlanGrant` | what the free plan gives: `welcome_gb`, `recurring_mb`, `recurring_ttl_days` (`Plans.free_grant`; `KeyError` naming a missing field) |
| `Product`, `Stores`, `Stripe`, `StripeTestMode`, `TelegramStars`, `ExternalPrice`, `PaymentMethod`, `Trial`, `Plan`, `Plans`, `Subscription`, `OneTimePackage`, `Parameters`, `Referral`, `Paywalls`, `Placement`, `PaywallProduct`, `PaywallTag` | the documents as typed objects |
| `Store` | store names of a purchase event: `app_store`, `play_store`, `stripe`, `telegram_stars`, `adapty`, `voucher`; a payment method's custom store is the catalogue's (`adaptyStore` of the method) |

For Stripe, `resolve_product` tries the price id (`base_plan_id`) first, then the product id; for
the other stores the product id alone. Telegram Stars, vouchers and the payment methods are reported
under the product's custom store id (`stores.customStore`): `telegram_stars` resolves the products
with a Stars price, `voucher` every subscription as it is sold (not a one-time product, a manual
grant or a test-mode copy), a payment method's `adaptyStore` every entry.
