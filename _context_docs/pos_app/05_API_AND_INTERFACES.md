# Terminal API and service contracts

## Outbound HTTP and browser requests

The terminal defines no inbound application HTTP routes. `src/main.ts createApp` is the renderer entry, `electron/main.cjs` creates a window and IPC handlers, and `package.json scripts.server` points to an absent local file.

| Status | Destination and caller | Request, auth | Response and client behavior |
| --- | --- | --- | --- |
| IMPLEMENTED | GET /health, `src/stores/useMasterDbStore.ts testConnection` | Configured Master base, defaults to localhost:3000. No credentials passed, 3 s timeout. | `../pos_backend/src/index.ts /health` returns status, database, node, server_time and mode. Terminal reads only HTTP success and sets status/time/boolean. Body DEGRADED can appear connected. |
| PARTIAL | POST /api/nodes, `useMasterDbStore.ts addNode` | JSON node_id (generated), parent_node_id?, node_type, location_name; only after local insert and connected state. Content-Type only. | Response uninspected; rejection logged. Route MISSING in sibling checkout after checking `../pos_backend/src/index.ts` registrations and literal route scan of `../pos_backend/src`. Local update/delete do not send HTTP. |
| PARTIAL | POST /api/orders, `src/services/bomService.ts processSale` | JSON order_id, node_id, session_id, subtotal, tax_total, net_total, payment_method, created_at (ms), lines of product_id, product_name (literal Item), qty, unit_price, tax_amount, price_subtotal. Content-Type only. | `../pos_backend/src/routes/orders.ts orderRoutes` returns status/order_id or 500 error. Client neither awaits nor parses status, swallows rejection, and has no retry. UOM conversion and discount details omitted. Backend deducts BOM ingredients **or** SKU; terminal deducts ingredients when applicable plus SKU. |
| PARTIAL | GET /api/reports/sales, `src/views/ManagerPortalView.vue loadSalesReport` | No parameters/auth, 3 s timeout. | `../pos_backend/src/routes/orders.ts orderRoutes` returns sales (latest 100 rows) and summary. Client maps order_id/sale_id and money/date fields, dedupes against local sale IDs, recomputes merge totals and falls back to local. Backend summary is unused. Sibling dashboard reads the same route via `../pos_dashboard/src/app/dashboard/page.tsx`. |
| MISSING | WebSocket /ws/sync | `useMasterDbStore.ts wsSyncUrl/saveSettings` saves the URL. No WebSocket client or bearer header in live src/electron calls. | Sibling has `../pos_backend/src/routes/sync.ts syncRoutes`. No terminal subscribe/send contract in use. |
| IMPLEMENTED | GET GitHub latest-release API, `electron/main.cjs check-github-release-update` | GET api.github.com repos/TahaImran1/POS_System/releases/latest, User-Agent and GitHub JSON Accept headers, timeout 6 s, no token. | Compares tag against app version, returns version/title/notes/date/URLs or error. Chooses first .exe asset, otherwise release page. Live GitHub result UNKNOWN. |
| IMPLEMENTED | GET localhost:5173/, `electron/main.cjs createWindow` | Development probe with no auth. | Any resolved fetch triggers loadURL, rejection triggers loadFile and dev fallback. |
| IMPLEMENTED | External images/icons and release navigation | `index.html` Font Awesome 6.4.0 CSS, `vite.config.ts VitePWA` Flaticon manifest icon, `useProductStore.ts loadFromDb` and `ManagerPortalView.vue` ui-avatars name URL, `CreateProductModal.vue executeCreateProduct` configurable image URL and Unsplash fallback; `useUpdateStore.ts openDownloadPage` GitHub/release asset URL. No app auth attached. | Browser resources/navigation. Loaded resources and offline behavior UNKNOWN. |

## Electron IPC

All channels are invoked through `electron/preload.cjs electronAPI` and handled in `electron/main.cjs ipcMain.handle`. Context isolation and nodeIntegration disabled in `createWindow`. No per-channel PIN, role, or sender origin validation in these handlers.

| Status | Method / channel | Inputs | Results and callers |
| --- | --- | --- | --- |
| STUBBED (UI only) | directDbSync / direct-db-sync | connection {host, port, database, username, password?, ssl?, timeout_ms?}, node_id, branch_id, pos_id | Logs payload. {success:true,pulled_count:0,pushed_count:0,target_host,timestamp}. Called by unused `src/services/directDbSyncService.ts syncWithTarget`. |
| IMPLEMENTED | openDirectoryDialog / dialog:openDirectory | none | string directory or null. `InitialNodeSetupWizard.vue handleSelectFolderInWizard`, `DeveloperPortalView.vue handleSelectDiskFolder`. |
| PARTIAL | saveLocalDb / save-local-db | bytes, customFolder?; handler accepts wrapper or raw bytes | {success,error?}. SQLite magic/size gate, AppData temp+rename, optional custom copy. Custom failure does not propagate. `src/db/client.ts autoSave/saveDbToCustomFolder`. |
| IMPLEMENTED | loadLocalDb / load-local-db | customFolder? | Uint8Array or null. Custom then default path, magic check and catch. `src/db/client.ts initDb`. |
| IMPLEMENTED | getAppVersion / get-app-version | none | Electron app version string. Exposed; renderer update status uses version from check channel. |
| IMPLEMENTED | checkGitHubReleaseUpdate / check-github-release-update | none | {hasUpdate,currentVersion,latestVersion?,releaseTitle?,releaseNotes?,publishedAt?,downloadUrl?,htmlUrl?,error?}. `useUpdateStore.ts checkUpdate`. |
| IMPLEMENTED | openExternalUrl / open-external-url | URL string | HTTP(S) prefix accepted, hands to shell; returns {success,error?}. `useUpdateStore.ts openDownloadPage`. |

## Business services

Paths below are relative to `src/services/`. These calls run inside the renderer. The definitions provide no caller identity check or authorization. UI permission/approval checks are separate. Omitted optional values use the defaults summarized below or in the named declaration.

| Status | Path and function | Inputs | Return/side effects |
| --- | --- | --- | --- |
| IMPLEMENTED | `bomService.ts getBomRecipes` | None | BomRecipe[] or [] on load failure. Fields bom_id, parent_product_id, ingredient_product_id, quantity_required, uom. |
| IMPLEMENTED | `bomService.ts addIngredientToBom` | Recipe without bom_id | Inserts and returns recipe with UUID. |
| PARTIAL | `bomService.ts processSale` | Array {product_id,quantity,price,tax}, caller also supplies uom_multiplier; paymentMethod,total,subtotal,taxTotal,sessionId,nodeId,userName? | Promise of sale UUID even after caught local failures; separate header/line/stock writes and best-effort POST. |
| PARTIAL | `bomService.ts deductInventoryStock` (internal) | productId,qtyToDeduct,nodeId,movementType?=POS_SALE,refNote?,userName?=Cashier | Writes node/product stock and log. Returns void and catches errors. |
| IMPLEMENTED | `bomService.ts restockProduct` | productId,addQty,referenceNote?,userName?,nodeId? | New balance number, refreshes product store, throws on failure. Defaults Manual Vendor Restock / Store Manager / NODE_POS_001. |
| PARTIAL | `bomService.ts processBatchInventoryAdjustment` | BatchAdjustmentLine[] (product_id,qty_change,cost_price?,new_price?,uom_name?,uom_multiplier?,purchase_qty?,unit_cost?,total_cost?,reference_note?,movement_type?,vendor_id?), userName?,batchReason?,nodeId?,vendorId? | PO reference string. Separate cost/price, stock, movement, vendor price and purchase/payable writes. |
| IMPLEMENTED | `bomService.ts getAllPriceHistory/getAllInventoryLogs` | Optional productId for price history; none for movements | Enriched PriceHistoryLogItem[] / InventoryLogItem[], [] on load failure. |
| PARTIAL | `bomService.ts searchSalesForReturn` | Search string matching receipt ID, sale ID, product name or barcode | SaleForReturnDetails[] or []. Header totals plus lines with paid/returned/available quantities and old unit price. |
| PARTIAL | `bomService.ts processSalesReturnExchange` | ReturnExchangePayload: origin_sale_id, session_id?, node_id?, returned_items [{sale_item_id?,product_id,quantity_returned,old_unit_price,item_condition,reason?}], exchange_items? [{product_id,quantity,current_price}], refund_method,user_name,reason? | Return UUID. Inserts refund/exchange header and lines, adjusts stock or hold queue and records cash movement. No gateway call. |
| IMPLEMENTED | `taxService.ts getTaxGroups` | None | Active TaxGroup[] or [] on failure. |
| IMPLEMENTED | `taxService.ts createTaxGroup/updateTaxGroup/deleteTaxGroup` | Create TaxGroup without id/active/parent; update id and same payload; delete id | Create returns inserted group. Update returns void and versions tax rows. Delete returns void and deactivates. TaxGroup fields include name, rate_percentage, is_inclusive and tax_type. |
| PARTIAL | `taxService.ts calculateTaxesForProduct` | productId,price | {taxAmount,isInclusive} from active mapped tax groups. |
| IMPLEMENTED | `uomService.ts getUomsByCategory/getUomSymbol` | Category or code/name | StandardUOM[] or display symbol string from presets. |
| IMPLEMENTED | `uomService.ts getProductUOMs/saveProductUOMs` | Product ID; save also takes Partial<ProductUOM>[] | ProductUOM[] with row IDs, names, conversion, cost/sell, base flag and timestamps. Getter synthesizes a fallback base unit for existing SKU with no tiers. |
| PARTIAL | `uomService.ts resolveBarcode` | Barcode string | {found,product?,uom?,multiplier_to_base,selling_price,cost_price}. UOM mapping first; base product barcode second. Main scan path does not call this helper. |
| IMPLEMENTED | `vendorService.ts getVendors/createVendor` | None; create {name,company_name?,phone?,email?,address?,opening_balance?} | Vendor[] or [] on read error; created Vendor with balance and date. |
| IMPLEMENTED | `vendorService.ts getDamagedExpiredHoldQueue` | Optional status default PENDING_CLAIM | DamagedExpiredHoldItem[] with product identity, quantity, cost, conditions, claim status and timestamp. |
| PARTIAL | `vendorService.ts processVendorPaymentWithDebitNote` | {vendor_id,po_id?,session_id?,amount_paid,payment_method,selected_hold_ids?,user_name?,notes?} | Payment UUID; sets holds reclaimed, subtracts cash + note from balance, inserts payment and optional cash drop. |
| IMPLEMENTED | `vendorService.ts getVendorProductPrice/recordVendorProductPrice` | vendorId,productId,uomName (read default PCS), costPrice for write | Last price number/null; write returns void, catches errors. |
| IMPLEMENTED | `vendorService.ts getVendorPayments/getVendorPurchases` | None / optional vendorId | Enriched VendorPaymentRecord[] or VendorPurchaseRecord[], [] on caught read errors. |
| PARTIAL | `vendorService.ts backfillVendorPurchasesFromInventoryLogs` | None | Promise<void>. Derives historical purchase rows from positive or restock-like stock logs, estimates costs when needed, and may assign an unmatched log to the first vendor. It does not update vendor balances. |
| STUBBED (UI only) | `directDbSyncService.ts DirectDbSyncService.executeSyncCycle/syncWithTarget` | NodeConfig; internal target UpstreamDbConnection | SyncResult {success,pulled_count,pushed_count,target_host,timestamp,error?}. Local-only or primary/exception fallback; no database transfer. |
| PARTIAL | `licenseService.ts LicenseService.getMachineFingerprint/verifyLicense` | None; SignedLicense (client_id,machine_fingerprint,node_role,allowed_pos_count,valid_until,grace_period_days,features,signature?) | Fingerprint string; {isValid,reason?,daysRemaining,isInGracePeriod}. Fingerprint and expiry/grace only. No signature validation or live caller. |

## Infrastructure helpers and Pinia actions

| Status | Source | Interface and auth |
| --- | --- | --- |
| IMPLEMENTED | `src/db/client.ts initDb/getCustomDbFolder/isValidSqliteBuffer` | initDb() → cached/initialized Drizzle instance; getCustomDbFolder() → configured path/null; isValidSqliteBuffer(bytes) → boolean. Renderer-local. |
| PARTIAL | `src/db/client.ts autoSave/saveDbToCustomFolder/exportDatabase` | autoSave() → Promise<void> snapshot; saveDbToCustomFolder(targetFolder?) → bool; exportDatabase() → Promise<void> and browser download. Directory picker and export surfaced in developer UI, no PIN in helper. Internal tryImportBytes(bytes) → boolean, IndexedDB load() → bytes/null and save(bytes) → Promise<void>. |
| IMPLEMENTED | `src/db/seed.ts runInitialSeed` | No input, seeds missing nodes/users/app setting. Called before login. |
| PARTIAL | `src/utils/crypto.ts hashPin/isHashedPin/comparePin` | hashPin(pin) → Promise<string>; isHashedPin(pin?) → boolean; comparePin(plain,stored) → Promise<boolean>. Unsalted hash, weak fallback and legacy plaintext compatibility. |
| IMPLEMENTED | `src/composables/useToast.ts useToast` | Returns toast ref and show(message,type?,duration?), success/error/warning/info(message,duration?). No auth. |
| PARTIAL | `src/stores/useAuthStore.ts` | loadUsers() → void; verifyPinAndLogin(pin,targetUserId?) → {success,user?,error?}; verifyManagerPin(pin) → bool; addUser(user minus id/created_at) and updateUser(id,partial) → user; deleteUser(id) → void. Local PIN security and root-user special cases. Exported isRootSuperDeveloper(user?) → bool; getDefaultRightsForUser(user) → right-key array. |
| PARTIAL | `src/stores/useSessionStore.ts` | loadLatestSession(), openSession(float), closeSession(counted,report?,breakdown?,note?), resetSessionState(), addCashSale(amount) → void effects; loadSessionReport(id?) → SessionEndReportData; addCashDrop(type,amount,reason) → DB write/void. Register/UI policy only. |
| PARTIAL | `src/stores/useCartStore.ts` | fetchActiveBillTaxes(), createNewTicket(name?), switchTicket(id), closeTicket(id), setSelectedItemId(id/null), addProduct(product), setNumpadMode(qty/disc/price), handleNumpadInput(value), fireCourse(name?), clearActiveCart() mutate state. checkout(method) → null or {saleId,total,subtotal,itemTaxes,globalGst,totalTaxes,items,method,ticketName}; no per-call PIN. |
| IMPLEMENTED | `src/stores/useProductStore.ts` | setCategory(id), loadFromDb(), clearAllProductsAndReset(), addCategory(category), removeCategory(id) update local catalog/filters; caller-level UI controls. |
| IMPLEMENTED | `src/stores/usePurchaseOrderStore.ts` | initStore(), loadVendors(), preloadAllUOMs(), getProductUomsFromCache(productId) → ProductUOM[]; addProduct(product,uom?), selectItem(id/null), setNumpadMode(qty/cost/price), toggleItemDirection(item?), removeItem(id), clearCart(), clearActiveTarget(), setItemUom(item,uom), assignVendorToAll(vendorId), assignVendorToItem(itemId,vendorId), handleNumpadInput(value) mutate PO draft. Approval happens in `InventoryHistoryView.vue requestSubmitBatch`. |
| IMPLEMENTED | `src/stores/useSettingsStore.ts` | setMode(mode), setStoreName(name), addTerminal(name,mode), setSingleTerminal(name,mode), deleteTerminal(id), saveTerminals() → state and localStorage. |
| IMPLEMENTED | `src/stores/useTableStore.ts` | selectTable(id), clearTable(id) → memory updates. |
| PARTIAL | `src/stores/useMasterDbStore.ts` | loadSettingsAndNodes(), saveSettings(url,wsUrl,key), testConnection() → bool, addNode(node without ID), updateNode(id,partial), deleteNode(id) → DB/store and optional HTTP. No API key attached. |
| PARTIAL | `src/stores/useNodeConfigStore.ts` | updateConfig(partial), completeSetup(role,partial), resetSetup(), updateUpstreamPrimary(partial), updateUpstreamFallback(partial), setRole(role) → config/localStorage. Caller UI guards only. |
| IMPLEMENTED | `src/stores/useUpdateStore.ts` | checkUpdate() → store state via IPC or browser-mode error; openDownloadPage() → external navigation. No caller auth. |
