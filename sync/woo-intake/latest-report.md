# Future Woo intake report

Generated: 2026-12-16
Source: woocommerce/woocommerce
Auto-merge gate: hold

## What the bot checked

- All recent Woo PR activity: all PRs matching `updated:>=2026-12-09`.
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
Source search: All recent Woo PR activity: updated:>=2026-12-09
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

### #72018 Preload REST requests on the experimental settings screen
https://github.com/woocommerce/woocommerce/pull/72018

Score: 4
Author: dmallory42
Source search: All recent Woo PR activity: updated:>=2026-12-09
Why it matched: keyword: feature flag; keyword: experiment
Touched areas:
- plugins/woocommerce/changelog/perf-settings-screen-preload-rest
- plugins/woocommerce/src/Internal/Admin/Screens/Settings/ChequeSettings.php
- plugins/woocommerce/src/Internal/Admin/Screens/Settings/SettingsScreen.php
- pnpm-lock.yaml
- pnpm-workspace.yaml

### #71977 Add Back in Stock Notifications setting under Products > Inventory
https://github.com/woocommerce/woocommerce/pull/71977

Score: 4
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-12-09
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

### #71928 [Email Editor] Add an experimental editor plugin for the post editor
https://github.com/woocommerce/woocommerce/pull/71928

Score: 4
Author: costasovo
Source search: All recent Woo PR activity: updated:>=2026-12-09
Why it matched: keyword: experiment; keyword: email template
Touched areas:
- packages/js/email-editor/changelog/wooplug-8332-email-editor-plugin
- packages/js/email-editor/src/disable-collab.ts
- packages/js/email-editor/src/editor-plugin/email-editor-plugin.tsx
- packages/js/email-editor/src/editor-plugin/index.ts
- packages/js/email-editor/src/editor-plugin/test/email-editor-plugin.spec.tsx
- packages/js/email-editor/src/editor-plugin/test/index.spec.ts
- packages/js/email-editor/src/editor.tsx
- packages/js/email-editor/src/global.d.ts

### #71803 Make WooCommerce blocks work with full-page client-side navigation
https://github.com/woocommerce/woocommerce/pull/71803

Score: 4
Author: dinhtungdu
Source search: All recent Woo PR activity: updated:>=2026-12-09
Why it matched: keyword: experiment; keyword: navigation
Touched areas:
- docs/block-development/reference/block-references.md
- plugins/woocommerce/changelog/fix-flag-script-modules-client-navigation
- plugins/woocommerce/client/blocks/assets/js/blocks/add-to-cart-with-options/grouped-product-selector/product-item-label/block.json
- plugins/woocommerce/client/blocks/assets/js/blocks/category-description/block.json
- plugins/woocommerce/client/blocks/assets/js/blocks/category-title/block.json
- plugins/woocommerce/client/blocks/assets/js/blocks/coming-soon/block.json
- plugins/woocommerce/client/blocks/assets/js/blocks/mini-cart/frontend.ts
- plugins/woocommerce/client/blocks/assets/js/blocks/mini-cart/mini-cart-contents/block.json

### #72040 Rename Back in Stock Notifications enabled check to is_enabled()
https://github.com/woocommerce/woocommerce/pull/72040

Score: 3
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-12-09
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
Woo PR: #71803 Make WooCommerce blocks work with full-page client-side navigation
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
