# Changelog

## [2.0.0-next](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.18.0...v2.0.0-next) (2026-12-31)


### ⚠ BREAKING CHANGES

* **api:** 12 breaking changes to the SDK surface.
    - namespace `Hercules.PushNotificationSubscribeParams.NativeDevice` — export only in before (breaking: removed; UnionMember0, UnionMember1 appeared in its place, likely a rename)
    - namespace `Hercules.PushNotificationSubscribeParams.NativeDevice2` — export only in before (breaking: removed; UnionMember0, UnionMember1 appeared in its place, likely a rename)
    - namespace `Hercules.PushNotifications.PushNotificationSubscribeParams.NativeDevice` — export only in before (breaking: removed; UnionMember0, UnionMember1 appeared in its place, likely a rename)
    - …and 9 more breaking changes (see the commit body)
* **api:** Property `commerce_checkout_response.subscription` shape changed (`object | null`).
* **api:** Added required property `identity.updated_at`.
* **api:** 17 breaking changes to the SDK surface.
    - Added required property `checkout_session.created_at`.
    - Added required property `coupon.created_at`.
    - Added required property `customer.created_at`.
    - Added required property `commerce_customer_details.created_at`.
    - Added required property `entitlement_grant.created_at`.
    - Added required property `feature.created_at`.
    - Added required property `commerce_resource.created_at`.
    - Added required property `product.created_at`.
    - Added required property `variant.created_at`.
    - Added required property `create_commerce_product_response.created_at`.
    - Property `connector_credentials_response.expires_at` type changed from `string | null` to `string<date-time> | null`.
    - Added required property `domain.created_at`.
    - Added required property `domain.updated_at`.
    - Added required property `purchased_domain.created_at`.
    - Added required property `purchased_domain.updated_at`.
    - Added required property `file.created_at`.
    - Added required property `file.updated_at`.
* **api:** 74 breaking changes to the SDK surface.
    - `400` error response of `commerce.checkout` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.cancel` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.check` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.checkoutSessions.get` changed from `application/json` to `application/problem+json`.
    - `404` error response of `commerce.checkoutSessions.get` changed from `none` to `application/problem+json`.
    - `400` error response of `commerce.customers.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.customers.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.customers.create` changed from `application/json` to `application/problem+json`.
    - `409` error response of `commerce.customers.create` changed from `none` to `application/problem+json`.
    - `400` error response of `commerce.customers.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.customers.billingPortal` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.create` changed from `application/json` to `application/problem+json`.
    - `409` error response of `commerce.products.create` changed from `none` to `application/problem+json`.
    - `400` error response of `commerce.products.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.resources.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.resources.attach` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.resources.detach` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.variants.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.variants.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.products.variants.create` changed from `application/json` to `application/problem+json`.
    - `409` error response of `commerce.products.variants.create` changed from `none` to `application/problem+json`.
    - `400` error response of `commerce.products.variants.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.coupons.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.coupons.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.coupons.create` changed from `application/json` to `application/problem+json`.
    - `409` error response of `commerce.coupons.create` changed from `none` to `application/problem+json`.
    - `400` error response of `commerce.coupons.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.features.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.features.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.features.create` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.features.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.entitlements.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.entitlements.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.entitlements.create` changed from `application/json` to `application/problem+json`.
    - `400` error response of `commerce.entitlements.update` changed from `application/json` to `application/problem+json`.
    - `400` error response of `connectors.credentials` changed from `application/json` to `application/problem+json`.
    - `400` error response of `connectors.request` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.checkAvailability` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.search` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.purchased.create` changed from `application/json` to `application/problem+json`.
    - `402` error response of `domains.purchased.create` changed from `none` to `application/problem+json`.
    - `400` error response of `domains.purchased.confirm` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.purchased.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `domains.purchased.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.send` changed from `none` to `application/problem+json`.
    - `403` error response of `email.send` changed from `none` to `application/problem+json`.
    - `404` error response of `email.send` changed from `none` to `application/problem+json`.
    - `422` error response of `email.send` changed from `none` to `application/problem+json`.
    - `503` error response of `email.send` changed from `none` to `application/problem+json`.
    - `400` error response of `email.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.identities.create` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.identities.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.identities.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.identities.verify` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.identities.delete` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.create` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.delete` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.batchAdd` changed from `application/json` to `application/problem+json`.
    - `400` error response of `email.suppressions.batchRemove` changed from `application/json` to `application/problem+json`.
    - `400` error response of `files.list` changed from `application/json` to `application/problem+json`.
    - `400` error response of `files.get` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.subscribe` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.unsubscribe` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.identify` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.send` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.topics.subscribe` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.topics.unsubscribe` changed from `application/json` to `application/problem+json`.
    - `400` error response of `pushNotifications.topics.list` changed from `application/json` to `application/problem+json`.

### Features

* **api:** add property checkout_session.created_at (+17 more changes) ([fc5b017](https://github.com/withzeusai/hercules-sdk-typescript/commit/fc5b0176d35b2753a9f55435d8604a3486a3a6d6))
* **api:** add property identity.updated_at ([8c88d34](https://github.com/withzeusai/hercules-sdk-typescript/commit/8c88d340b7e4b4ba7e37acc1157ffc1152671cc9))
* **api:** update SDK surface (140 changes) ([843f043](https://github.com/withzeusai/hercules-sdk-typescript/commit/843f043ae801a18ce3d1ef9a35cdc82bf81a577b))
* **api:** update SDK surface (2 changes) ([ce8fc02](https://github.com/withzeusai/hercules-sdk-typescript/commit/ce8fc02d77abcbf37e19e604700b5ce5beaa49dd))
* **api:** update SDK surface (2 changes) ([6665a2e](https://github.com/withzeusai/hercules-sdk-typescript/commit/6665a2ede62fe2ed21f8d9785e8ee7c8f739de62))
* **api:** update SDK surface (24 changes) ([aaee9eb](https://github.com/withzeusai/hercules-sdk-typescript/commit/aaee9eb2d7b2baa533ae424f5d72dd030d3ccca6))


### Chores

* **api:** regenerate SDK ([1312d4f](https://github.com/withzeusai/hercules-sdk-typescript/commit/1312d4f4ef68b798e7fcd81ccc7b9903179a80c1))
* **api:** update generated SDK content ([609b7ea](https://github.com/withzeusai/hercules-sdk-typescript/commit/609b7eae34ddc5676859b44dcfc14d377c9e4659))
* **api:** update generated SDK content ([42d97df](https://github.com/withzeusai/hercules-sdk-typescript/commit/42d97df8985dbcbbd4f618b4a9d30d17cc109035))
* **api:** update generated SDK content ([878316b](https://github.com/withzeusai/hercules-sdk-typescript/commit/878316b7a5f1971e3fee8364f1ffb6982a5fab88))
* **api:** update generated SDK content ([51367ca](https://github.com/withzeusai/hercules-sdk-typescript/commit/51367ca3eb68b960eff5e81f336dda1e8debfec4))
* **api:** update generated SDK content ([a322828](https://github.com/withzeusai/hercules-sdk-typescript/commit/a322828aaadd922a8a2aa04e8624356169b06797))

## [1.18.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.17.0...v1.18.0) (2026-11-19)


### ⚠ BREAKING CHANGES

* **api:** 101 breaking changes to the SDK surface.
    - Removed operation `content.collections.list` (`GET /v1/content/collections`).
    - Removed operation `content.collections.get` (`GET /v1/content/collections/{collection_id}`).
    - Removed operation `content.collections.create` (`POST /v1/content/collections`).
    - Removed operation `content.collections.update` (`PATCH /v1/content/collections/{collection_id}`).
    - Removed operation `content.collections.archive` (`DELETE /v1/content/collections/{collection_id}`).
    - Removed operation `content.collections.fields.create` (`POST /v1/content/collections/{collection_id}/fields`).
    - Removed operation `content.collections.fields.update` (`PATCH /v1/content/collections/{collection_id}/fields/{field_id}`).
    - Removed operation `content.collections.fields.delete` (`DELETE /v1/content/collections/{collection_id}/fields/{field_id}`).
    - Removed operation `content.entries.list` (`GET /v1/content/entries`).
    - Removed operation `content.entries.get` (`GET /v1/content/entries/{entry_id}`).
    - Removed operation `content.entries.create` (`POST /v1/content/entries`).
    - Removed operation `content.entries.update` (`PATCH /v1/content/entries/{entry_id}`).
    - Removed operation `content.entries.archive` (`DELETE /v1/content/entries/{entry_id}`).
    - Removed operation `content.entries.publish` (`POST /v1/content/entries/{entry_id}/publish`).
    - Removed operation `content.entries.unpublish` (`POST /v1/content/entries/{entry_id}/unpublish`).
    - Removed operation `content.assets.list` (`GET /v1/content/assets`).
    - Removed operation `content.assets.get` (`GET /v1/content/assets/{asset_id}`).
    - Removed operation `content.assets.create` (`POST /v1/content/assets`).
    - Removed operation `content.assets.update` (`PATCH /v1/content/assets/{asset_id}`).
    - Removed operation `content.assets.delete` (`DELETE /v1/content/assets/{asset_id}`).
    - Removed operation `content.assets.publish` (`POST /v1/content/assets/{asset_id}/publish`).
    - Removed operation `content.locales.list` (`GET /v1/content/locales`).
    - Removed operation `content.locales.get` (`GET /v1/content/locales/{locale_code}`).
    - Removed operation `content.locales.create` (`POST /v1/content/locales`).
    - Removed operation `content.locales.update` (`PATCH /v1/content/locales/{locale_code}`).
    - Removed operation `content.locales.delete` (`DELETE /v1/content/locales/{locale_code}`).
    - Removed operation `content.releases.list` (`GET /v1/content/releases`).
    - Removed operation `content.releases.get` (`GET /v1/content/releases/{release_id}`).
    - Removed operation `content.releases.create` (`POST /v1/content/releases`).
    - Removed operation `content.releases.update` (`PATCH /v1/content/releases/{release_id}`).
    - Removed operation `content.releases.delete` (`DELETE /v1/content/releases/{release_id}`).
    - Removed operation `content.releases.publish` (`POST /v1/content/releases/{release_id}/publish`).
    - Removed operation `content.releases.schedule` (`POST /v1/content/releases/{release_id}/schedule`).
    - Removed operation `content.releases.items.add` (`POST /v1/content/releases/{release_id}/items`).
    - Removed operation `content.releases.items.remove` (`DELETE /v1/content/releases/{release_id}/items/{item_id}`).
    - Property `commerce_cancel_response.canceled_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `coupon.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `coupon.redeem_by` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `customer.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `create_commerce_customer_request.email` validation changed (`pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `commerce_customer_details.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `update_commerce_customer_request.email` validation changed (`pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `entitlement_grant.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `entitlement_grant.expires_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `entitlement_grant.revoked_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `feature.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `commerce_resource.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `product.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `variant.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `create_commerce_product_response.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `domain.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `domain.updated` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `purchased_domain.registered_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `purchased_domain.expires_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `purchased_domain.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `purchased_domain.updated` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `email_identity_warning.code` type changed from `enum(dmarc_unaligned | dmarc_public_domain)` to `enum(dmarc_unaligned | dmarc_public_domain | dmarc_missing)`.
    - Property `identity.created_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Schema `create_email_identity_request` validation changed (`0.value.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `suppression.created_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `create_email_suppression_request.email` validation changed (`pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `batch_add_email_suppressions_request.emails` validation changed (`items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `batch_remove_email_suppressions_request.emails` validation changed (`items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `send_email_request.to` validation changed (`0.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`, `1.items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `send_email_request.cc` validation changed (`0.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`, `1.items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `send_email_request.bcc` validation changed (`0.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`, `1.items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `send_email_request.reply_to` validation changed (`0.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`, `1.items.pattern` `^(?!\.)(?!.*\.\.)([A-Za-z0-9_'+\-\.]*)[A-Za-z0-9_+-]@([A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$` → `^(?:[A-Za-z0-9_'+\-]+\.)*[A-Za-z0-9_'+\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\-]*\.)+[A-Za-z]{2,}$`).
    - Property `email.last_event` shape changed (`enum(sent | delivered | opened | …) | null`).
    - Property `email.created_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `detailed_email.last_event` shape changed (`enum(sent | delivered | opened | …) | null`).
    - Property `detailed_email.created_at` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `file.created` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Property `file.updated` validation changed (`pattern` `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d(?::[0-5]\d(?:\.\d+)?)?(?:Z))$` → `^(?:(?:\d\d[2468][048]|\d\d[13579][26]|\d\d0[48]|[02468][048]00|[13579][26]00)-02-29|\d{4}-(?:(?:0[13578]|1[02])-(?:0[1-9]|[12]\d|3[01])|(?:0[469]|11)-(?:0[1-9]|[12]\d|30)|(?:02)-(?:0[1-9]|1\d|2[0-8])))T(?:(?:[01]\d|2[0-3]):[0-5]\d:[0-5]\d(?:\.\d+)?(?:Z))$`).
    - Removed schema `content_field_validation`.
    - Removed schema `field`.
    - Removed schema `collection`.
    - Removed schema `list_content_collections_response`.
    - Removed schema `create_content_field_request`.
    - Removed schema `create_content_collection_request`.
    - Removed schema `update_content_collection_request`.
    - Removed schema `update_content_field_request`.
    - Removed schema `entry`.
    - Removed schema `list_content_entries_response`.
    - Removed schema `create_content_entry_request`.
    - Removed schema `update_content_entry_request`.
    - Removed schema `publish_content_entry_request`.
    - Removed schema `asset`.
    - Removed schema `list_content_assets_response`.
    - Removed schema `create_content_asset_request`.
    - Removed schema `update_content_asset_request`.
    - Removed schema `locale`.
    - Removed schema `list_content_locales_response`.
    - Removed schema `create_content_locale_request`.
    - Removed schema `update_content_locale_request`.
    - Removed schema `release_item`.
    - Removed schema `release`.
    - Removed schema `list_content_releases_response`.
    - Removed schema `create_content_release_request`.
    - Removed schema `update_content_release_request`.
    - Removed schema `add_content_release_item_request`.
    - Removed schema `schedule_content_release_request`.

### Features

* **api:** update SDK surface (170 changes) ([211059b](https://github.com/withzeusai/hercules-sdk-typescript/commit/211059b9415c14e08369b85d7212f06ddec828b9))


### Chores

* **api:** regenerate SDK ([aff5177](https://github.com/withzeusai/hercules-sdk-typescript/commit/aff51773784a9f7f3bd09af0f2e2a8bbb2761e6f))
* **api:** regenerate SDK ([552a444](https://github.com/withzeusai/hercules-sdk-typescript/commit/552a4448f81b2f6b3867146482faf2a9e1134087))
* **api:** update generated SDK content ([d7052c6](https://github.com/withzeusai/hercules-sdk-typescript/commit/d7052c6cf91528cd6fb97f6220c26619e942f212))
* **api:** update generated SDK content ([14b37a9](https://github.com/withzeusai/hercules-sdk-typescript/commit/14b37a96977d39d31ae47db8486d03fb8fb0932c))
* release 1.18.0 ([e087275](https://github.com/withzeusai/hercules-sdk-typescript/commit/e0872756bdbfb22dbd13293ee90e02505b0de39f))

## [1.17.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.16.0...v1.17.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* **api:** 134 breaking changes to the SDK surface.
    - query param `connection_id` on `connectors.credentials` is now required.
    - Body field `connection_id` on `connectors.request` is now required.
    - Removed operation `analytics.query` (`POST /v1/analytics/query`).
    - Removed operation `analytics.listTables` (`GET /v1/analytics/tables`).
    - Removed operation `analytics.status` (`GET /v1/analytics/status`).
    - Removed operation `iam.invitations.accept` (`POST /v1/iam/invitations/accept`).
    - Removed operation `iam.tenants.list` (`GET /v1/iam/tenants`).
    - Removed operation `iam.tenants.create` (`POST /v1/iam/tenants`).
    - Removed operation `iam.tenants.get` (`GET /v1/iam/tenants/{tenant_id}`).
    - Removed operation `iam.tenants.update` (`PATCH /v1/iam/tenants/{tenant_id}`).
    - Removed operation `iam.tenants.archive` (`POST /v1/iam/tenants/{tenant_id}/archive`).
    - Removed operation `iam.tenants.unarchive` (`POST /v1/iam/tenants/{tenant_id}/unarchive`).
    - Removed operation `iam.tenants.evaluateAccess` (`POST /v1/iam/tenants/{tenant_id}/evaluate-access`).
    - Removed operation `iam.tenants.createInvitation` (`POST /v1/iam/tenants/{tenant_id}/invitations`).
    - Removed operation `iam.tenants.listRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/role-assignments`).
    - Removed operation `iam.tenants.listResourceRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.members.create` (`POST /v1/iam/tenants/{tenant_id}/members`).
    - Removed operation `iam.tenants.members.list` (`GET /v1/iam/tenants/{tenant_id}/members`).
    - Removed operation `iam.tenants.members.get` (`GET /v1/iam/tenants/{tenant_id}/members/{membership_id}`).
    - Removed operation `iam.tenants.members.updateStatus` (`PATCH /v1/iam/tenants/{tenant_id}/members/{membership_id}`).
    - Removed operation `iam.tenants.members.remove` (`DELETE /v1/iam/tenants/{tenant_id}/members/{membership_id}`).
    - Removed operation `iam.tenants.members.assignRole` (`POST /v1/iam/tenants/{tenant_id}/members/{membership_id}/role-assignments`).
    - Removed operation `iam.tenants.members.replaceRoles` (`PUT /v1/iam/tenants/{tenant_id}/members/{membership_id}/role-assignments`).
    - Removed operation `iam.tenants.members.unassignRole` (`DELETE /v1/iam/tenants/{tenant_id}/members/{membership_id}/role-assignments/{assignment_id}`).
    - Removed operation `iam.tenants.members.listRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/members/{membership_id}/role-assignments`).
    - Removed operation `iam.tenants.members.assignResourceRole` (`POST /v1/iam/tenants/{tenant_id}/members/{membership_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.members.replaceResourceRoles` (`PUT /v1/iam/tenants/{tenant_id}/members/{membership_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.members.unassignResourceRole` (`DELETE /v1/iam/tenants/{tenant_id}/members/{membership_id}/resource-role-assignments/{assignment_id}`).
    - Removed operation `iam.tenants.members.listResourceRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/members/{membership_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.groups.create` (`POST /v1/iam/tenants/{tenant_id}/groups`).
    - Removed operation `iam.tenants.groups.list` (`GET /v1/iam/tenants/{tenant_id}/groups`).
    - Removed operation `iam.tenants.groups.get` (`GET /v1/iam/tenants/{tenant_id}/groups/{group_id}`).
    - Removed operation `iam.tenants.groups.update` (`PATCH /v1/iam/tenants/{tenant_id}/groups/{group_id}`).
    - Removed operation `iam.tenants.groups.delete` (`DELETE /v1/iam/tenants/{tenant_id}/groups/{group_id}`).
    - Removed operation `iam.tenants.groups.archive` (`POST /v1/iam/tenants/{tenant_id}/groups/{group_id}/archive`).
    - Removed operation `iam.tenants.groups.unarchive` (`POST /v1/iam/tenants/{tenant_id}/groups/{group_id}/unarchive`).
    - Removed operation `iam.tenants.groups.assignRole` (`POST /v1/iam/tenants/{tenant_id}/groups/{group_id}/role-assignments`).
    - Removed operation `iam.tenants.groups.unassignRole` (`DELETE /v1/iam/tenants/{tenant_id}/groups/{group_id}/role-assignments/{assignment_id}`).
    - Removed operation `iam.tenants.groups.listRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/groups/{group_id}/role-assignments`).
    - Removed operation `iam.tenants.groups.assignResourceRole` (`POST /v1/iam/tenants/{tenant_id}/groups/{group_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.groups.unassignResourceRole` (`DELETE /v1/iam/tenants/{tenant_id}/groups/{group_id}/resource-role-assignments/{assignment_id}`).
    - Removed operation `iam.tenants.groups.listResourceRoleAssignments` (`GET /v1/iam/tenants/{tenant_id}/groups/{group_id}/resource-role-assignments`).
    - Removed operation `iam.tenants.groups.members.add` (`PUT /v1/iam/tenants/{tenant_id}/groups/{group_id}/members/{membership_id}`).
    - Removed operation `iam.tenants.groups.members.list` (`GET /v1/iam/tenants/{tenant_id}/groups/{group_id}/members`).
    - Removed operation `iam.tenants.groups.members.remove` (`DELETE /v1/iam/tenants/{tenant_id}/groups/{group_id}/members/{membership_id}`).
    - Removed operation `iam.tenants.roles.create` (`POST /v1/iam/tenants/{tenant_id}/roles`).
    - Removed operation `iam.tenants.roles.list` (`GET /v1/iam/tenants/{tenant_id}/roles`).
    - Removed operation `iam.tenants.roles.get` (`GET /v1/iam/tenants/{tenant_id}/roles/{role_id}`).
    - Removed operation `iam.tenants.roles.update` (`PATCH /v1/iam/tenants/{tenant_id}/roles/{role_id}`).
    - Removed operation `iam.tenants.roles.delete` (`DELETE /v1/iam/tenants/{tenant_id}/roles/{role_id}`).
    - Removed operation `iam.tenants.accessRules.list` (`GET /v1/iam/tenants/{tenant_id}/access-rules`).
    - Removed operation `iam.tenants.accessRules.create` (`POST /v1/iam/tenants/{tenant_id}/access-rules`).
    - Removed operation `iam.tenants.accessRules.archive` (`POST /v1/iam/tenants/{tenant_id}/access-rules/{rule_id}/archive`).
    - Removed operation `iam.tenants.auditEvents.list` (`GET /v1/iam/tenants/{tenant_id}/audit-events`).
    - Removed operation `iam.tenants.invitations.list` (`GET /v1/iam/tenants/{tenant_id}/invitations`).
    - Removed operation `iam.tenants.invitations.revoke` (`DELETE /v1/iam/tenants/{tenant_id}/invitations/{invitation_id}`).
    - Property `checkout_session.amount_total` type changed from `integer | null` to `integer | null`.
    - Property `commerce_checkout_line_item.quantity` type changed from `integer` to `integer`.
    - Property `commerce_checkout_request.trial_period_days` type changed from `integer` to `integer`.
    - Property `coupon.amount_off` type changed from `integer | null` to `integer | null`.
    - Property `coupon.duration_in_months` type changed from `integer | null` to `integer | null`.
    - Property `coupon.max_redemptions` type changed from `integer | null` to `integer | null`.
    - Property `coupon.times_redeemed` type changed from `integer` to `integer`.
    - Property `commerce_recurring.interval_count` type changed from `integer` to `integer`.
    - Property `variant.unit_amount` type changed from `integer` to `integer`.
    - Property `commerce_media_input.display_order` type changed from `integer` to `integer`.
    - Property `create_commerce_product_variant_input.unit_amount` type changed from `integer` to `integer`.
    - Property `create_commerce_product_variant_request.unit_amount` type changed from `integer` to `integer`.
    - Removed required property `connector_credentials_response.delivery_mode`.
    - Property `connector_request_body.connection_id` is now required.
    - Property `field.display_order` type changed from `integer` to `integer`.
    - Property `collection.version` type changed from `integer` to `integer`.
    - Property `create_content_field_request.display_order` type changed from `integer` to `integer`.
    - Property `update_content_field_request.display_order` type changed from `integer` to `integer`.
    - Property `entry.version` type changed from `integer` to `integer`.
    - Property `update_content_entry_request.version` type changed from `integer` to `integer`.
    - Property `asset.size` type changed from `integer` to `integer`.
    - Property `asset.width` type changed from `integer | null` to `integer | null`.
    - Property `asset.height` type changed from `integer | null` to `integer | null`.
    - Property `create_content_asset_request.size` type changed from `integer` to `integer`.
    - Property `create_content_asset_request.width` type changed from `integer` to `integer`.
    - Property `create_content_asset_request.height` type changed from `integer` to `integer`.
    - Property `purchased_domain.years` type changed from `integer` to `integer`.
    - Added required property `email_identity_receiving.recipients`.
    - Property `email_identity_receiving.records` type changed from `Array<object>` to `Array<object>`.
    - Property `identity.verification_records` type changed from `Array<object> | null` to `Array<object> | null`.
    - Property `send_email_request.tags` type changed from `Array<object>` to `Array<object>`.
    - Property `file.size` type changed from `integer` to `integer`.
    - Removed schema `iam_convex_source_data`.
    - Removed schema `iam_problem_code`.
    - Removed schema `iam_problem_details`.
    - Removed schema `iam_problem`.
    - Removed schema `iam_role_id_reference`.
    - Removed schema `iam_role_key_reference`.
    - Removed schema `iam_role_reference`.
    - Removed schema `iam_tenant_create_request`.
    - Removed schema `iam_tenant`.
    - Removed schema `iam_member_role_assignment_item`.
    - Removed schema `iam_resource_type_id_reference`.
    - Removed schema `iam_resource_type_key_reference`.
    - Removed schema `iam_resource_type_reference`.
    - Removed schema `iam_member`.
    - Removed schema `iam_member_role_assignment`.
    - Removed schema `iam_member_resource_role_assignment`.
    - Removed schema `iam_group`.
    - Removed schema `iam_group_member`.
    - Removed schema `iam_group_role_assignment`.
    - Removed schema `iam_group_resource_role_assignment`.
    - Removed schema `iam_role_permission_ref`.
    - Removed schema `iam_role`.
    - Removed schema `iam_role_permission_detail`.
    - Removed schema `iam_role_detail`.
    - Removed schema `iam_role_assignment_member_subject`.
    - Removed schema `iam_role_assignment_group_subject`.
    - Removed schema `iam_role_assignment`.
    - Removed schema `iam_resource_role_assignment_member_subject`.
    - Removed schema `iam_resource_role_assignment_group_subject`.
    - Removed schema `iam_resource_role_assignment`.
    - Removed schema `iam_invitation_email_constraint`.
    - Removed schema `iam_invitation_domain_constraint`.
    - Removed schema `iam_invitation_constraint`.
    - Removed schema `iam_invitation_delivery`.
    - Removed schema `iam_invitation`.
    - Removed schema `iam_access_rule_email_subject`.
    - Removed schema `iam_access_rule_domain_subject`.
    - Removed schema `iam_access_rule_subject`.
    - Removed schema `iam_access_rule`.
    - Removed schema `iam_audit_event`.
    - Removed schema `analytics_column`.
    - Removed schema `analytics_query_stats`.
    - Removed schema `query_response`.
    - Removed schema `table`.
    - Removed schema `analytics_tables_response`.
    - Removed schema `status`.

### Features

* **api:** update SDK surface (136 changes) ([49b8325](https://github.com/withzeusai/hercules-sdk-typescript/commit/49b8325a2fad562978d82d34752eb9552df31fa4))


### Chores

* release 1.17.0 ([f13ae08](https://github.com/withzeusai/hercules-sdk-typescript/commit/f13ae08989d22fb8b3d2ca0b46572453d97b18cc))
* release 1.17.0 ([7144ca3](https://github.com/withzeusai/hercules-sdk-typescript/commit/7144ca31131e526c0d1d434d5b5b6f07f9037ec3))

## [1.16.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.13...v1.16.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* **api:** 14 breaking changes to the SDK surface.
    - Operation `iam.tenants.list` is no longer paginated.
    - Operation `iam.tenants.listRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.listResourceRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.members.list` is no longer paginated.
    - Operation `iam.tenants.members.listRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.members.listResourceRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.groups.list` is no longer paginated.
    - Operation `iam.tenants.groups.listRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.groups.listResourceRoleAssignments` is no longer paginated.
    - Operation `iam.tenants.groups.members.list` is no longer paginated.
    - Operation `iam.tenants.roles.list` is no longer paginated.
    - Operation `iam.tenants.accessRules.list` is no longer paginated.
    - Operation `iam.tenants.auditEvents.list` is no longer paginated.
    - Operation `iam.tenants.invitations.list` is no longer paginated.

### Features

* **api:** initial SDK generation ([3e9d607](https://github.com/withzeusai/hercules-sdk-typescript/commit/3e9d6078794e7215497975aa8f798af9ef9247b7))
* **api:** remove pagination of iam.tenants.list (+13 more changes) ([efaf25f](https://github.com/withzeusai/hercules-sdk-typescript/commit/efaf25fafcbe153291822e66087f7fe68a6d3bf2))


### Bug Fixes

* **deps:** patch high-severity dependency alerts ([#66](https://github.com/withzeusai/hercules-sdk-typescript/issues/66)) ([e0adea8](https://github.com/withzeusai/hercules-sdk-typescript/commit/e0adea81a185849b0bb7ec73905b458c60a6cefb))
* **deps:** patch js-yaml merge processing limits ([#70](https://github.com/withzeusai/hercules-sdk-typescript/issues/70)) ([8c6af98](https://github.com/withzeusai/hercules-sdk-typescript/commit/8c6af98528b67ed665cfc696aa3bb9b59729b7a1))
* **deps:** patch MCP Hono vulnerabilities ([#69](https://github.com/withzeusai/hercules-sdk-typescript/issues/69)) ([d1e7567](https://github.com/withzeusai/hercules-sdk-typescript/commit/d1e75672842088b59b4d3ef19c8ba9eaa9d008dd))
* **deps:** patch SDK security findings ([976c410](https://github.com/withzeusai/hercules-sdk-typescript/commit/976c410eb7c3ecb77763ca4868671d896b8db048))
* **sdk:** patch qs and use native CI checks ([#65](https://github.com/withzeusai/hercules-sdk-typescript/issues/65)) ([d95cde7](https://github.com/withzeusai/hercules-sdk-typescript/commit/d95cde72040a0c1ffe0f22f394fce843987d952f))


### Chores

* **api:** update generated SDK content ([ab6d223](https://github.com/withzeusai/hercules-sdk-typescript/commit/ab6d22316202815a897248d28c07c3891e7defae))
* release 1.16.0 ([67b0146](https://github.com/withzeusai/hercules-sdk-typescript/commit/67b01463f85bd6d4afd15d68a6bdf3c0f8f6077b))
* release 1.16.0 ([5eac226](https://github.com/withzeusai/hercules-sdk-typescript/commit/5eac2260adb2096d06858170876db550731f79ed))

## 1.15.13 (2026-07-10)

Full Changelog: [v1.15.12...v1.15.13](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.12...v1.15.13)

### Features

* **api:** update api ([0c6f777](https://github.com/withzeusai/hercules-sdk-typescript/commit/0c6f77781c915f6264252ce8a178f680158ad59e))

## 1.15.12 (2026-07-08)

Full Changelog: [v1.15.11...v1.15.12](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.11...v1.15.12)

### Features

* **api:** update api ([22e708e](https://github.com/withzeusai/hercules-sdk-typescript/commit/22e708ebc21ecf7617465157a55cdd626e223c10))
* **api:** update api ([5e09aaa](https://github.com/withzeusai/hercules-sdk-typescript/commit/5e09aaac4504eed0f82d6c909005304ed89d2bcf))

## 1.15.11 (2026-07-07)

Full Changelog: [v1.15.10...v1.15.11](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.10...v1.15.11)

### Features

* **api:** update api ([489ef35](https://github.com/withzeusai/hercules-sdk-typescript/commit/489ef35cc1fe35c85afe24085bb5e036d3bc8609))
* **api:** update api ([6855e58](https://github.com/withzeusai/hercules-sdk-typescript/commit/6855e583df7d2239cbb94151f8f1723fa33f86cd))

## 1.15.10 (2026-07-04)

Full Changelog: [v1.15.9...v1.15.10](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.9...v1.15.10)

### Features

* **api:** update api ([69dfea8](https://github.com/withzeusai/hercules-sdk-typescript/commit/69dfea8fe42a62904482ab09a45156ac1140353e))

## 1.15.9 (2026-07-03)

Full Changelog: [v1.15.8...v1.15.9](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.8...v1.15.9)

### Features

* **api:** update api ([57c1c55](https://github.com/withzeusai/hercules-sdk-typescript/commit/57c1c551dbe7b97ebcb08595c99bec1a0a95c191))

## 1.15.8 (2026-07-03)

Full Changelog: [v1.15.7...v1.15.8](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.7...v1.15.8)

### Features

* **api:** update api ([c0cece9](https://github.com/withzeusai/hercules-sdk-typescript/commit/c0cece9b4b8c0c70518e596873d94f3a66d54995))
* **api:** update api ([c114780](https://github.com/withzeusai/hercules-sdk-typescript/commit/c114780a42f4d0ffae19680318f27ee88f3ab8e4))

## 1.15.7 (2026-06-26)

Full Changelog: [v1.15.6...v1.15.7](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.6...v1.15.7)

### Features

* **api:** update api ([f8a4916](https://github.com/withzeusai/hercules-sdk-typescript/commit/f8a491604a5ac44f4a9d30c24618b0d3cee579df))

## 1.15.6 (2026-06-26)

Full Changelog: [v1.15.5...v1.15.6](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.5...v1.15.6)

### Features

* **api:** update api ([5a2dea5](https://github.com/withzeusai/hercules-sdk-typescript/commit/5a2dea502e813e6574d4e923e78da55d1a577df6))
* **api:** update api ([4aada08](https://github.com/withzeusai/hercules-sdk-typescript/commit/4aada08bf28fdbd4a389f9a119a9bc22d27bed4a))
* **api:** update api ([6c6f21d](https://github.com/withzeusai/hercules-sdk-typescript/commit/6c6f21d5c84882a8c8c09dc7d65bc836a2c8a282))

## 1.15.5 (2026-06-25)

Full Changelog: [v1.15.4...v1.15.5](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.4...v1.15.5)

### Features

* **api:** update api ([3b50587](https://github.com/withzeusai/hercules-sdk-typescript/commit/3b505873350599a654f4c9d5db83e1f89cbc38a1))

## 1.15.4 (2026-06-25)

Full Changelog: [v1.15.3...v1.15.4](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.3...v1.15.4)

### Features

* **api:** update api ([80c3092](https://github.com/withzeusai/hercules-sdk-typescript/commit/80c3092aa2aef0f48cd0e9e70d1ed95a1c704a30))

## 1.15.3 (2026-06-25)

Full Changelog: [v1.15.2...v1.15.3](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.2...v1.15.3)

### Features

* **api:** update api ([4c068ab](https://github.com/withzeusai/hercules-sdk-typescript/commit/4c068abba3e808c2fc6ee469a446a49c63995c47))

## 1.15.2 (2026-06-24)

Full Changelog: [v1.15.1...v1.15.2](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.1...v1.15.2)

### Features

* **api:** update api ([971767b](https://github.com/withzeusai/hercules-sdk-typescript/commit/971767bf817738fb24ebf8388b6abf0ac8051804))
* **api:** update api ([7ca6ca7](https://github.com/withzeusai/hercules-sdk-typescript/commit/7ca6ca73c27ba5a1f54855910c7edae193507f0d))
* **api:** update api ([ae0f717](https://github.com/withzeusai/hercules-sdk-typescript/commit/ae0f71742fae4aa498cb2cd94018d992b5a5015d))

## 1.15.1 (2026-06-23)

Full Changelog: [v1.15.0...v1.15.1](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.15.0...v1.15.1)

### Features

* **api:** update api ([a3de63d](https://github.com/withzeusai/hercules-sdk-typescript/commit/a3de63d6667f296424c15c191de5203f9d20071c))
* **api:** update api ([b0487bb](https://github.com/withzeusai/hercules-sdk-typescript/commit/b0487bbbda9422c0c855b294c9269a12a73c67bf))

## 1.15.0 (2026-06-16)

Full Changelog: [v1.14.5...v1.15.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.5...v1.15.0)

### Features

* **api:** update api ([1472eb8](https://github.com/withzeusai/hercules-sdk-typescript/commit/1472eb8484a5f4f3145050ea8f564af7bf40362a))
* **api:** update api ([64c8bca](https://github.com/withzeusai/hercules-sdk-typescript/commit/64c8bca910f2590ea5a5f025b4e22bad380bb134))
* **api:** update api ([d3111ac](https://github.com/withzeusai/hercules-sdk-typescript/commit/d3111aca3ee0a9d700c19f818674472645db56db))
* **api:** update api ([b5f47f3](https://github.com/withzeusai/hercules-sdk-typescript/commit/b5f47f38574b66232f3a07e62aa3b7c51945f7f7))
* **api:** update api ([b802933](https://github.com/withzeusai/hercules-sdk-typescript/commit/b80293329de140abfbf0a6da3aa196f9dc4a141a))
* **api:** update api ([fbf0a84](https://github.com/withzeusai/hercules-sdk-typescript/commit/fbf0a84e39458f36be7686ea7bdc50d0325c2aed))
* **api:** update api ([23f34f1](https://github.com/withzeusai/hercules-sdk-typescript/commit/23f34f16e047775da3cf3c2aa39a2c2fbb670b77))
* support setting headers via env ([c634682](https://github.com/withzeusai/hercules-sdk-typescript/commit/c634682a4d6c0595a45316aaec5984bdef37b9d1))


### Bug Fixes

* **client:** send content-type header for requests with an omitted optional body ([c7d4ef2](https://github.com/withzeusai/hercules-sdk-typescript/commit/c7d4ef25e8b7b513b4c5aa4e1ab1923cb33ecb51))
* **lint:** upgrade attw to 0.18.3 to fix tarball gunzip crash ([6e9b54c](https://github.com/withzeusai/hercules-sdk-typescript/commit/6e9b54ca47cc4712432fd09f97aa0d95d6ff25f3))
* **typescript:** upgrade tsc-multi so that it works with Node 26 ([97b783b](https://github.com/withzeusai/hercules-sdk-typescript/commit/97b783b9df888dad71ed7b0c2f386866d1f74b1c))


### Chores

* avoid formatting file that gets changed during releases ([a36bf78](https://github.com/withzeusai/hercules-sdk-typescript/commit/a36bf78b49df8f9358d271078fc63f67df1621c9))
* avoid formatting jsr.json which gets rewritten during releases ([9377fba](https://github.com/withzeusai/hercules-sdk-typescript/commit/9377fba2e1ac352cd586ab0b0854f22497172c05))
* **format:** run eslint and prettier separately ([a327f54](https://github.com/withzeusai/hercules-sdk-typescript/commit/a327f549a324e96d7debce32ba5c9d7168803d88))
* **formatter:** run prettier and eslint separately ([544ea30](https://github.com/withzeusai/hercules-sdk-typescript/commit/544ea30fd057faa2fc1426b9b14f79137d704304))
* **internal:** codegen related update ([f3c54de](https://github.com/withzeusai/hercules-sdk-typescript/commit/f3c54def71225b4a4b867d444491a5c2c47b88dd))
* **internal:** more robust bootstrap script ([4563dc6](https://github.com/withzeusai/hercules-sdk-typescript/commit/4563dc684ddc1f1029c7847f9bb745d98f2227c0))
* redact api-key headers in debug logs ([70e2d42](https://github.com/withzeusai/hercules-sdk-typescript/commit/70e2d427b5d5532b2ae552432fd56cb957400eb1))
* restructure docs search code ([79decf3](https://github.com/withzeusai/hercules-sdk-typescript/commit/79decf382669526a7ab8fcbeb8b715ea6d83cd37))
* **tests:** remove redundant File import ([fcfad52](https://github.com/withzeusai/hercules-sdk-typescript/commit/fcfad520aa4b307dcecc5d74382d05f00acd95ac))


### Build System

* **deps:** bump hono from 4.12.12 to 4.12.21 ([#40](https://github.com/withzeusai/hercules-sdk-typescript/issues/40)) ([312ebe1](https://github.com/withzeusai/hercules-sdk-typescript/commit/312ebe1507920674c615139c26994e7797f6ef97))
* **deps:** bump qs from 6.14.2 to 6.15.2 ([#39](https://github.com/withzeusai/hercules-sdk-typescript/issues/39)) ([ee72342](https://github.com/withzeusai/hercules-sdk-typescript/commit/ee723425e0a16b04864df47539ed537b2199dcaa))

## 1.14.5 (2026-04-10)

Full Changelog: [v1.14.4...v1.14.5](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.4...v1.14.5)

### Features

* **api:** update api ([ae364a6](https://github.com/withzeusai/hercules-sdk-typescript/commit/ae364a6e16beb5acd06adb0eb510a2c46f0d949f))


### Bug Fixes

* **internal:** gitignore generated `oidc` dir ([7fd7b6b](https://github.com/withzeusai/hercules-sdk-typescript/commit/7fd7b6b40a02e4c4fb50ab2e37cba2e4539c2bcc))


### Chores

* **ci:** escape input path in publish-npm workflow ([36d63e8](https://github.com/withzeusai/hercules-sdk-typescript/commit/36d63e8a1cbcf3a206eeb573e196bbffd111335f))
* **ci:** skip lint on metadata-only changes ([b818be2](https://github.com/withzeusai/hercules-sdk-typescript/commit/b818be22859d26cede11e10bfda386101a70c8f8))
* **internal:** codegen related update ([52435d1](https://github.com/withzeusai/hercules-sdk-typescript/commit/52435d18f784615b93696751e6075403407ec48f))
* **internal:** fix MCP server import ordering ([ea7512d](https://github.com/withzeusai/hercules-sdk-typescript/commit/ea7512d1f45e98f2732bf009ecbb9b087251e6a2))
* **internal:** improve local docs search for MCP servers ([29b044a](https://github.com/withzeusai/hercules-sdk-typescript/commit/29b044afe68c0229a91b4cd6393b3f14ff432d6d))
* **internal:** improve local docs search for MCP servers ([12ca858](https://github.com/withzeusai/hercules-sdk-typescript/commit/12ca858d8256cf508417f08b4222ecd8e13a9463))
* **internal:** show error causes in MCP servers when running in local mode ([39040ba](https://github.com/withzeusai/hercules-sdk-typescript/commit/39040ba0e66b7ddd8b8fd57e2a14eb5ab8beafb3))
* **internal:** support custom-instructions-path flag in MCP servers ([a4059db](https://github.com/withzeusai/hercules-sdk-typescript/commit/a4059dbc6cf4e1bb892f6e146f6488d5ac45cfdc))
* **internal:** support local docs search in MCP servers ([70d1b6e](https://github.com/withzeusai/hercules-sdk-typescript/commit/70d1b6ecdedff080dc9983d6d9fa188795c4d15e))
* **internal:** support type annotations when running MCP in local execution mode ([31dcdcf](https://github.com/withzeusai/hercules-sdk-typescript/commit/31dcdcfc43918b2c3156463fbd97ba0071ec2589))
* **mcp-server:** add support for session id, forward client info ([05f1f1f](https://github.com/withzeusai/hercules-sdk-typescript/commit/05f1f1f44214e1981cd941f092e0c4c6692911df))
* **mcp-server:** increase local docs search result count from 5 to 10 ([4cdfb3f](https://github.com/withzeusai/hercules-sdk-typescript/commit/4cdfb3fe3fdcf6f7cb867bcba90fba380e9e90de))
* **mcp-server:** log client info ([53b9362](https://github.com/withzeusai/hercules-sdk-typescript/commit/53b936242cfa64cada976ce9dadaf8db0d8647e0))


### Build System

* **deps:** bump @hono/node-server from 1.19.11 to 1.19.13 ([#32](https://github.com/withzeusai/hercules-sdk-typescript/issues/32)) ([4e79764](https://github.com/withzeusai/hercules-sdk-typescript/commit/4e7976496d05092d9f8b681f89c97fe0a1f9532b))
* **deps:** bump hono from 4.12.5 to 4.12.12 ([#33](https://github.com/withzeusai/hercules-sdk-typescript/issues/33)) ([bfff542](https://github.com/withzeusai/hercules-sdk-typescript/commit/bfff542835c9c77c58c0592600ee1385e6834079))
* **deps:** bump qs from 6.14.1 to 6.14.2 ([#29](https://github.com/withzeusai/hercules-sdk-typescript/issues/29)) ([c7153b4](https://github.com/withzeusai/hercules-sdk-typescript/commit/c7153b4364272848d2caf07017bcb98efe84de5d))

## 1.14.4 (2026-03-24)

Full Changelog: [v1.14.3...v1.14.4](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.3...v1.14.4)

### ⚠ BREAKING CHANGES

* remove unused webhook params

### Features

* **api:** update api ([16de9ed](https://github.com/withzeusai/hercules-sdk-typescript/commit/16de9ed3a633d14eb162242be1f0019f99836351))
* **api:** update api ([20dc25d](https://github.com/withzeusai/hercules-sdk-typescript/commit/20dc25db37573c8c8940335171a70276fb0216ec))
* **api:** update api ([dae7c49](https://github.com/withzeusai/hercules-sdk-typescript/commit/dae7c49172396320e24dfbf6c628beb08ff52b02))
* **api:** update api ([2a0bcb4](https://github.com/withzeusai/hercules-sdk-typescript/commit/2a0bcb4b3ed2b2b44d7d489ac9a2a816361f44a5))
* **api:** update api ([8114c44](https://github.com/withzeusai/hercules-sdk-typescript/commit/8114c4419051b1dcbc366b1778ddc43642e00391))
* **api:** update api ([16502bb](https://github.com/withzeusai/hercules-sdk-typescript/commit/16502bb525bc202748984434e1a31e9d3ac2bf22))
* **mcp:** add an option to disable code tool ([4aa1d1b](https://github.com/withzeusai/hercules-sdk-typescript/commit/4aa1d1bf9b46837b54c6b65e64af58eb34e242a0))


### Bug Fixes

* **client:** preserve URL params already embedded in path ([bc885c5](https://github.com/withzeusai/hercules-sdk-typescript/commit/bc885c521b8891c21845d27c407d0d0615b4ddbe))
* **docs/contributing:** correct pnpm link command ([56295cc](https://github.com/withzeusai/hercules-sdk-typescript/commit/56295cc99d9cd43a26e6a4ebb2d67f786bead3c1))
* fix request delays for retrying to be more respectful of high requested delays ([b432d9a](https://github.com/withzeusai/hercules-sdk-typescript/commit/b432d9ad64054a0fbd8c15aaf21934d899af34fe))
* **mcp:** initialize SDK lazily to avoid failing the connection on init errors ([89db70c](https://github.com/withzeusai/hercules-sdk-typescript/commit/89db70ca95481aca21de66a826215c6387d5e9b7))
* **mcp:** update prompt ([de8af2e](https://github.com/withzeusai/hercules-sdk-typescript/commit/de8af2eaff3000724d088df7f32a677a29c44ac1))
* remove unused webhook params ([57536f5](https://github.com/withzeusai/hercules-sdk-typescript/commit/57536f52d5c5aff9727c39a5b904e8f425ed4d1a))


### Chores

* **ci:** skip uploading artifacts on stainless-internal branches ([a6bf8bf](https://github.com/withzeusai/hercules-sdk-typescript/commit/a6bf8bf25ec64c100de6225e8e6282d55ef6e80c))
* **internal/client:** fix form-urlencoded requests ([90dd45c](https://github.com/withzeusai/hercules-sdk-typescript/commit/90dd45cd5dba7d8d26c5838cceeb6c137239602b))
* **internal:** allow setting x-stainless-api-key header on mcp server requests ([f1e71fb](https://github.com/withzeusai/hercules-sdk-typescript/commit/f1e71fb205f159b24911ba3ca9ef65bf52de69a2))
* **internal:** cache fetch instruction calls in MCP server ([c91ac55](https://github.com/withzeusai/hercules-sdk-typescript/commit/c91ac555646c0125ef13067954cad6b408eb84b4))
* **internal:** codegen related update ([4474469](https://github.com/withzeusai/hercules-sdk-typescript/commit/44744694ef22b822d07f232c7362defebc2f5886))
* **internal:** codegen related update ([e26cbae](https://github.com/withzeusai/hercules-sdk-typescript/commit/e26cbae23c217857ab3bf1eee6913161cfa03d7e))
* **internal:** codegen related update ([1297a01](https://github.com/withzeusai/hercules-sdk-typescript/commit/1297a01efb47eaf083c80d30c47bb0986d360393))
* **internal:** codegen related update ([1d715d7](https://github.com/withzeusai/hercules-sdk-typescript/commit/1d715d7cb7b4393e865b23ce0a1c8953698aaaa1))
* **internal:** codegen related update ([f9e6f33](https://github.com/withzeusai/hercules-sdk-typescript/commit/f9e6f3346606ac0a2e0dffed0f70d2762aea2164))
* **internal:** codegen related update ([89e12d6](https://github.com/withzeusai/hercules-sdk-typescript/commit/89e12d68cc0f6336b9687354a5013a978287def1))
* **internal:** codegen related update ([688ca52](https://github.com/withzeusai/hercules-sdk-typescript/commit/688ca521f3abfdc72a3283cbe7671e90bfb630c1))
* **internal:** codegen related update ([eec02ac](https://github.com/withzeusai/hercules-sdk-typescript/commit/eec02ac7eb0f0e3544fe047738bd3c2b435c9d21))
* **internal:** codegen related update ([4b3393a](https://github.com/withzeusai/hercules-sdk-typescript/commit/4b3393abf9a87d62150ab463ca5d224e7f7d2196))
* **internal:** codegen related update ([440860e](https://github.com/withzeusai/hercules-sdk-typescript/commit/440860e813f8635dfdc3ce37052610ffd6dbc215))
* **internal:** codegen related update ([56a7697](https://github.com/withzeusai/hercules-sdk-typescript/commit/56a7697322283639f7db7cd7313681628eab7973))
* **internal:** codegen related update ([7edf6f4](https://github.com/withzeusai/hercules-sdk-typescript/commit/7edf6f4d2d090eb7d4fcf9d45b9ee7176c97a644))
* **internal:** codegen related update ([1e711ed](https://github.com/withzeusai/hercules-sdk-typescript/commit/1e711ed5a538d747f44b1a822e35e72cf78467e8))
* **internal:** codegen related update ([f42122b](https://github.com/withzeusai/hercules-sdk-typescript/commit/f42122b87dcf77e666b9f19581e6dfdaae9b13cd))
* **internal:** codegen related update ([46693a4](https://github.com/withzeusai/hercules-sdk-typescript/commit/46693a4ba0f6668cab4e0bda287bb444a1f135ef))
* **internal:** codegen related update ([2f997dc](https://github.com/withzeusai/hercules-sdk-typescript/commit/2f997dca957ee0f7185462c72770b8b759ccb0d5))
* **internal:** codegen related update ([ae0b122](https://github.com/withzeusai/hercules-sdk-typescript/commit/ae0b1224cefb09eb25cb388ddf4e9b5094d27cef))
* **internal:** codegen related update ([ce45cdb](https://github.com/withzeusai/hercules-sdk-typescript/commit/ce45cdb03a9059b6f99ca801578b0db73923fc37))
* **internal:** codegen related update ([32b2186](https://github.com/withzeusai/hercules-sdk-typescript/commit/32b218616fad81e34dad0d22c292d17fac7dd3ac))
* **internal:** codegen related update ([2e175d4](https://github.com/withzeusai/hercules-sdk-typescript/commit/2e175d4ed5640f3df60dea9f7abc40f23c19b760))
* **internal:** codegen related update ([0de7d27](https://github.com/withzeusai/hercules-sdk-typescript/commit/0de7d27fc3249d1a853dd52ddfca916b307ff573))
* **internal:** codegen related update ([552cc9d](https://github.com/withzeusai/hercules-sdk-typescript/commit/552cc9d4be2237ddeba6b48583db78be889dd632))
* **internal:** codegen related update ([4362d1b](https://github.com/withzeusai/hercules-sdk-typescript/commit/4362d1bb4f0747aad045a34e294dc1843f08154f))
* **internal:** codegen related update ([c7e9d51](https://github.com/withzeusai/hercules-sdk-typescript/commit/c7e9d51dcecdb7a62925feb8a5af52b572d896d3))
* **internal:** fix MCP Dockerfiles so they can be built without buildkit ([eb7da18](https://github.com/withzeusai/hercules-sdk-typescript/commit/eb7da189be68187b778823cafe59afde6903d61d))
* **internal:** fix MCP Dockerfiles so they can be built without buildkit ([a4afbee](https://github.com/withzeusai/hercules-sdk-typescript/commit/a4afbee1b4c6138673ccb616624e2393db9640d2))
* **internal:** fix MCP server imports ([9bc3f6a](https://github.com/withzeusai/hercules-sdk-typescript/commit/9bc3f6a23608bb65a0dc79fe3bccf58195d8eaa4))
* **internal:** fix MCP server TS errors that occur with required client options ([93a2455](https://github.com/withzeusai/hercules-sdk-typescript/commit/93a2455e3fbe617a1b888f35abef8c93b2f9c6b5))
* **internal:** improve layout of generated MCP server files ([58a545f](https://github.com/withzeusai/hercules-sdk-typescript/commit/58a545fa3d24580952b90521596226affbff80be))
* **internal:** improve reliability of MCP servers when using local code mode execution ([38d0b20](https://github.com/withzeusai/hercules-sdk-typescript/commit/38d0b203120bdab040ab2bd30594d7250ea0b6fe))
* **internal:** make generated MCP servers compatible with Cloudflare worker environments ([39a839a](https://github.com/withzeusai/hercules-sdk-typescript/commit/39a839a980fc4d7c73f95499ff9f36b352821c07))
* **internal:** make MCP code execution location configurable via a flag ([3b26514](https://github.com/withzeusai/hercules-sdk-typescript/commit/3b2651473aa10b81684cc7a0bc59f9ee4c13ff1b))
* **internal:** move stringifyQuery implementation to internal function ([32d7ad8](https://github.com/withzeusai/hercules-sdk-typescript/commit/32d7ad8c342bc46b24c54af6a970af29932e18cf))
* **internal:** remove mock server code ([e126d00](https://github.com/withzeusai/hercules-sdk-typescript/commit/e126d00b2f0648c53e2d98d1ec3ce93722bf9ca2))
* **internal:** remove unused Hercules import in code-tool ([ff5b6e8](https://github.com/withzeusai/hercules-sdk-typescript/commit/ff5b6e82bf419b57cca11a46ca4a18eeeffb7b08))
* **internal:** skip test requiring mock server ([8373787](https://github.com/withzeusai/hercules-sdk-typescript/commit/83737877b1a449e3781ec9b689f6c5d14a034c38))
* **internal:** support x-stainless-mcp-client-envs header in MCP servers ([0175b5d](https://github.com/withzeusai/hercules-sdk-typescript/commit/0175b5d8f1178e1f802cab62211e2210ba8178d5))
* **internal:** support x-stainless-mcp-client-permissions headers in MCP servers ([d01fb46](https://github.com/withzeusai/hercules-sdk-typescript/commit/d01fb466a30528991030ea5320b3430879517e45))
* **internal:** switch MCP servers to use pino for logging ([e54fe7d](https://github.com/withzeusai/hercules-sdk-typescript/commit/e54fe7d5d866ffd8d06b79342f126e663b835f24))
* **internal:** tweak CI branches ([741601d](https://github.com/withzeusai/hercules-sdk-typescript/commit/741601d855ba57d9d0ca37dc9248b3607e845f11))
* **internal:** update dependencies to address dependabot vulnerabilities ([5faedab](https://github.com/withzeusai/hercules-sdk-typescript/commit/5faedabed14de646b5c3785e91e290897e66fcb7))
* **internal:** update gitignore ([4ca98c1](https://github.com/withzeusai/hercules-sdk-typescript/commit/4ca98c1bb82981f1a039e290cba66a915b350a72))
* **internal:** update lock file ([b95689e](https://github.com/withzeusai/hercules-sdk-typescript/commit/b95689ee79d7d9997c2b8a2c30fd36bad8e940f3))
* **internal:** update lockfile ([37432d2](https://github.com/withzeusai/hercules-sdk-typescript/commit/37432d25250f85de4d8e4ba65945b1ffcbd85ed0))
* **internal:** upgrade @modelcontextprotocol/sdk and hono ([ee454df](https://github.com/withzeusai/hercules-sdk-typescript/commit/ee454dff58fae9cb20d231aaa955cfb21ce5b4b2))
* **internal:** upgrade pnpm version ([470067d](https://github.com/withzeusai/hercules-sdk-typescript/commit/470067d267a0d24e141eb96affe4a224ff44bd35))
* **internal:** use x-stainless-mcp-client-envs header for MCP remote code tool calls ([0c71d97](https://github.com/withzeusai/hercules-sdk-typescript/commit/0c71d97eef7b2ceb339c61a99340fbf8010d9c46))
* match http protocol with ws protocol instead of wss ([5ce4677](https://github.com/withzeusai/hercules-sdk-typescript/commit/5ce4677d949fe08dd6780f278470ff0667455f08))
* **mcp-server:** improve instructions ([62432d1](https://github.com/withzeusai/hercules-sdk-typescript/commit/62432d121e3440cea5176ecdb5af308db7e9737a))
* **mcp-server:** return access instructions for 404 without API key ([0eec16b](https://github.com/withzeusai/hercules-sdk-typescript/commit/0eec16bd49382e3377760903c65c59932f2622ba))
* **mcp:** correctly update version in sync with sdk ([69aac27](https://github.com/withzeusai/hercules-sdk-typescript/commit/69aac27048b66a026bec30530c05792d1eb609c0))
* **mcp:** forward STAINLESS_API_KEY to docs search endpoint ([f271b19](https://github.com/withzeusai/hercules-sdk-typescript/commit/f271b19075975c8bf9de87147dafcb29eec8f87b))
* update mock server docs ([c131022](https://github.com/withzeusai/hercules-sdk-typescript/commit/c131022c4babe7f94da0f9cbbd1de50696811bce))
* use proper capitalization for WebSockets ([ee004bf](https://github.com/withzeusai/hercules-sdk-typescript/commit/ee004bfea37887baa236fc6116f83f0bbfada1fc))


### Refactors

* update sdk ([cf9078f](https://github.com/withzeusai/hercules-sdk-typescript/commit/cf9078f0afb3471b1ecc6b8f92020caf8c00f984))

## 1.14.3 (2026-02-12)

Full Changelog: [v1.14.2...v1.14.3](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.2...v1.14.3)

### Features

* **api:** update api ([4b06b7a](https://github.com/withzeusai/hercules-sdk-typescript/commit/4b06b7ac3a45f24a7d7d99c455bf363613076d43))
* **api:** update api ([24d0044](https://github.com/withzeusai/hercules-sdk-typescript/commit/24d00443dc02ebe4416e70fb84f2b91a2595384f))
* **api:** update api ([6266807](https://github.com/withzeusai/hercules-sdk-typescript/commit/62668074bb347057dfbfd170adf3291007f52086))
* **api:** update api ([3ddfb13](https://github.com/withzeusai/hercules-sdk-typescript/commit/3ddfb130edb81970797d7459579c00422f5344fc))


### Chores

* **internal:** avoid type checking errors with ts-reset ([9fef127](https://github.com/withzeusai/hercules-sdk-typescript/commit/9fef12745b4a167d30ff588d6e3074cd4e8b0686))

## 1.14.2 (2026-02-10)

Full Changelog: [v1.14.1...v1.14.2](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.1...v1.14.2)

### Features

* **api:** update api ([ef01822](https://github.com/withzeusai/hercules-sdk-typescript/commit/ef01822761b4a5c4bab787aa4f87344171cbf111))
* **api:** update api ([d590c25](https://github.com/withzeusai/hercules-sdk-typescript/commit/d590c25df99d87ac85835362fd3553d4138c6a5a))
* **api:** update api ([acad3b4](https://github.com/withzeusai/hercules-sdk-typescript/commit/acad3b4291ed306d5b1b2f95f292f496334ebeb7))
* **api:** update api ([78ad5be](https://github.com/withzeusai/hercules-sdk-typescript/commit/78ad5be7cd15641649a4229cff95686ccca51da3))
* **api:** update api ([1b65267](https://github.com/withzeusai/hercules-sdk-typescript/commit/1b65267d30860ebd2b9a71f9b98d4bd660728f45))
* **api:** update api ([993c698](https://github.com/withzeusai/hercules-sdk-typescript/commit/993c698f7469266feb8b5e04910f00b6935be9e5))


### Bug Fixes

* apiVersion in mcp-server ([bdcdd40](https://github.com/withzeusai/hercules-sdk-typescript/commit/bdcdd406f1b634403eabca4d4838d0cd571a8df0))
* **client:** avoid memory leak with abort signals ([ca32fae](https://github.com/withzeusai/hercules-sdk-typescript/commit/ca32faefb8b43d1ff78cbe34c9b7dab0bb95bec8))
* **client:** avoid removing abort listener too early ([f04e466](https://github.com/withzeusai/hercules-sdk-typescript/commit/f04e46636ae556cc999b81d86523713745aaa2b0))


### Chores

* **client:** do not parse responses with empty content-length ([620b2a0](https://github.com/withzeusai/hercules-sdk-typescript/commit/620b2a0df59a2efd8bd8310812e16521dfb44006))
* **client:** restructure abort controller binding ([788b174](https://github.com/withzeusai/hercules-sdk-typescript/commit/788b174af41ff2a847bbd31332cf143fda984862))
* **internal:** add health check to MCP server when running in HTTP mode ([2ffac41](https://github.com/withzeusai/hercules-sdk-typescript/commit/2ffac41a652f53459f3fd87b7f0d3e5a3f43f224))
* **internal:** allow basic filtering of methods allowed for MCP code mode ([d7ff97f](https://github.com/withzeusai/hercules-sdk-typescript/commit/d7ff97f3838c711f9e735efb608bf8443c426196))
* **internal:** always generate MCP server dockerfiles and upgrade associated dependencies ([9061776](https://github.com/withzeusai/hercules-sdk-typescript/commit/9061776e4b28a09d25d665c419315857cc88e7f4))
* **internal:** fix pagination internals not accepting option promises ([b3c2841](https://github.com/withzeusai/hercules-sdk-typescript/commit/b3c2841985ba284f6dc55de0fc2a8e0429c64053))
* **internal:** upgrade pnpm ([819c1fe](https://github.com/withzeusai/hercules-sdk-typescript/commit/819c1fed44f2b8ae1ac807e80d47f4c50d3b75f9))

## 1.14.1 (2026-01-30)

Full Changelog: [v1.14.0...v1.14.1](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.14.0...v1.14.1)

### Features

* **api:** update api ([4f8bd26](https://github.com/withzeusai/hercules-sdk-typescript/commit/4f8bd26191151aefaba9df2ceeba39dcac421fbd))

## 1.14.0 (2026-01-30)

Full Changelog: [v1.13.1...v1.14.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.13.1...v1.14.0)

### Features

* **api:** update api ([6e73dae](https://github.com/withzeusai/hercules-sdk-typescript/commit/6e73daee646cbe2ccce0abdc91e156b92963b05f))


### Chores

* **ci:** upgrade `actions/github-script` ([1820c9a](https://github.com/withzeusai/hercules-sdk-typescript/commit/1820c9aefd086f169ca65421650b603d2b89bd86))

## 1.13.1 (2026-01-17)

Full Changelog: [v1.13.0...v1.13.1](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.13.0...v1.13.1)

### Features

* **api:** update api ([29e49bd](https://github.com/withzeusai/hercules-sdk-typescript/commit/29e49bd0ed2ff809ec8bf97ef5e0b20c66f13109))
* **api:** update api ([2cf6cf8](https://github.com/withzeusai/hercules-sdk-typescript/commit/2cf6cf827df151c2f9ce7ec5f0e5ae43d3f69c80))
* **api:** update api ([d1153c9](https://github.com/withzeusai/hercules-sdk-typescript/commit/d1153c9d5aa004cc87f0a683bb86285ef50217a2))
* **api:** update api ([9830ecc](https://github.com/withzeusai/hercules-sdk-typescript/commit/9830eccadfc98f33907f47bcfe97a80c731d3766))
* **api:** update api ([00bb161](https://github.com/withzeusai/hercules-sdk-typescript/commit/00bb16121b0a599dbb1d757f8071c82520ed9411))


### Bug Fixes

* **client:** invalid URL ([8e68168](https://github.com/withzeusai/hercules-sdk-typescript/commit/8e681681dff6e65da4f35f6b8997b426abb30e3a))


### Chores

* **internal:** codegen related update ([5585d29](https://github.com/withzeusai/hercules-sdk-typescript/commit/5585d296c84c6e2b211f634d6b79a027fa9cf316))
* **internal:** codegen related update ([c03b51f](https://github.com/withzeusai/hercules-sdk-typescript/commit/c03b51f1f1c49cfdde32a233b7ac8566f905d9ae))
* **internal:** update `actions/checkout` version ([e773874](https://github.com/withzeusai/hercules-sdk-typescript/commit/e773874545244254959bb2694faff07d26c6cb44))
* **internal:** update lock file ([25c77c1](https://github.com/withzeusai/hercules-sdk-typescript/commit/25c77c117cf98b4dd2eae66eaf7cf798d1e4deda))
* **internal:** upgrade brace-expansion and @babel/helpers ([f20a72c](https://github.com/withzeusai/hercules-sdk-typescript/commit/f20a72c93420ae6ec2792ba3f7c1bbf03dd7f4fc))
* **mcp:** pass intent param to execute handler ([8193b99](https://github.com/withzeusai/hercules-sdk-typescript/commit/8193b9976feebc0f9c347c313c3843e8f30cbc2f))

## 1.13.0 (2026-01-14)

Full Changelog: [v1.12.2...v1.13.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.12.2...v1.13.0)

### Features

* **api:** update api ([53c5eae](https://github.com/withzeusai/hercules-sdk-typescript/commit/53c5eae622033bc530d46e496006c2b88a3795af))
* **api:** update api ([a9a6061](https://github.com/withzeusai/hercules-sdk-typescript/commit/a9a60610b5d634016317d71ab900c29263594cb3))
* **api:** update api ([5488aac](https://github.com/withzeusai/hercules-sdk-typescript/commit/5488aac848b947cf8010ae56ea0d9cff9d19db9f))
* **api:** update api ([759415d](https://github.com/withzeusai/hercules-sdk-typescript/commit/759415daaa691775e27ecb4090e182a65e759e3a))
* **api:** update api ([ff39927](https://github.com/withzeusai/hercules-sdk-typescript/commit/ff3992700eb74469f91e293ff08d5c4de801c940))


### Bug Fixes

* **client:** rename identifiers that conflict with child namespaces ([1a90eb6](https://github.com/withzeusai/hercules-sdk-typescript/commit/1a90eb68a42f33a1a3b30f332e37179787421e6b))
* **publish:** remove extraneous npm copy from package ([b37b89c](https://github.com/withzeusai/hercules-sdk-typescript/commit/b37b89cfbca7f2a0bc2d59cbdeba49326a744652))


### Chores

* fix typo in descriptions ([f2eec3f](https://github.com/withzeusai/hercules-sdk-typescript/commit/f2eec3fd181cf94395abd797493c76ad0a28e90a))
* **internal:** codegen related update ([4047d46](https://github.com/withzeusai/hercules-sdk-typescript/commit/4047d46f0b6eea4507a89d22e197e07eb648799f))
* **internal:** codegen related update ([1ba29ca](https://github.com/withzeusai/hercules-sdk-typescript/commit/1ba29cabbd79ec91df624792a88d92e5554350f9))
* **internal:** codegen related update ([59f0a8b](https://github.com/withzeusai/hercules-sdk-typescript/commit/59f0a8bf079083d47d5dd05a8d3fd7473415156a))
* **internal:** codegen related update ([5a56ebd](https://github.com/withzeusai/hercules-sdk-typescript/commit/5a56ebd38759d5735e535f89303f3e8a192c4098))
* **internal:** codegen related update ([8e0c68b](https://github.com/withzeusai/hercules-sdk-typescript/commit/8e0c68b7f5548fb33c2d8d66c2818d86f1c62d34))
* **internal:** codegen related update ([acafb26](https://github.com/withzeusai/hercules-sdk-typescript/commit/acafb261ffcee2b1eff895ab1c900b000471745c))
* **internal:** codegen related update ([56ca240](https://github.com/withzeusai/hercules-sdk-typescript/commit/56ca240b2300c586a7e26bac28218f8ac107416a))
* **internal:** codegen related update ([72e5fd3](https://github.com/withzeusai/hercules-sdk-typescript/commit/72e5fd3bc51d50098ebbe48627e2497a7db524e6))
* **internal:** codegen related update ([6db3dd4](https://github.com/withzeusai/hercules-sdk-typescript/commit/6db3dd4892a95c9572c3b66b1306e177b7a1354d))
* **internal:** codegen related update ([d38ee88](https://github.com/withzeusai/hercules-sdk-typescript/commit/d38ee886e21386fc564d4f9aa34cbf3772364046))
* **internal:** codegen related update ([829c382](https://github.com/withzeusai/hercules-sdk-typescript/commit/829c382e99beb02b46baeed85a2d14d8fc3a68bd))
* **internal:** codegen related update ([7dc51ff](https://github.com/withzeusai/hercules-sdk-typescript/commit/7dc51ffbe67b6d5efc72b65fa850525b16a48d8d))
* **readme:** remove beta warning now that we're in ga ([0b15c21](https://github.com/withzeusai/hercules-sdk-typescript/commit/0b15c21ce0655248571c7e137aa204909aaaf409))

## 1.12.2 (2026-01-13)

Full Changelog: [v1.12.1...v1.12.2](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.12.1...v1.12.2)

### Features

* **api:** update api ([5718ca6](https://github.com/withzeusai/hercules-sdk-typescript/commit/5718ca61ace6593940231cfae452f618a1e5d9c5))

## 1.12.1 (2026-01-13)

Full Changelog: [v1.12.0...v1.12.1](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.12.0...v1.12.1)

### Features

* **api:** update api ([712bc4a](https://github.com/withzeusai/hercules-sdk-typescript/commit/712bc4a411e06f69917147c0204f5e473c49f2c1))

## 1.12.0 (2026-01-13)

Full Changelog: [v1.11.0...v1.12.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.11.0...v1.12.0)

### Features

* **api:** update api ([aed5987](https://github.com/withzeusai/hercules-sdk-typescript/commit/aed5987087d3f8c2a40c1d1cf3948e61dad5c90d))
* **api:** update api ([eafe262](https://github.com/withzeusai/hercules-sdk-typescript/commit/eafe262c0c4b97295c4fb7de7ff4f09ff4b73eb7))
* **api:** update api ([00f838e](https://github.com/withzeusai/hercules-sdk-typescript/commit/00f838ea32b0c1a237936c96dab9fe129507fd35))
* **api:** update api ([5202a48](https://github.com/withzeusai/hercules-sdk-typescript/commit/5202a4826653580195be843fe95054d664aad16d))
* **api:** update api ([5b55e99](https://github.com/withzeusai/hercules-sdk-typescript/commit/5b55e9984ae1e73d681b625cfd9cc0421ad676b2))
* **api:** update api ([921b4df](https://github.com/withzeusai/hercules-sdk-typescript/commit/921b4df366d22a7d31267c6e0871bb51e9e38db8))
* **api:** update api ([cd500d9](https://github.com/withzeusai/hercules-sdk-typescript/commit/cd500d99060552c4fc57dac79762378c6b75c78a))
* **api:** update api ([72f1a2e](https://github.com/withzeusai/hercules-sdk-typescript/commit/72f1a2eb2ae1df58185057e0c8be2b5b9ce6b485))
* **api:** update api ([f79eba2](https://github.com/withzeusai/hercules-sdk-typescript/commit/f79eba2d23e3718680362a49e64368b1ecac5b1e))
* **api:** update api ([74ccf79](https://github.com/withzeusai/hercules-sdk-typescript/commit/74ccf79af179a220cdd4a5d97d7752cdf166cf95))
* **api:** update api ([3d64048](https://github.com/withzeusai/hercules-sdk-typescript/commit/3d640488f7240a114b3cb79792995a8411db0cd3))
* **api:** update api ([73f495b](https://github.com/withzeusai/hercules-sdk-typescript/commit/73f495b684fe7b703691c8282ba59b3fb5dd950b))
* **api:** update api ([46250dd](https://github.com/withzeusai/hercules-sdk-typescript/commit/46250dde42142598a41ed26ccd3278e3194c9aa4))

## 1.11.0 (2026-01-12)

Full Changelog: [v1.10.1...v1.11.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.10.1...v1.11.0)

### Features

* **api:** update api ([97f2ca0](https://github.com/withzeusai/hercules-sdk-typescript/commit/97f2ca0e6177a7e5d40f5c8a3d5ca5611540ce86))
* **api:** update api ([d40608f](https://github.com/withzeusai/hercules-sdk-typescript/commit/d40608f78b0074b4fa67b077cb486c5925523f29))

## 1.10.1 (2026-01-12)

Full Changelog: [v1.10.0...v1.10.1](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.10.0...v1.10.1)

### Bug Fixes

* use /tmp directory for OIDC npm installation in publish script ([46a1078](https://github.com/withzeusai/hercules-sdk-typescript/commit/46a1078b8d9bdce1ae29c0355fd32005b18b2d75))


### Chores

* **internal:** codegen related update ([71592ef](https://github.com/withzeusai/hercules-sdk-typescript/commit/71592ef304b7bda872664bed1db01add8025b5b8))
* **internal:** codegen related update ([2734b0c](https://github.com/withzeusai/hercules-sdk-typescript/commit/2734b0c4f8d20aef6496eae237f5e3f279fe4937))

## 1.10.0 (2026-01-12)

Full Changelog: [v1.9.0...v1.10.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.9.0...v1.10.0)

### Features

* **api:** update api ([faf64bd](https://github.com/withzeusai/hercules-sdk-typescript/commit/faf64bddeac61a993e0aee66387a1c694532ffbe))
* **api:** update api ([afd5981](https://github.com/withzeusai/hercules-sdk-typescript/commit/afd59819ebff8fb8dbd64970a11ccb2e5792beda))
* **api:** update api ([32d45c4](https://github.com/withzeusai/hercules-sdk-typescript/commit/32d45c49d09bfdae0c5f85d8b50e31d25e6d8ad0))
* **api:** update api ([2f0c9d5](https://github.com/withzeusai/hercules-sdk-typescript/commit/2f0c9d5a0b4cdfc3cb5b4dac604e8bd602427f3f))

## 1.9.0 (2026-01-10)

Full Changelog: [v1.8.0...v1.9.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.8.0...v1.9.0)

### Features

* **api:** update api ([c8eb295](https://github.com/withzeusai/hercules-sdk-typescript/commit/c8eb295a5fecf0953a4263c0b49a20568ed1954a))
* **api:** update api ([613864c](https://github.com/withzeusai/hercules-sdk-typescript/commit/613864cb6b4b2b68a1a75edb58ce6a86da440c7e))
* **api:** update api ([9040cc3](https://github.com/withzeusai/hercules-sdk-typescript/commit/9040cc32209581f68101deb2ab12219b43660825))
* **api:** update api ([ac414f5](https://github.com/withzeusai/hercules-sdk-typescript/commit/ac414f58cfaea3e496c69798889512cb0c6f687a))
* **api:** update api ([59aacf4](https://github.com/withzeusai/hercules-sdk-typescript/commit/59aacf45bc6b000be81aeae26aeecec9fccc8796))
* **api:** update api ([10f3f7c](https://github.com/withzeusai/hercules-sdk-typescript/commit/10f3f7cef297db598eca02becc182296942bc649))
* **api:** update api ([1cc96cb](https://github.com/withzeusai/hercules-sdk-typescript/commit/1cc96cba678b827d94c42878bb9d01fa218f0dfd))


### Bug Fixes

* **mcp:** update code tool prompt ([ca481b0](https://github.com/withzeusai/hercules-sdk-typescript/commit/ca481b09d587bc722ca0b53056a915f266a30a4c))


### Chores

* **internal:** codegen related update ([bf06104](https://github.com/withzeusai/hercules-sdk-typescript/commit/bf0610411f0e817dae35cf8314ddc1e71243ec22))
* **internal:** codegen related update ([bb4f111](https://github.com/withzeusai/hercules-sdk-typescript/commit/bb4f11100d0f33ab9dbfe6c8804b02cc86e50e26))
* **internal:** codegen related update ([c1ec4ba](https://github.com/withzeusai/hercules-sdk-typescript/commit/c1ec4badc3403e53ec4e025bbfb7aa52ea5a0325))
* **internal:** codegen related update ([d1f2c18](https://github.com/withzeusai/hercules-sdk-typescript/commit/d1f2c184ef9652902f982cc8af71b78bd1fc1654))
* **internal:** codegen related update ([3f7e677](https://github.com/withzeusai/hercules-sdk-typescript/commit/3f7e677f0edac90e67c79bec6982792fa1706c6c))
* **internal:** codegen related update ([9f59581](https://github.com/withzeusai/hercules-sdk-typescript/commit/9f59581f30c942d829c5b81b24d8b88bb7e4d2d0))
* **internal:** codegen related update ([7b4d47d](https://github.com/withzeusai/hercules-sdk-typescript/commit/7b4d47d89d7d7804d7b05936a3b9a2192c8b919e))
* **internal:** codegen related update ([b610c06](https://github.com/withzeusai/hercules-sdk-typescript/commit/b610c06b90673358e0caebf64d8b4f686c7ad68f))

## 1.8.0 (2026-01-08)

Full Changelog: [v1.7.0...v1.8.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.7.0...v1.8.0)

### Features

* **api:** update api ([fbd0fea](https://github.com/withzeusai/hercules-sdk-typescript/commit/fbd0fea496a3b231c1d64b62c798178c12b8c8f5))
* **api:** update api ([9e6bd68](https://github.com/withzeusai/hercules-sdk-typescript/commit/9e6bd689985d61e22725adb62848775c53defaf1))


### Bug Fixes

* **internal:** don't try to push symbols to nuget as separate package ([3d0a989](https://github.com/withzeusai/hercules-sdk-typescript/commit/3d0a98978117f84d90b92b7d9c4ef7fb44583d47))


### Chores

* **internal:** codegen related update ([e7f55d0](https://github.com/withzeusai/hercules-sdk-typescript/commit/e7f55d043d75661be0cefafc3445f767b20622b6))
* **internal:** codegen related update ([d6711e1](https://github.com/withzeusai/hercules-sdk-typescript/commit/d6711e1a9979e42e0d9ee9f9e99eb0ee56a1f7ce))
* **internal:** codegen related update ([528f959](https://github.com/withzeusai/hercules-sdk-typescript/commit/528f959507a9dbf74fd1c23255d9bfd0442fe530))

## 1.7.0 (2026-01-08)

Full Changelog: [v1.6.0...v1.7.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.6.0...v1.7.0)

### Features

* **api:** update api ([391629a](https://github.com/withzeusai/hercules-sdk-typescript/commit/391629a7b5c3e327719a2a8e18fb781a217c0486))
* **api:** update api ([7427094](https://github.com/withzeusai/hercules-sdk-typescript/commit/7427094d447539fe0d8d0a8bae67c95ac2fa1178))
* **api:** update api ([6a25b3e](https://github.com/withzeusai/hercules-sdk-typescript/commit/6a25b3e848f3925ad3f07df20845d74f6ae0461b))
* **api:** update api ([59b6e77](https://github.com/withzeusai/hercules-sdk-typescript/commit/59b6e773456365ea56e4919767c204958a5653d8))
* **api:** update api ([202d991](https://github.com/withzeusai/hercules-sdk-typescript/commit/202d991a6e09d5670aa0105d9c9cb3e9bb141ee2))

## 1.6.0 (2026-01-07)

Full Changelog: [v1.5.0...v1.6.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.5.0...v1.6.0)

### Features

* **api:** update api ([57068fd](https://github.com/withzeusai/hercules-sdk-typescript/commit/57068fd2fc2db7f96f01ae6dae3ac45c94f1760c))
* **api:** update api ([994fd55](https://github.com/withzeusai/hercules-sdk-typescript/commit/994fd55e069da4a0023c42ea0fc64d0e04440838))
* **api:** update api ([73fc85e](https://github.com/withzeusai/hercules-sdk-typescript/commit/73fc85ec9ca9e23bd56e371fcc0e176e8ddafab2))
* **api:** update api ([c09c4a8](https://github.com/withzeusai/hercules-sdk-typescript/commit/c09c4a8a513a178034656f260c91e25e414b5c10))
* **ci:** add breaking change detection workflow ([38b970f](https://github.com/withzeusai/hercules-sdk-typescript/commit/38b970fcb83fa38ae391e7ae71a3d1d9d0fea3b3))
* **publish:** oidc support ([4457257](https://github.com/withzeusai/hercules-sdk-typescript/commit/4457257b579e710373444297e14987f23673d285))


### Bug Fixes

* **mcp:** fix options parsing ([59d1bff](https://github.com/withzeusai/hercules-sdk-typescript/commit/59d1bffca10dd48a08e8fd45777350ad26c6a86f))


### Chores

* break long lines in snippets into multiline ([49e143c](https://github.com/withzeusai/hercules-sdk-typescript/commit/49e143c9a42c61298293512bd9e66cacc9c4b056))
* **internal:** codegen related update ([f19d94a](https://github.com/withzeusai/hercules-sdk-typescript/commit/f19d94af0070c3d73a262a4614140ff55a3fd682))
* **internal:** codegen related update ([fdae5bf](https://github.com/withzeusai/hercules-sdk-typescript/commit/fdae5bf5ae99809ff2770cb21143f125be39f075))
* **internal:** codegen related update ([523f42d](https://github.com/withzeusai/hercules-sdk-typescript/commit/523f42d22b3dcf8eeaa9725d6d6b9eb16f90187c))
* **internal:** codegen related update ([f6b975d](https://github.com/withzeusai/hercules-sdk-typescript/commit/f6b975dd0ab623e0c6d68facab238a4447ba62d3))
* **internal:** codegen related update ([ea3369e](https://github.com/withzeusai/hercules-sdk-typescript/commit/ea3369e6dcf8050e12ade11269c3163876e1456b))
* **internal:** codegen related update ([4fdc48d](https://github.com/withzeusai/hercules-sdk-typescript/commit/4fdc48dea8b10d628c60cad75ca6b00a6808bbd6))
* **internal:** codegen related update ([96d538f](https://github.com/withzeusai/hercules-sdk-typescript/commit/96d538f2048796ab6d6665d7888a97270e731a86))

## 1.5.0 (2026-01-05)

Full Changelog: [v1.4.0...v1.5.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.4.0...v1.5.0)

### Features

* **api:** update api ([96661ae](https://github.com/withzeusai/hercules-sdk-typescript/commit/96661ae04c97dd51b21ca500b16d775c5df04ecc))

## 1.4.0 (2026-01-02)

Full Changelog: [v1.3.0...v1.4.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.3.0...v1.4.0)

### Features

* **api:** update api ([4ca3071](https://github.com/withzeusai/hercules-sdk-typescript/commit/4ca3071a0424c115166b61012c8e7ef6ae084ee8))
* **api:** update api ([ec31b41](https://github.com/withzeusai/hercules-sdk-typescript/commit/ec31b41180bf348503386b3faa4f4bd2b6205185))
* **api:** update api ([6069022](https://github.com/withzeusai/hercules-sdk-typescript/commit/60690224f438a9477465bcf21285f670f6a04d0a))
* **api:** update api ([65fb398](https://github.com/withzeusai/hercules-sdk-typescript/commit/65fb398240da79e72e66611856269590c346280a))
* **api:** update api ([4193670](https://github.com/withzeusai/hercules-sdk-typescript/commit/4193670ebd58e38b80f92272acd81e01ceb4b19e))

## 1.3.0 (2025-12-31)

Full Changelog: [v1.2.0...v1.3.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.2.0...v1.3.0)

### ⚠ BREAKING CHANGES

* **mcp:** remove deprecated tool schemes
* **mcp:** **Migration:** To migrate, simply modify the command used to invoke the MCP server. Currently, the only supported tool scheme is code mode. Now, starting the server with just `node /path/to/mcp/server` or `npx package-name` will invoke code tools: changing your command to one of these is likely all you will need to do.

### Features

* **api:** set default apiVersion to '2025-12-09' in client options ([71673d7](https://github.com/withzeusai/hercules-sdk-typescript/commit/71673d79d76f6d9184b403f8cc6462e51d1cb205))
* **api:** update api ([a8c96e9](https://github.com/withzeusai/hercules-sdk-typescript/commit/a8c96e9e8144198c8da3855c05869709f0007c3f))
* **api:** update api ([be510f7](https://github.com/withzeusai/hercules-sdk-typescript/commit/be510f7655dc4832e422b05d58244b9e5dc76d8c))
* **api:** update api ([da6a7c4](https://github.com/withzeusai/hercules-sdk-typescript/commit/da6a7c44511a2dbbeeadee43c88f0a02342b2ea8))
* **api:** update api ([4b93efa](https://github.com/withzeusai/hercules-sdk-typescript/commit/4b93efa103a52b01ed3467690973a63eaeaee5e5))
* **api:** update api ([6470aef](https://github.com/withzeusai/hercules-sdk-typescript/commit/6470aef15cd1440681e9d5697bc8ad879c2092fc))
* **api:** update api ([bd77f3a](https://github.com/withzeusai/hercules-sdk-typescript/commit/bd77f3a2c6fa6240893339941132e0511fc2a37d))
* **api:** update api ([b295ad9](https://github.com/withzeusai/hercules-sdk-typescript/commit/b295ad91b1daebc6060abbaf8c6cb66d99d23862))
* **api:** update api ([1ebe729](https://github.com/withzeusai/hercules-sdk-typescript/commit/1ebe72908b1d5bfacfb665a1c5af30af16147d8c))
* **api:** update api ([8f4a933](https://github.com/withzeusai/hercules-sdk-typescript/commit/8f4a933c264b22d4fcef2f569a11bc678044bbb7))
* **api:** update api ([9ca84c9](https://github.com/withzeusai/hercules-sdk-typescript/commit/9ca84c96862d62181ac9e781726c7b641c6e27cf))
* **api:** update api ([6f3a42b](https://github.com/withzeusai/hercules-sdk-typescript/commit/6f3a42b85045705abc7a7223bfefd4f9e49455d3))
* **api:** update api ([b5e363f](https://github.com/withzeusai/hercules-sdk-typescript/commit/b5e363fb5d9a289ebd04fb3249038c3b1392c5e5))
* **api:** update api ([039884f](https://github.com/withzeusai/hercules-sdk-typescript/commit/039884fd1a045b2aaf601ff838a1ffed23c5a5e2))
* **api:** update api ([a8f9978](https://github.com/withzeusai/hercules-sdk-typescript/commit/a8f99785bfe28ee98d9342fb106f29af5d531005))
* **api:** update api ([d0b2863](https://github.com/withzeusai/hercules-sdk-typescript/commit/d0b286385863db37ffcdb567c283ef8552d49757))
* **cli:** binary request bodies ([a2fde43](https://github.com/withzeusai/hercules-sdk-typescript/commit/a2fde432ab8aa47fbdfa98769155b4d979d4f605))
* **files:** add support for string alternative to file upload type ([44459a8](https://github.com/withzeusai/hercules-sdk-typescript/commit/44459a83f3ec585c04f2aeef0e85933029604e23))


### Bug Fixes

* **cli:** fix compilation on Windows ([1e9a8c0](https://github.com/withzeusai/hercules-sdk-typescript/commit/1e9a8c0b7a9de1013939f0b624b0a3c20decb249))
* **cli:** remove `*.exe` files from customer SDK changes ([efe9b59](https://github.com/withzeusai/hercules-sdk-typescript/commit/efe9b59315129694ea48a386d143b2984d4cfcfa))
* **cli:** when encoutering scalar body root parameter, don't treat it as binary ([aff64ae](https://github.com/withzeusai/hercules-sdk-typescript/commit/aff64ae6cdb899136e28490ee8b69b1a608a9d7f))
* **docs:** correct snippets for requests with arbitrary and specific params mixed together ([41159f5](https://github.com/withzeusai/hercules-sdk-typescript/commit/41159f57eb7f2a013aa728125ef0fdd5abf3743f))
* **docs:** remove extraneous example object fields ([3646639](https://github.com/withzeusai/hercules-sdk-typescript/commit/36466396bb4d7d0c6a4d2f3d3f62bb658f160943))
* fix paginated endpoints for primitive types ([7a3cd4e](https://github.com/withzeusai/hercules-sdk-typescript/commit/7a3cd4e14624054925b97a459aad2bf17efadba6))
* **mcp:** add client instantiation options to code tool ([91e717a](https://github.com/withzeusai/hercules-sdk-typescript/commit/91e717a00a6654826d36f62a72eeee6b40a75e4f))


### Chores

* **cli:** add `*.exe` files back to `.gitignore` ([9490e88](https://github.com/withzeusai/hercules-sdk-typescript/commit/9490e88bd6b1875b29973161f3eb062a3da72820))
* **cli:** move `jsonview` subpackage to `internal` ([888004c](https://github.com/withzeusai/hercules-sdk-typescript/commit/888004c5ce16569a6a93a37fa9369dc3888a0ba5))
* **cli:** run pre-codegen tests on Windows ([ec6b39a](https://github.com/withzeusai/hercules-sdk-typescript/commit/ec6b39ab6c3ae566f9d8d0e27626796f12cdd8fe))
* **internal:** codegen related update ([e80fa2d](https://github.com/withzeusai/hercules-sdk-typescript/commit/e80fa2d7e7c504bbbf470ff6f49ee487b3af72f8))
* **internal:** codegen related update ([62595a5](https://github.com/withzeusai/hercules-sdk-typescript/commit/62595a5fbbf98e04b8331840680f502c3e096dc0))
* **internal:** codegen related update ([9efcd3d](https://github.com/withzeusai/hercules-sdk-typescript/commit/9efcd3d58b7b9b5b74e5e8c76f59a88188abc1de))
* **internal:** codegen related update ([e6bc741](https://github.com/withzeusai/hercules-sdk-typescript/commit/e6bc74142e26a8ddaa4f30e060b2e31c1e7761c6))
* **internal:** codegen related update ([3648a8a](https://github.com/withzeusai/hercules-sdk-typescript/commit/3648a8a09d9f783503a085e9af568973d25acd11))
* **internal:** codegen related update ([950f810](https://github.com/withzeusai/hercules-sdk-typescript/commit/950f810907222a0a43afe0731aad7499206863e9))
* **internal:** codegen related update ([aed2f08](https://github.com/withzeusai/hercules-sdk-typescript/commit/aed2f08b63ea50a9a37f2c246a78878e49b37fb8))
* **internal:** codegen related update ([b6c9791](https://github.com/withzeusai/hercules-sdk-typescript/commit/b6c9791c469b55862790cd019b3fcdaa5790bf99))
* **internal:** codegen related update ([c9e44cf](https://github.com/withzeusai/hercules-sdk-typescript/commit/c9e44cf9a8fd1906b2050538d89fbbf3df7b4a58))
* **internal:** codegen related update ([933ec25](https://github.com/withzeusai/hercules-sdk-typescript/commit/933ec256be6999177013ba2040ae3ff46ba496fd))
* **internal:** codegen related update ([5d77208](https://github.com/withzeusai/hercules-sdk-typescript/commit/5d772082a91a35500604d78b366cc45878de2ac5))
* **internal:** codegen related update ([e69e26d](https://github.com/withzeusai/hercules-sdk-typescript/commit/e69e26d3e4ca4bccd93a8f8289357a98a0d02bcd))
* **internal:** codegen related update ([dbb8cce](https://github.com/withzeusai/hercules-sdk-typescript/commit/dbb8cce468041359c3d6574cd168408c7d1d878f))
* **internal:** codegen related update ([7c7e3ba](https://github.com/withzeusai/hercules-sdk-typescript/commit/7c7e3bae9a71e13227c034daf13f0c34a578faa2))
* **internal:** codegen related update ([96eea59](https://github.com/withzeusai/hercules-sdk-typescript/commit/96eea595881c2216f7d723cafe989e0252ab017b))
* **internal:** codegen related update ([19cec5a](https://github.com/withzeusai/hercules-sdk-typescript/commit/19cec5a519091fcd38ce3b0743e03a541047212a))
* **internal:** codegen related update ([6dccd8c](https://github.com/withzeusai/hercules-sdk-typescript/commit/6dccd8cf2f67810ca46dab49cfbd33557e4b5235))
* **internal:** codegen related update ([99fc5a9](https://github.com/withzeusai/hercules-sdk-typescript/commit/99fc5a9e7da237689b8b751921fcc6bca75ff6d6))
* **internal:** codegen related update ([8c1cd1a](https://github.com/withzeusai/hercules-sdk-typescript/commit/8c1cd1a53d3de36840c3794858a2f2d06cd14dac))
* **internal:** codegen related update ([401ca1c](https://github.com/withzeusai/hercules-sdk-typescript/commit/401ca1cae358e1a308b2a4fd0a307fe5ffc963a1))
* **internal:** codegen related update ([2db4a4c](https://github.com/withzeusai/hercules-sdk-typescript/commit/2db4a4ce3716b148ebd5d87d0093fb97584499bd))
* **internal:** codegen related update ([af326af](https://github.com/withzeusai/hercules-sdk-typescript/commit/af326af76c554f484011dd6b0931d9ff3e3a913f))
* **internal:** codegen related update ([63e9027](https://github.com/withzeusai/hercules-sdk-typescript/commit/63e9027b8be49e8551bb7329da85f0e3bed392fb))
* **internal:** codegen related update ([b96320f](https://github.com/withzeusai/hercules-sdk-typescript/commit/b96320f45d7e6cf0af4f342eb406cddbefccae8f))
* **internal:** codegen related update ([758d764](https://github.com/withzeusai/hercules-sdk-typescript/commit/758d7644f26be8116e7f0a734f00d609b2ee6adf))
* **internal:** codegen related update ([620a93d](https://github.com/withzeusai/hercules-sdk-typescript/commit/620a93dee6dc367d5e3fd28a44868b6832f9656f))
* **internal:** codegen related update ([d4eeca7](https://github.com/withzeusai/hercules-sdk-typescript/commit/d4eeca7a29724c7a443ecabb567ddda89589442c))
* **internal:** codegen related update ([d7b2e6a](https://github.com/withzeusai/hercules-sdk-typescript/commit/d7b2e6a119a8ac3a4c9040d6a243e4f382334384))
* **internal:** codegen related update ([d4f4c22](https://github.com/withzeusai/hercules-sdk-typescript/commit/d4f4c2270802c112358ac2cbacf8f977abb3fb11))
* **internal:** codegen related update ([0056027](https://github.com/withzeusai/hercules-sdk-typescript/commit/0056027593db8a6fcb00d15df7b5015a89554961))
* **internal:** codegen related update ([7cf8adc](https://github.com/withzeusai/hercules-sdk-typescript/commit/7cf8adce2f8b5b8caac2d4519cb308e183766c24))
* **internal:** codegen related update ([229b6ae](https://github.com/withzeusai/hercules-sdk-typescript/commit/229b6ae55e6b6d9a6431e74eff9165ba78133f20))
* **internal:** codegen related update ([cd8f340](https://github.com/withzeusai/hercules-sdk-typescript/commit/cd8f340452ec0d39fc7bde992bc47d13fb662f77))
* **internal:** codegen related update ([d6c00d0](https://github.com/withzeusai/hercules-sdk-typescript/commit/d6c00d0488d9fc57b296e689f3271cf21359ab0c))
* **internal:** codegen related update ([97d4beb](https://github.com/withzeusai/hercules-sdk-typescript/commit/97d4beb85a0a4a2899af3ff48deb3e7af1cba7d2))
* **internal:** codegen related update ([b817aa6](https://github.com/withzeusai/hercules-sdk-typescript/commit/b817aa6cb4c146e41688390f0de69cb7565854fa))
* **internal:** codegen related update ([9213fe8](https://github.com/withzeusai/hercules-sdk-typescript/commit/9213fe8b5cc28ccd3ba68be59f01213c6777e9dd))
* **internal:** codegen related update ([ee2f1fe](https://github.com/withzeusai/hercules-sdk-typescript/commit/ee2f1fe899e66ddff8a9f1c284ce5dc6af889727))
* **internal:** codegen related update ([893bf15](https://github.com/withzeusai/hercules-sdk-typescript/commit/893bf15284adf17efb94c5e9370b2cc630a6045b))
* **internal:** codegen related update ([47c1d58](https://github.com/withzeusai/hercules-sdk-typescript/commit/47c1d58b9c6a24fe5316bb7ed46565e6ff8c9fec))
* **internal:** codegen related update ([0d0ed1c](https://github.com/withzeusai/hercules-sdk-typescript/commit/0d0ed1c8c155f9c790f3e784f9995ea52c9d541c))
* **internal:** codegen related update ([4dc0603](https://github.com/withzeusai/hercules-sdk-typescript/commit/4dc0603578e4be68f98aa096d59b49c6cdf4c360))
* **internal:** codegen related update ([a428d9b](https://github.com/withzeusai/hercules-sdk-typescript/commit/a428d9b86e544400de031c9666d2bf41ff56ce79))
* **internal:** codegen related update ([61b9fcd](https://github.com/withzeusai/hercules-sdk-typescript/commit/61b9fcd3c3f67d850229b01db04a774cdb8f4631))
* **internal:** codegen related update ([f9e8dab](https://github.com/withzeusai/hercules-sdk-typescript/commit/f9e8dab7415aed5e975054982540f7830cf48b5e))
* **internal:** codegen related update ([814aa7c](https://github.com/withzeusai/hercules-sdk-typescript/commit/814aa7c0020678127ae2aa2d15a637458aa4fee0))
* **internal:** codegen related update ([7d360c5](https://github.com/withzeusai/hercules-sdk-typescript/commit/7d360c5d403f06e0d1ab32696d1b89944e560cad))
* **internal:** codegen related update ([c52acc7](https://github.com/withzeusai/hercules-sdk-typescript/commit/c52acc7e4bdcfdc6cf1b2f9a28d883257f5c25a4))
* **internal:** codegen related update ([82edf33](https://github.com/withzeusai/hercules-sdk-typescript/commit/82edf3309704e31a5ab8244f62a85c3216cbef83))
* **internal:** codegen related update ([0e44fcc](https://github.com/withzeusai/hercules-sdk-typescript/commit/0e44fcc5fbde3a7c9f7231ba6b33f4d209c80f78))
* **internal:** codegen related update ([8e82f45](https://github.com/withzeusai/hercules-sdk-typescript/commit/8e82f45e4cc5404c7533cb82b89ca83aba4c77c0))
* **internal:** codegen related update ([c206a11](https://github.com/withzeusai/hercules-sdk-typescript/commit/c206a110d649250db9fae2e83f2bebab6f5965d5))
* **internal:** codegen related update ([1a4af66](https://github.com/withzeusai/hercules-sdk-typescript/commit/1a4af667b13386c4a5d91b01cebbad12036aa2d0))
* **internal:** codegen related update ([cb364d8](https://github.com/withzeusai/hercules-sdk-typescript/commit/cb364d8597b6284d1686cbeb6506443a520e36ff))
* **internal:** codegen related update ([fca24a4](https://github.com/withzeusai/hercules-sdk-typescript/commit/fca24a49a62d2a00c28fe0ffa95332262b4ff68d))
* **internal:** codegen related update ([e501d3a](https://github.com/withzeusai/hercules-sdk-typescript/commit/e501d3a179874a4997a83a770f17bc2153944927))
* **internal:** codegen related update ([d962875](https://github.com/withzeusai/hercules-sdk-typescript/commit/d962875f6ce4771b21275b2e7a78963ade451346))
* **internal:** codegen related update ([389c858](https://github.com/withzeusai/hercules-sdk-typescript/commit/389c85861f0412b58f25493db5c0dab432cf3a13))
* **internal:** codegen related update ([f0cef40](https://github.com/withzeusai/hercules-sdk-typescript/commit/f0cef401232c659686eb4768cabbb29f02f93b37))
* **internal:** codegen related update ([0ef708f](https://github.com/withzeusai/hercules-sdk-typescript/commit/0ef708f406bc1029eb1d66708d1faa22105eca82))
* **internal:** codegen related update ([1dce83c](https://github.com/withzeusai/hercules-sdk-typescript/commit/1dce83c268b9de085bcb119b79183d5a7c569046))
* **internal:** codegen related update ([1076a33](https://github.com/withzeusai/hercules-sdk-typescript/commit/1076a33fc1c465caa6b2634fa2fd6d4821c09600))
* **internal:** codegen related update ([ae70ff5](https://github.com/withzeusai/hercules-sdk-typescript/commit/ae70ff52f8a14c9141390daf3a73e654ea89fca7))
* **internal:** codegen related update ([101915e](https://github.com/withzeusai/hercules-sdk-typescript/commit/101915ed40b7e031cfb7fb5613752bb0bfd158e4))
* **internal:** codegen related update ([81f611a](https://github.com/withzeusai/hercules-sdk-typescript/commit/81f611a9e6d8b287e781927443b44a60176fe357))
* **mcp:** remove deprecated tool schemes ([6c97882](https://github.com/withzeusai/hercules-sdk-typescript/commit/6c978828bb807b4054349a1297bd13d47245f1bb))
* **mcp:** update lockfile ([bd04d99](https://github.com/withzeusai/hercules-sdk-typescript/commit/bd04d99b38413349fbed739fa5e741d2268c80da))
* remove custom code ([9695c4f](https://github.com/withzeusai/hercules-sdk-typescript/commit/9695c4f39cf8d76044252a241ad621430f010f0f))
* use `stretchr/testify` assertion helpers in tests ([4a05921](https://github.com/withzeusai/hercules-sdk-typescript/commit/4a05921a98968592bb920464e3d840f69d9c51e6))

## 1.2.0 (2025-12-10)

Full Changelog: [v1.1.0...v1.2.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.1.0...v1.2.0)

### Features

* **api:** update api ([ce19f0a](https://github.com/withzeusai/hercules-sdk-typescript/commit/ce19f0a9b5072176bd06a52c4fd05cfa53edecd3))

## 1.1.0 (2025-12-10)

Full Changelog: [v1.0.0...v1.1.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v1.0.0...v1.1.0)

### Features

* **api:** update api ([1dfe068](https://github.com/withzeusai/hercules-sdk-typescript/commit/1dfe0681efc89edc207e95b4228d6344fc30dec9))


### Chores

* update SDK settings ([6e60dfe](https://github.com/withzeusai/hercules-sdk-typescript/commit/6e60dfe1e5d56b9a6d2120c2817652edf9aa9a02))

## 1.0.0 (2025-12-10)

Full Changelog: [v0.0.1...v1.0.0](https://github.com/withzeusai/hercules-sdk-typescript/compare/v0.0.1...v1.0.0)

### Features

* **api:** update api ([dc336f1](https://github.com/withzeusai/hercules-sdk-typescript/commit/dc336f164abd1789db4807a5405ed13df1632440))
* **api:** update api ([9d18a4b](https://github.com/withzeusai/hercules-sdk-typescript/commit/9d18a4b41320ac3a1750fd6cdbcc3b4313b89377))
* **api:** update api ([cee7899](https://github.com/withzeusai/hercules-sdk-typescript/commit/cee789908b00d69cc33ae1068d0936d996f20a09))
* **api:** update api ([57d9b08](https://github.com/withzeusai/hercules-sdk-typescript/commit/57d9b08fb4b86f42902232c2ef3716515a28b232))
* **api:** update api ([edea462](https://github.com/withzeusai/hercules-sdk-typescript/commit/edea46296fe3fe7f6dd5bd046fc7ed3c401abb09))


### Chores

* update SDK settings ([d77bb00](https://github.com/withzeusai/hercules-sdk-typescript/commit/d77bb009df380e5ca9d6897ca880654898de361c))
