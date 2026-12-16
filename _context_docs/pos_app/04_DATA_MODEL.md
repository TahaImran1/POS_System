# Terminal data model

| Status | Evidence | Interpretation |
| --- | --- | --- |
| IMPLEMENTED | `src/db/client.ts initDb`, `src/db/schema.sql.ts schemaSql`, `src/db/schema.ts` | SQLite WASM uses the bootstrap DDL plus startup ALTERs. Drizzle maps JS fields to SQLite columns. The catalog below represents fresh startup DDL executed in an isolated in-memory SQLite check. |
| PARTIAL | `src/db/migrations/0000_ancient_dragon_man.sql`, `src/db/migrations/meta/_journal.json`, `src/db/migrations/meta/0000_snapshot.json`, `drizzle.config.ts`, `src/db/client.ts initDb` | The checked-in generation history has one migration with 15 tables. Startup applies 28 tables through a separate path. Existing databases retain their original column definitions where CREATE IF NOT EXISTS skips a table. The migration names are `cash_drops`, `cash_sessions`, `inventory`, `nodes`, `pricelist_items`, `pricelists`, `product_bom`, `product_taxes`, `products`, `sale_item_modifiers`, `sale_items`, `sales`, `sync_events`, `sync_ledger`, `tax_groups`. |
| MISSING | `src/db/schema.ts sales_audit_logs`, `src/db/schema.sql.ts schemaSql`, `src/db/client.ts initDb/safeAlter` | ORM mapping exists. Runtime bootstrap omits the table and silently catches the ALTER failure. The scratch SQLite check reproduced the missing table. |
| PARTIAL | `src/db/client.ts initDb`, `src/db/schema.sql.ts schemaSql` | FK declarations below are DDL evidence. The app has no explicit foreign_keys PRAGMA in its bootstrap. UNKNOWN whether enforcement is enabled by the deployed WASM build. |

## Fresh runtime columns and keys

Each row cites the same-named SQL table in `src/db/schema.sql.ts schemaSql` and ORM export in `src/db/schema.ts`; runtime-added columns come from `src/db/client.ts initDb/safeAlter`. PK means primary key. NN means NOT NULL. A suffix after = is the SQL default. FKs use NO ACTION for update and delete. Columns without NN are nullable.

| Status | Table | Columns | Declared FKs and additional unique keys |
| --- | --- | --- | --- |
| IMPLEMENTED | `app_settings` | `setting_id` TEXT PK NN, `key` TEXT NN, `value` TEXT NN, `updated_at` INTEGER | UNIQUE `key` |
| IMPLEMENTED | `cash_drops` | `drop_id` TEXT PK NN, `session_id` TEXT NN, `type` TEXT NN, `amount` REAL NN, `reason` TEXT, `created_at` INTEGER | `session_id` → `cash_sessions.session_id` |
| IMPLEMENTED | `cash_sessions` | `session_id` TEXT PK NN, `node_id` TEXT NN, `cashier_name` TEXT NN, `opening_balance` REAL NN=`0`, `expected_closing_balance` REAL=`0`, `closing_cash_counted` REAL, `cash_variance` REAL, `closing_notes_breakdown` TEXT, `closing_note` TEXT, `status` TEXT NN=`'OPEN'`, `opened_at` INTEGER, `closed_at` INTEGER | `node_id` → `nodes.node_id` |
| IMPLEMENTED | `damaged_expired_hold` | `hold_id` TEXT PK NN, `sale_return_id` TEXT, `product_id` TEXT NN, `quantity` REAL NN, `cost_price` REAL NN, `condition` TEXT NN=`'DAMAGED_HOLD'`, `status` TEXT NN=`'PENDING_CLAIM'`, `reclaimed_vendor_id` TEXT, `debit_note_id` TEXT, `created_at` INTEGER | `reclaimed_vendor_id` → `vendors.vendor_id`<br>`product_id` → `products.product_id`<br>`sale_return_id` → `sales_returns.return_id` |
| IMPLEMENTED | `inventory` | `inventory_id` TEXT PK NN, `node_id` TEXT NN, `product_id` TEXT NN, `quantity` REAL NN=`0`, `min_stock_alert` REAL NN=`0`, `last_updated` INTEGER | `product_id` → `products.product_id`<br>`node_id` → `nodes.node_id` |
| IMPLEMENTED | `inventory_logs` | `log_id` TEXT PK NN, `node_id` TEXT, `product_id` TEXT NN, `movement_type` TEXT NN, `quantity_change` REAL NN, `quantity_after` REAL NN, `reference_note` TEXT, `user_name` TEXT, `created_at` INTEGER | None declared |
| IMPLEMENTED | `nodes` | `node_id` TEXT PK NN, `parent_node_id` TEXT, `node_type` TEXT NN, `location_name` TEXT NN | None declared |
| IMPLEMENTED | `pricelist_items` | `item_id` TEXT PK NN, `pricelist_id` TEXT NN, `product_id` TEXT NN, `fixed_price` REAL NN | `product_id` → `products.product_id`<br>`pricelist_id` → `pricelists.pricelist_id` |
| IMPLEMENTED | `pricelists` | `pricelist_id` TEXT PK NN, `name` TEXT NN, `currency` TEXT NN=`'PKR'` | None declared |
| IMPLEMENTED | `product_barcodes` | `barcode_id` TEXT PK NN, `barcode` TEXT NN, `product_id` TEXT NN, `uom_id` TEXT, `created_at` INTEGER | `uom_id` → `product_uom.uom_id`<br>`product_id` → `products.product_id`<br>UNIQUE `barcode` |
| IMPLEMENTED | `product_bom` | `bom_id` TEXT PK NN, `parent_product_id` TEXT NN, `ingredient_product_id` TEXT NN, `quantity_required` REAL NN, `uom` TEXT NN | `ingredient_product_id` → `products.product_id`<br>`parent_product_id` → `products.product_id` |
| IMPLEMENTED | `product_price_history` | `history_id` TEXT PK NN, `product_id` TEXT NN, `old_price` REAL NN, `new_price` REAL NN, `change_reason` TEXT, `user_name` TEXT, `created_at` INTEGER | `product_id` → `products.product_id` |
| IMPLEMENTED | `product_taxes` | `product_tax_id` TEXT PK NN, `product_id` TEXT NN, `tax_group_id` TEXT NN | `tax_group_id` → `tax_groups.tax_group_id`<br>`product_id` → `products.product_id` |
| IMPLEMENTED | `product_uom` | `uom_id` TEXT PK NN, `product_id` TEXT NN, `uom_name` TEXT NN, `multiplier_to_base` REAL NN=`1`, `cost_price` REAL NN=`0`, `selling_price` REAL NN=`0`, `is_base_uom` INTEGER NN=`0`, `created_at` INTEGER | `product_id` → `products.product_id` |
| IMPLEMENTED | `products` | `product_id` TEXT PK NN, `barcode` TEXT, `name` TEXT NN, `product_type` TEXT NN, `default_price` REAL NN=`0`, `cost_price` REAL NN=`0`, `uom` TEXT NN=`'PCS'`, `image` TEXT, `description` TEXT, `category` TEXT=`'misc'`, `base_uom` TEXT=`'PCS'` | UNIQUE `barcode` |
| IMPLEMENTED | `sale_item_modifiers` | `modifier_id` TEXT PK NN, `sale_item_id` TEXT NN, `modifier_name` TEXT NN, `price_override` REAL NN | `sale_item_id` → `sale_items.sale_item_id` |
| IMPLEMENTED | `sale_items` | `sale_item_id` TEXT PK NN, `sale_id` TEXT NN, `product_id` TEXT NN, `quantity` REAL NN, `unit_price` REAL NN, `tax_amount` REAL NN, `line_total` REAL NN | `product_id` → `products.product_id`<br>`sale_id` → `sales.sale_id` |
| IMPLEMENTED | `sales` | `sale_id` TEXT PK NN, `node_id` TEXT NN, `session_id` TEXT NN, `subtotal` REAL NN, `tax_total` REAL NN, `discount_total` REAL NN, `net_total` REAL NN, `payment_method` TEXT NN, `order_type` TEXT NN=`'TAKEAWAY'`, `extra_attributes` TEXT, `created_at` INTEGER, `origin_branch_id` TEXT, `origin_pos_id` TEXT, `origin_user_id` TEXT, `synced` INTEGER NN=`0`, `updated_at` INTEGER | `session_id` → `cash_sessions.session_id`<br>`node_id` → `nodes.node_id` |
| IMPLEMENTED | `sales_return_items` | `return_item_id` TEXT PK NN, `return_id` TEXT NN, `sale_item_id` TEXT, `product_id` TEXT NN, `quantity_returned` REAL NN, `old_unit_price` REAL NN, `item_condition` TEXT NN=`'RESTOCKABLE'`, `refund_subtotal` REAL NN | `product_id` → `products.product_id`<br>`return_id` → `sales_returns.return_id` |
| IMPLEMENTED | `sales_returns` | `return_id` TEXT PK NN, `origin_sale_id` TEXT NN, `session_id` TEXT, `node_id` TEXT, `return_type` TEXT NN=`'PARTIAL'`, `total_refund_credit` REAL NN=`0`, `total_new_charges` REAL NN=`0`, `net_settlement` REAL NN=`0`, `refund_method` TEXT NN=`'Cash'`, `user_name` TEXT, `reason` TEXT, `created_at` INTEGER | `origin_sale_id` → `sales.sale_id` |
| IMPLEMENTED | `sync_events` | `event_id` TEXT PK NN, `origin_node_id` TEXT NN, `table_name` TEXT NN, `action` TEXT NN, `payload` TEXT NN, `created_at` INTEGER | `origin_node_id` → `nodes.node_id` |
| IMPLEMENTED | `sync_ledger` | `sync_id` TEXT PK NN, `source_node_id` TEXT NN, `target_node_id` TEXT NN, `last_synced_event_id` TEXT, `last_sync_time` INTEGER | `last_synced_event_id` → `sync_events.event_id`<br>`target_node_id` → `nodes.node_id`<br>`source_node_id` → `nodes.node_id` |
| IMPLEMENTED | `tax_groups` | `tax_group_id` TEXT PK NN, `name` TEXT NN, `rate_percentage` REAL NN, `is_inclusive` INTEGER NN, `tax_type` TEXT NN=`'ITEM'`, `is_active` INTEGER NN=`1`, `parent_tax_id` TEXT | None declared |
| IMPLEMENTED | `users` | `user_id` TEXT PK NN, `username` TEXT NN, `name` TEXT NN, `pin` TEXT NN, `role` TEXT NN=`'SALESPERSON'`, `designation` TEXT NN=`'Staff Member'`, `rights` TEXT, `reports_to_user_id` TEXT, `node_id` TEXT, `created_at` INTEGER | `reports_to_user_id` → `users.user_id`<br>`node_id` → `nodes.node_id`<br>UNIQUE `username` |
| IMPLEMENTED | `vendor_payments` | `payment_id` TEXT PK NN, `vendor_id` TEXT NN, `po_id` TEXT, `session_id` TEXT, `amount` REAL NN, `debit_note_amount` REAL NN=`0`, `payment_method` TEXT NN=`'Cash'`, `user_name` TEXT, `notes` TEXT, `created_at` INTEGER | `session_id` → `cash_sessions.session_id`<br>`vendor_id` → `vendors.vendor_id` |
| IMPLEMENTED | `vendor_product_prices` | `id` TEXT PK NN, `vendor_id` TEXT NN, `product_id` TEXT NN, `uom_name` TEXT NN=`'PCS'`, `last_buying_price` REAL NN=`0`, `updated_at` INTEGER | `product_id` → `products.product_id`<br>`vendor_id` → `vendors.vendor_id` |
| IMPLEMENTED | `vendor_purchases` | `purchase_id` TEXT PK NN, `vendor_id` TEXT NN, `po_id` TEXT NN, `product_id` TEXT NN, `product_name` TEXT NN, `product_barcode` TEXT, `quantity` REAL NN, `uom_name` TEXT NN=`'PCS'`, `uom_multiplier` REAL NN=`1`, `unit_cost` REAL NN=`0`, `total_cost` REAL NN=`0`, `reference_note` TEXT, `user_name` TEXT, `created_at` INTEGER NN | `product_id` → `products.product_id`<br>`vendor_id` → `vendors.vendor_id` |
| IMPLEMENTED | `vendors` | `vendor_id` TEXT PK NN, `name` TEXT NN, `company_name` TEXT, `phone` TEXT, `email` TEXT, `address` TEXT, `balance` REAL NN=`0`, `created_at` INTEGER | None declared |

`src/db/schema.ts sales_audit_logs` declares `audit_id` TEXT PK, `sale_id` TEXT NN FK to `sales.sale_id`, `modified_by_user_id`, `shift_session_id`, `action_type`, `old_snapshot_json`, `new_snapshot_json` and `reason_note` TEXT NN, `synced` INTEGER NN DEFAULT 0, and `created_at` INTEGER NN. Only `sale_id` has a declared FK.

## Relationships

Dashed edges below show declared fresh SQLite foreign keys, all sourced from `src/db/schema.sql.ts schemaSql`. Logical-only links include `nodes.parent_node_id`, `inventory_logs.node_id/product_id`, `tax_groups.parent_tax_id`, `sales.origin_*`, `sales_returns.session_id/node_id`, `sales_return_items.sale_item_id`, `damaged_expired_hold.debit_note_id` and the two vendor `po_id` columns.

```mermaid
erDiagram
    cash_sessions ||..o{ cash_drops : session_id
    nodes ||..o{ cash_sessions : node_id
    vendors o|..o{ damaged_expired_hold : reclaimed_vendor_id
    products ||..o{ damaged_expired_hold : product_id
    sales_returns o|..o{ damaged_expired_hold : sale_return_id
    products ||..o{ inventory : product_id
    nodes ||..o{ inventory : node_id
    products ||..o{ pricelist_items : product_id
    pricelists ||..o{ pricelist_items : pricelist_id
    product_uom o|..o{ product_barcodes : uom_id
    products ||..o{ product_barcodes : product_id
    products ||..o{ product_bom : ingredient_product_id
    products ||..o{ product_bom : parent_product_id
    products ||..o{ product_price_history : product_id
    tax_groups ||..o{ product_taxes : tax_group_id
    products ||..o{ product_taxes : product_id
    products ||..o{ product_uom : product_id
    sale_items ||..o{ sale_item_modifiers : sale_item_id
    products ||..o{ sale_items : product_id
    sales ||..o{ sale_items : sale_id
    cash_sessions ||..o{ sales : session_id
    nodes ||..o{ sales : node_id
    products ||..o{ sales_return_items : product_id
    sales_returns ||..o{ sales_return_items : return_id
    sales ||..o{ sales_returns : origin_sale_id
    nodes ||..o{ sync_events : origin_node_id
    sync_events o|..o{ sync_ledger : last_synced_event_id
    nodes ||..o{ sync_ledger : target_node_id
    nodes ||..o{ sync_ledger : source_node_id
    users o|..o{ users : reports_to_user_id
    nodes o|..o{ users : node_id
    cash_sessions o|..o{ vendor_payments : session_id
    vendors ||..o{ vendor_payments : vendor_id
    products ||..o{ vendor_product_prices : product_id
    vendors ||..o{ vendor_product_prices : vendor_id
    products ||..o{ vendor_purchases : product_id
    vendors ||..o{ vendor_purchases : vendor_id
    inventory_logs
    app_settings
```

## Forecasting and financial semantics

| Status | Question | Evidence and consequence |
| --- | --- | --- |
| IMPLEMENTED | Timestamped sale lines | `src/services/bomService.ts processSale` writes epoch milliseconds to `sales.created_at`. Join `sale_items.sale_id` to `sales.sale_id` for product and quantity at sale time. No independent line timestamp, UOM identity or multiplier, product name snapshot, item discount, tax version, or per-line cost. Stored line total is quantity × unit price. |
| IMPLEMENTED | Timestamped movements | `src/services/bomService.ts deductInventoryStock, restockProduct, processBatchInventoryAdjustment, processSalesReturnExchange` writes epoch-ms `inventory_logs.created_at`, signed quantity, and resulting balance. References are text, and holding damaged/expired returns can log a positive movement without increasing stock. Sale clamp can make recorded and actual deltas disagree. |
| PARTIAL | Forecasting inputs | Use ledger and header timestamps for local history, with return/exchange and unit normalization caveats. `src/services/bomService.ts processSale` drops unavailable uploads, and return exchange issue lines are movements plus aggregate charges instead of individual sale lines. Central completeness is UNKNOWN. |
| PARTIAL | Money | SQLite REAL and JS number for totals, rates, costs, prices and balances. `src/stores/useCartStore.ts subtotal, taxes, total`, `src/services/bomService.ts processSale`, `src/db/schema.ts sales, sale_items, vendor_payments`. Per-sale currency, tender splits, tendered cash and change are absent from stored sales. |
| PARTIAL | Stock | SQLite REAL for base-unit stock, UOM multipliers and movements. Checkout multiplies selected units by multiplier for deduction. Return service uses stored sale quantity directly. Product-only lookup and absence of a node/product unique key undermine branch balance and concurrency. `src/db/schema.ts inventory, product_uom`, `src/services/bomService.ts deductInventoryStock, processSalesReturnExchange`. |
| PARTIAL | JSON and time | `src/db/schema.ts users, app_settings, sales, sync_events` maps rights as JSON array and payloads/notes/extra attributes to text. Integer timestamps predominate. `src/stores/useMasterDbStore.ts saveSettings` supplies a Date to `app_settings.updated_at`, which is declared as a plain integer without a Drizzle timestamp mode. |

## Tracked legacy SQLite artifact

`pos_local.sqlite` schema catalog was read with Node SQLite immutable/read-only and `PRAGMA quick_check` returned ok. The tracked `pos_local.sqlite-wal` is empty and `pos_local.sqlite-shm` is a sidecar. `src/db/client.ts initDb` and `electron/main.cjs load-local-db` select the configured `pos.sqlite`, AppData, OPFS or IndexedDB snapshots. Legacy data rows and deployed files are UNKNOWN. The artifact predates the current renderer. A schema-only clone through the bootstrap rules would still lack cashier_name in cash_sessions, image/description in products, currency in pricelists and payload in sync_events. Existing CREATE IF NOT EXISTS tables keep those legacy shapes and initDb has no ALTER for these columns. Real legacy customer migration remains UNKNOWN. The artifact tables are listed below.

| Status | Table | Columns | Declared FKs and additional unique keys |
| --- | --- | --- | --- |
| PARTIAL | `cash_sessions` | `session_id` TEXT PK, `node_id` TEXT NN, `cashier_user_id` TEXT NN, `opening_balance` REAL NN, `cash_sales_total` REAL=`0`, `bank_sales_total` REAL=`0`, `credit_sales_total` REAL=`0`, `closing_cash_counted` REAL, `cash_variance` REAL, `status` TEXT NN, `opened_at` TEXT NN, `closed_at` TEXT | None declared |
| PARTIAL | `customers` | `customer_id` TEXT PK, `pricelist_id` TEXT, `name` TEXT NN, `phone` TEXT, `credit_limit` REAL=`0`, `current_balance` REAL=`0` | None declared |
| PARTIAL | `inventory` | `inventory_id` TEXT PK, `node_id` TEXT NN, `product_id` TEXT NN, `quantity` REAL NN=`0`, `min_stock_alert` REAL=`10`, `last_updated` TEXT NN | None declared |
| PARTIAL | `nodes` | `node_id` TEXT PK, `parent_node_id` TEXT, `node_type` TEXT NN, `location_name` TEXT NN, `created_at` TEXT NN | None declared |
| PARTIAL | `pos_config` | `config_id` TEXT PK, `node_id` TEXT NN, `industry_mode` TEXT NN, `enable_kds` INTEGER=`0`, `enable_table_mgmt` INTEGER=`0` | None declared |
| PARTIAL | `pricelists` | `pricelist_id` TEXT PK, `name` TEXT NN, `discount_factor` REAL=`1.0` | None declared |
| PARTIAL | `product_bom` | `bom_id` TEXT PK, `parent_product_id` TEXT NN, `ingredient_product_id` TEXT NN, `quantity_required` REAL NN, `uom` TEXT NN | None declared |
| PARTIAL | `products` | `product_id` TEXT PK, `barcode` TEXT, `sku` TEXT NN, `name` TEXT NN, `product_type` TEXT NN, `default_price` REAL NN, `uom` TEXT NN=`'PCS'`, `attributes_json` TEXT | UNIQUE `barcode` |
| PARTIAL | `sale_items` | `sale_item_id` TEXT PK, `sale_id` TEXT NN, `product_id` TEXT NN, `quantity` REAL NN, `unit_price` REAL NN, `tax_amount` REAL NN, `line_total` REAL NN, `modifiers_json` TEXT | None declared |
| PARTIAL | `sales` | `sale_id` TEXT PK, `node_id` TEXT NN, `session_id` TEXT NN, `customer_id` TEXT, `subtotal` REAL NN, `tax_total` REAL NN, `discount_total` REAL=`0`, `net_total` REAL NN, `payment_method` TEXT NN, `order_type` TEXT=`'TAKEAWAY'`, `extra_attributes_json` TEXT, `created_at` TEXT NN | None declared |
| PARTIAL | `sync_events` | `event_id` TEXT PK, `origin_node_id` TEXT NN, `table_name` TEXT NN, `action` TEXT NN, `payload_json` TEXT NN, `is_synced` INTEGER=`0`, `created_at` TEXT NN | None declared |
| PARTIAL | `tax_groups` | `tax_group_id` TEXT PK, `name` TEXT NN, `rate_percentage` REAL NN, `is_inclusive` INTEGER=`1` | None declared |

## Non-SQL collections

| Status | Key or collection | Owner and shape |
| --- | --- | --- |
| IMPLEMENTED | IndexedDB `pos_offline_db/backup/sqlite_file` | `src/db/client.ts loadFromIndexedDB, saveToIndexedDB` stores one Uint8Array snapshot under a fixed key. |
| IMPLEMENTED | localStorage `pos_universal_node_config` | `src/stores/useNodeConfigStore.ts useNodeConfigStore` serializes `src/types/nodeConfig.ts NodeConfig`, including node identity, role, branch/register IDs, storage folder, upstream credentials and sync flags. |
| IMPLEMENTED | localStorage `pos_terminals_list, pos_active_mode, pos_active_store_name` | `src/stores/useSettingsStore.ts useSettingsStore` stores terminal array, mode and display name. |
| IMPLEMENTED | sessionStorage `pos_active_view` | `src/App.vue currentAppView watcher` stores a view name. |
| PARTIAL | Pinia tickets/tables/PO drafts, local customer list | `src/stores/useCartStore.ts useCartStore`, `src/stores/useTableStore.ts useTableStore`, `src/stores/usePurchaseOrderStore.ts usePurchaseOrderStore`, `src/components/modals/CustomerModal.vue handleSaveCustomer`. Memory-only business drafts and mock floor/customer state. |
