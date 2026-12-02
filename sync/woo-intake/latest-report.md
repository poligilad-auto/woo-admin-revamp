# Future Woo intake report

Generated: 2026-12-02
Source: woocommerce/woocommerce
Auto-merge gate: hold

## What the bot checked

- All recent Woo PR activity: all PRs matching `updated:>=2026-11-25`.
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
Source search: All recent Woo PR activity: updated:>=2026-11-25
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

### #64490 Move Back in Stock Notifications activation from wp-config flag to a Features setting
https://github.com/woocommerce/woocommerce/pull/64490

Score: 8
Author: opr
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: keyword: settings ui; keyword: feature flag; keyword: experiment; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/bis-features-screen-toggle
- plugins/woocommerce/includes/class-wc-install.php
- plugins/woocommerce/includes/class-woocommerce.php
- plugins/woocommerce/includes/wc-update-functions.php
- plugins/woocommerce/phpstan-baseline.neon
- plugins/woocommerce/src/Internal/DataStores/StockNotifications/StockNotificationsDataStore.php
- plugins/woocommerce/src/Internal/Features/FeaturesController.php
- plugins/woocommerce/src/Internal/StockNotifications/StockNotifications.php

### #70550 Allow decimal quantity for order items in the admin order editor
https://github.com/woocommerce/woocommerce/pull/70550

Score: 5
Author: anuj-rathore24
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/includes/admin; keyword: order edit; keyword: navigation
Touched areas:
- plugins/woocommerce/changelog/fix-order-item-qty-step-validation
- plugins/woocommerce/client/legacy/js/admin/meta-boxes-order.js
- plugins/woocommerce/includes/admin/meta-boxes/views/html-order-item.php
- plugins/woocommerce/includes/admin/meta-boxes/views/html-order-items.php
- plugins/woocommerce/includes/class-wc-ajax.php
- plugins/woocommerce/src/Internal/Admin/Orders/ItemQuantityLimits.php
- plugins/woocommerce/tests/e2e/tests/order/order-item-quantity-validation.spec.ts
- plugins/woocommerce/tests/php/includes/class-wc-ajax-test.php

### #71534 Make email template editing easier to find
https://github.com/woocommerce/woocommerce/pull/71534

Score: 4
Author: pavel-mailpoet
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: keyword: email template; keyword: navigation
Touched areas:
- packages/js/email-editor/changelog/update-stomail-8783-template-area-toolbar
- packages/js/email-editor/src/blocks/core/template-area.tsx
- packages/js/email-editor/src/blocks/core/test/template-area.spec.tsx
- packages/js/email-editor/src/blocks/index.ts
- packages/js/email-editor/src/components/block-editor/editor.tsx
- packages/js/email-editor/src/components/block-editor/style.scss
- packages/js/email-editor/src/components/sidebar/block-compatibility-warnings.tsx
- packages/js/email-editor/src/components/sidebar/edit-template-modal.tsx

### #71432 [Backport to release/11.4] Add a Stock notifications report to Analytics
https://github.com/woocommerce/woocommerce/pull/71432

Score: 4
Author: woocommercebot
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/client/admin/client/analytics; path: plugins/woocommerce/src/Admin; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/add-wooplug-7570-stock-notifications-analytics-report
- plugins/woocommerce/client/admin/client/analytics/components/report-table/style.scss
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/config.js
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/index.js
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/table.js
- plugins/woocommerce/client/admin/client/analytics/report/use-reports.js
- plugins/woocommerce/src/Admin/API/Init.php
- plugins/woocommerce/src/Admin/API/Reports/Export/Controller.php

### #71365 Prototype: Features for AI assistants switch, suggested from AI shopping health
https://github.com/woocommerce/woocommerce/pull/71365

Score: 4
Author: poligilad-auto
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: keyword: feature flag; keyword: experiment
Touched areas:
- plugins/woocommerce/changelog/add-ai-assistant-experiments-switch
- plugins/woocommerce/client/admin/client/sales-readiness/components/experiments-notice.tsx
- plugins/woocommerce/client/admin/client/sales-readiness/index.tsx
- plugins/woocommerce/client/admin/client/sales-readiness/test/experiments-notice.test.tsx
- plugins/woocommerce/client/admin/client/sales-readiness/types.ts
- plugins/woocommerce/src/Internal/AgentReadiness/AiAssistantExperiments.php
- plugins/woocommerce/src/Internal/AgentReadiness/ReadinessCheckPage.php
- plugins/woocommerce/src/Internal/AgentReadiness/ReadinessRestController.php

### #70667 Add stock notification columns to the Analytics Stock report
https://github.com/woocommerce/woocommerce/pull/70667

Score: 4
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/client/admin/client/analytics; path: plugins/woocommerce/src/Admin; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/add-stock-report-notification-columns
- plugins/woocommerce/client/admin/client/analytics/report/stock/table.js
- plugins/woocommerce/src/Admin/API/Reports/Stock/Controller.php
- plugins/woocommerce/src/Internal/StockNotifications/StockNotifications.php
- plugins/woocommerce/src/Internal/StockNotifications/StockReportColumns.php
- plugins/woocommerce/tests/php/src/Admin/API/Reports/Stock/ControllerTest.php
- plugins/woocommerce/tests/php/src/Internal/StockNotifications/StockNotificationsFeatureTrait.php

### #69024 Add a Stock notifications report to Analytics
https://github.com/woocommerce/woocommerce/pull/69024

Score: 4
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/client/admin/client/analytics; path: plugins/woocommerce/src/Admin; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/add-wooplug-7570-stock-notifications-analytics-report
- plugins/woocommerce/client/admin/client/analytics/components/report-table/style.scss
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/config.js
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/index.js
- plugins/woocommerce/client/admin/client/analytics/report/stock-notifications/table.js
- plugins/woocommerce/client/admin/client/analytics/report/use-reports.js
- plugins/woocommerce/src/Admin/API/Init.php
- plugins/woocommerce/src/Admin/API/Reports/Export/Controller.php

### #64510 Add a Back in Stock Notifications tab to My Account (RSM-444)
https://github.com/woocommerce/woocommerce/pull/64510

Score: 4
Author: opr
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: keyword: rsm; keyword: stock notification
Touched areas:
- plugins/woocommerce/src/Internal/DataStores/StockNotifications/StockNotificationsDataStore.php
- plugins/woocommerce/src/Internal/StockNotifications/Frontend/MyAccountEndpoint.php
- plugins/woocommerce/src/Internal/StockNotifications/NotificationQuery.php
- plugins/woocommerce/src/Internal/StockNotifications/StockNotifications.php
- plugins/woocommerce/templates/myaccount/stock-notifications.php
- plugins/woocommerce/tests/e2e-pw/tests/back-in-stock-notifications/my-account.spec.ts
- plugins/woocommerce/tests/e2e-pw/utils/back-in-stock-notifications.ts
- plugins/woocommerce/tests/php/src/Internal/StockNotifications/Frontend/MyAccountEndpointTests.php

### #69984 Bucket Stock notifications report intervals with per-row DST offsets
https://github.com/woocommerce/woocommerce/pull/69984

Score: 3
Author: xristos3490
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/src/Admin; keyword: stock notification
Touched areas:
- plugins/woocommerce/changelog/fix-stock-notifications-report-dst-buckets
- plugins/woocommerce/src/Admin/API/Reports/StockNotifications/DataStore.php
- plugins/woocommerce/src/Admin/API/Reports/StockNotifications/Stats/DataStore.php
- plugins/woocommerce/src/Admin/API/Reports/TimeInterval.php
- plugins/woocommerce/src/Internal/Admin/Reports/HposLegacyOrderReportQueryBuilder.php
- plugins/woocommerce/tests/php/src/Admin/API/Reports/StockNotifications/Stats/ControllerTest.php
- plugins/woocommerce/tests/php/src/Admin/API/Reports/TimeIntervalTest.php

### #69170 Add experimental block editor for product descriptions
https://github.com/woocommerce/woocommerce/pull/69170

Score: 3
Author: businessbloomer
Source search: All recent Woo PR activity: updated:>=2026-11-25
Why it matched: path: plugins/woocommerce/includes/admin; keyword: experiment
Touched areas:
- plugins/woocommerce/changelog/add-product-description-block-editor
- plugins/woocommerce/client/legacy/js/admin/meta-boxes-product-variation.js
- plugins/woocommerce/client/legacy/js/admin/product-block-editor.js
- plugins/woocommerce/includes/admin/class-wc-admin-assets.php
- plugins/woocommerce/includes/admin/class-wc-admin-post-types.php
- plugins/woocommerce/includes/class-wc-post-types.php
- plugins/woocommerce/src/Internal/Features/FeaturesController.php
- plugins/woocommerce/tests/php/includes/admin/class-wc-admin-post-types-test.php

## Surface ownership policy

### Analytics dashboard
Mode: vision-owned
Owner: Future Woo design
Woo PR: #71432 [Backport to release/11.4] Add a Stock notifications report to Analytics
Intent: default
Action: report-only
Designer review path: Analytics
Matched by: path: plugins/woocommerce/client/admin/client/analytics; keyword: analytics
Auto-apply: skipped; this stays visible without overwriting the Future Woo surface.
- Future Woo owns a super-future version of this surface, so Woo core changes stay visible without automatically overwriting it.

### Analytics dashboard
Mode: vision-owned
Owner: Future Woo design
Woo PR: #70667 Add stock notification columns to the Analytics Stock report
Intent: default
Action: report-only
Designer review path: Analytics
Matched by: path: plugins/woocommerce/client/admin/client/analytics; keyword: analytics
Auto-apply: skipped; this stays visible without overwriting the Future Woo surface.
- Future Woo owns a super-future version of this surface, so Woo core changes stay visible without automatically overwriting it.

### Analytics dashboard
Mode: vision-owned
Owner: Future Woo design
Woo PR: #69024 Add a Stock notifications report to Analytics
Intent: default
Action: report-only
Designer review path: Analytics
Matched by: path: plugins/woocommerce/client/admin/client/analytics; keyword: analytics
Auto-apply: skipped; this stays visible without overwriting the Future Woo surface.
- Future Woo owns a super-future version of this surface, so Woo core changes stay visible without automatically overwriting it.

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

## Patch adapters

No patch adapters matched this run.

## Designer review paths

- Products > All Products
- WooCommerce admin rail
- Analytics
- WooCommerce > Settings

## How to read this

- If the gate says `merge`, the bot is allowed to merge this PR after it creates it.
- If the gate says `hold`, the bot leaves a draft PR and this report is the handoff.
- A candidate here is not a promise that the patch applied. It is a designer-relevant Woo change the bot noticed and tried to keep visible.
