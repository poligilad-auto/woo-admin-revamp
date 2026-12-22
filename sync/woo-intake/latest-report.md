# Future Woo intake report

Generated: 2026-12-22
Source: woocommerce/woocommerce
Auto-merge gate: hold

## What the bot checked

- All recent Woo PR activity: all PRs matching `updated:>=2026-12-15`.
- Design-facing labels, paths, keywords, tracked people, and explicitly tracked PRs.
- Future Woo feature flags that should be forced on for the prototype.

## Gate checks

- pass: Intake tests
- pass: Build
- pass: PHP syntax

## Feature flags Future Woo will force-enable

- Products table: DataViews: product_list_dataviews, products_table_dataviews
  Designer review path: Products > All Products
- Nested admin navigation: navigation_v2
  Designer review path: WooCommerce admin rail

## Woo candidates

### #64712 Add nested admin navigation behind navigation_v2 feature flag
https://github.com/woocommerce/woocommerce/pull/64712

Score: 12
Author: beaulebens
Source search: Tracked PR: Nested admin navigation
Why it matched: path: plugins/woocommerce/src/Internal/Admin/Navigation; path: plugins/woocommerce/client/legacy/js/admin/admin-navigation-v2.js; path: plugins/woocommerce/client/legacy/css/admin-navigation-v2.scss; keyword: feature flag; keyword: experiment; keyword: navigation; tracked PR: Nested admin navigation
Touched areas:
- .gitignore
- docs/best-practices/nested-admin-navigation.md
- packages/js/experimental-products-app/src/product-edit/utils.ts
- plugins/woocommerce/changelog/dev-native-rail-rendering
- plugins/woocommerce/changelog/feat-nested-admin-navigation
- plugins/woocommerce/client/legacy/css/admin-navigation-v2.scss
- plugins/woocommerce/client/legacy/js/admin/admin-navigation-v2.js
- plugins/woocommerce/includes/class-woocommerce.php

### #70106 Retire the experimental Settings UI
https://github.com/woocommerce/woocommerce/pull/70106

Score: 11
Author: dmallory42
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: path: plugins/woocommerce/client/admin/client/settings; path: plugins/woocommerce/src/Admin; path: plugins/woocommerce/includes/admin; keyword: settings-ui; keyword: settings ui; keyword: feature flag; keyword: experiment
Touched areas:
- .github/project-community-pr-assigner.json
- .syncpackrc
- docs/extensions/settings-and-config/extend-wc-settings-page.md
- docs/extensions/settings-and-config/registering-settings-ui-components.md
- docs/extensions/settings-and-config/settings-ui.md
- packages/js/dependency-extraction-webpack-plugin/assets/packages.js
- packages/js/dependency-extraction-webpack-plugin/changelog/remove-settings-ui
- packages/js/settings-ui/README.md

### #64711 Add Newer / Older order navigation to the Order edit page header
https://github.com/woocommerce/woocommerce/pull/64711

Score: 6
Author: janamw27
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: keyword: feature flag; keyword: order edit; keyword: navigation
Touched areas:
- plugins/woocommerce/changelog/order-detail-newer-older-nav
- plugins/woocommerce/client/legacy/css/admin.scss
- plugins/woocommerce/src/Internal/Admin/Orders/Edit.php
- plugins/woocommerce/src/Internal/Admin/Orders/OrderNavigation.php
- plugins/woocommerce/tests/php/src/Internal/Admin/Orders/OrderNavigationTest.php

### #72383 Shorten the retired feature flag definitions in FeaturesController
https://github.com/woocommerce/woocommerce/pull/72383

Score: 4
Author: mikejolley
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: keyword: feature flag; keyword: experiment
Touched areas:
- plugins/woocommerce/changelog/dev-retired-feature-flag-helper
- plugins/woocommerce/src/Internal/Features/FeaturesController.php
- plugins/woocommerce/src/Internal/VariationGallery/Package.php
- plugins/woocommerce/tests/php/src/Internal/Features/FeaturesControllerTest.php

### #71977 Add Back in Stock Notifications setting under Products > Inventory
https://github.com/woocommerce/woocommerce/pull/71977

Score: 4
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: keyword: experiment; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/add-bis-inventory-setting
- plugins/woocommerce/client/legacy/js/admin/settings.js
- plugins/woocommerce/client/legacy/js/admin/wc-customer-stock-notifications.js
- plugins/woocommerce/includes/class-wc-install.php
- plugins/woocommerce/includes/wc-update-functions.php
- plugins/woocommerce/src/Internal/Features/FeaturesController.php
- plugins/woocommerce/src/Internal/StockNotifications/Admin/AdminManager.php
- plugins/woocommerce/src/Internal/StockNotifications/Admin/SettingsController.php

### #71344 Remove the experimental REST API v4 implementation
https://github.com/woocommerce/woocommerce/pull/71344

Score: 4
Author: jorgeatorres
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: keyword: feature flag; keyword: experiment
Touched areas:
- plugins/woocommerce/changelog/remove-rest-api-v4
- plugins/woocommerce/client/admin/changelog/remove-rest-api-v4-flag-type
- plugins/woocommerce/client/admin/client/typings/global.d.ts
- plugins/woocommerce/client/admin/config/core.json
- plugins/woocommerce/client/admin/config/development.json
- plugins/woocommerce/client/blocks/assets/js/blocks/product-elements-blocks/button/block.tsx
- plugins/woocommerce/client/blocks/assets/js/blocks/product-elements-blocks/price/block.tsx
- plugins/woocommerce/client/blocks/assets/js/blocks/product-elements-blocks/price/edit.tsx

### #72454 Add click-to-enlarge lightbox for product thumbnails on the order edit screen
https://github.com/woocommerce/woocommerce/pull/72454

Score: 3
Author: jamesckemp
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: path: plugins/woocommerce/includes/admin; keyword: order edit
Touched areas:
- plugins/woocommerce/changelog/72454-fix-72353-enhancement-click-to-enlarge-product
- plugins/woocommerce/client/legacy/css/admin.scss
- plugins/woocommerce/client/legacy/js/admin/meta-boxes-order.js
- plugins/woocommerce/client/legacy/js/admin/test/meta-boxes-order-thumbnail-lightbox.test.js
- plugins/woocommerce/includes/admin/meta-boxes/views/html-order-item.php

### #72451 Enhancement/72353 order image preview new Add Click-to-Enlarge Product Thumbnails to Admin Order Edit Screen
https://github.com/woocommerce/woocommerce/pull/72451

Score: 3
Author: 3rkadir
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: path: plugins/woocommerce/includes/admin; keyword: order edit
Touched areas:
- plugins/woocommerce/changelog/72451-enhancement-72353-order-image-preview-new
- plugins/woocommerce/includes/admin/class-wc-admin-assets.php
- plugins/woocommerce/includes/admin/meta-boxes/views/html-order-item.php

### #72355 Add click-to-enlarge lightbox for product thumbnails on admin order edit screen
https://github.com/woocommerce/woocommerce/pull/72355

Score: 3
Author: 3rkadir
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: path: plugins/woocommerce/includes/admin; keyword: order edit
Touched areas:
- plugins/woocommerce/client/legacy/js/admin/meta-boxes-order.js
- plugins/woocommerce/includes/admin/class-wc-admin-assets.php
- plugins/woocommerce/includes/admin/meta-boxes/views/html-order-item.php

### #72040 Rename Back in Stock Notifications enabled check to is_enabled()
https://github.com/woocommerce/woocommerce/pull/72040

Score: 3
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-12-15
Why it matched: path: plugins/woocommerce/src/Admin; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/update-bis-is-enabled
- plugins/woocommerce/src/Admin/API/Init.php
- plugins/woocommerce/src/Admin/ReportCSVExporter.php
- plugins/woocommerce/src/Internal/Admin/Analytics.php
- plugins/woocommerce/src/Internal/EmailEditor/WCTransactionalEmails/WCTransactionalEmails.php
- plugins/woocommerce/src/Internal/StockNotifications/DataRetentionController.php
- plugins/woocommerce/src/Internal/StockNotifications/StockNotifications.php
- plugins/woocommerce/tests/php/src/Internal/StockNotifications/StockNotificationsTests.php

## Surface ownership policy

### Settings screens
Mode: mirror-owned
Owner: Woo core
Woo PR: #70106 Retire the experimental Settings UI
Intent: feature-flag
Action: draft-pr
Designer review path: WooCommerce > Settings
Matched by: path: plugins/woocommerce/client/admin/client/settings; path: plugins/woocommerce/includes/admin/settings; keyword: settings-ui; keyword: settings ui
Auto-merge: held; the bot should leave a draft PR for review.
- Settings currently behaves like a mirror surface, so low-risk Woo improvements can flow in automatically when checks pass.

### Woo admin navigation
Mode: hybrid
Owner: Future Woo plus Woo core
Woo PR: #64712 Add nested admin navigation behind navigation_v2 feature flag
Intent: feature-flag
Action: draft-pr
Designer review path: WooCommerce admin rail
Matched by: path: plugins/woocommerce/src/Internal/Admin/Navigation; path: plugins/woocommerce/client/legacy/js/admin/admin-navigation-v2.js; path: plugins/woocommerce/client/legacy/css/admin-navigation-v2.scss; keyword: navigation_v2; keyword: nested admin navigation; keyword: navigation
Auto-merge: held; the bot should leave a draft PR for review.
- Navigation changes touch the frame of the whole prototype, so feature-flagged UI shifts should pause for review.

### Woo admin navigation
Mode: hybrid
Owner: Future Woo plus Woo core
Woo PR: #64711 Add Newer / Older order navigation to the Order edit page header
Intent: feature-flag
Action: draft-pr
Designer review path: WooCommerce admin rail
Matched by: keyword: navigation
Auto-merge: held; the bot should leave a draft PR for review.
- Navigation changes touch the frame of the whole prototype, so feature-flagged UI shifts should pause for review.

## Patch adapters

No patch adapters matched this run.

## Designer review paths

- Products > All Products
- WooCommerce admin rail
- WooCommerce > Settings

## How to read this

- If the gate says `merge`, the bot is allowed to merge this PR after it creates it.
- If the gate says `hold`, the bot leaves a draft PR and this report is the handoff.
- A candidate here is not a promise that the patch applied. It is a designer-relevant Woo change the bot noticed and tried to keep visible.
