# Terminal architecture

| Layer | Status | Implementation |
| --- | --- | --- |
| Bootstrap | IMPLEMENTED | `index.html` → `src/main.ts createApp/createPinia` → `src/App.vue onMounted`: init SQLite, seed, load catalog, session, users, master settings/nodes and health; show setup wizard or login overlay. Errors show a generic startup screen. |
| Local UI | IMPLEMENTED | `src/App.vue currentAppView` selects dashboard, register, manager, developer, and node configuration. `src/components/POSLayout.vue` has floor/register/orders tabs. Local Manager/Developer portals share stores and renderer DB with the register. |
| Domain logic | PARTIAL | `src/stores/useCartStore.ts checkout` orchestrates a sale and `useSessionStore.ts` holds session totals. `src/services/bomService.ts processSale` mixes financial persistence, stock mutation and networking. Tax, UOM and vendor functions are in sibling service files; some views query Drizzle directly. |
| Persistence | PARTIAL | `src/db/client.ts initDb` adapts Drizzle SQL and parameters to WASM. OPFS when available, memory fallback, app-generated snapshots. No atomic business transaction around multi-table workflows in `bomService.ts processSale/processSalesReturnExchange/processBatchInventoryAdjustment` or `vendorService.ts processVendorPaymentWithDebitNote`. |
| Desktop | PARTIAL | `electron/main.cjs createWindow` probes localhost:5173 then loads dev URL or packaged dist. `electron/preload.cjs` bridges seven IPC calls. Only local file saving/loading, directory picking and version/update helpers do real I/O. |
| Master and dashboard | PARTIAL | `useMasterDbStore.ts testConnection/addNode`, `bomService.ts processSale`, `ManagerPortalView.vue loadSalesReport` are the four Master HTTP call sites. The sibling dashboard independently reads the backend reports route in `../pos_dashboard/src/app/dashboard/page.tsx`; a terminal-to-dashboard client path is MISSING in the tracked terminal source. |
| Sync | STUBBED (UI only) | `src/views/NodeConfigView.vue triggerManualSync` sets fixed counts on a timer. `src/services/directDbSyncService.ts executeSyncCycle/syncWithTarget` is unreferenced by the live UI; its browser and Electron branches simulate successful zero-count sync. `src/stores/useNodeConfigStore.ts` stores timer flags; no scheduler or WebSocket client instantiation found in src/electron. |

## Sale, payment, stock and receipt

Source anchors are `src/components/POSLayout.vue handleGlobalKeydown/handleCheckoutSuccess`, `src/components/modals/CheckoutModal.vue validateOrder`, `src/stores/useCartStore.ts checkout`, `src/services/bomService.ts processSale/deductInventoryStock` and `src/components/modals/ReceiptModal.vue`.

```mermaid
sequenceDiagram
    actor Cashier
    participant Register as POSLayout / CheckoutModal
    participant Cart as useCartStore
    participant Domain as bomService
    participant Local as SQLite WASM
    participant Master as Master HTTP
    Cashier->>Register: Select items, payment label and tender
    Register->>Cart: checkout(paymentMethod)
    Cart->>Local: Open session with default float if closed
    Cart->>Domain: processSale(lines and totals)
    Domain->>Local: Insert sale header then each line
    Domain->>Local: Deduct BOM ingredients and sold SKU
    Domain->>Local: Append movement rows
    Domain--)Master: POST /api/orders after local path
    Domain-->>Cart: Generated sale ID even if local write failed
    Cart-->>Register: Receipt data and in-memory cart reset
    Register-->>Cashier: On-screen receipt
```

- **PARTIAL** Tender validation compares against total for Cash, Card and Credit. The selected label is the only payment datum sent to checkout. The checkout modal computes change and emits it into the receipt view. Processor capture, split tenders and card refunds are MISSING from these paths. `CheckoutModal.vue validateOrder`, `useCartStore.ts checkout`, `schema.ts sales`.
- **PARTIAL** Deduction multiplies sale quantity by UOM multiplier, then uses recipe quantity for ingredient deductions. Finished goods with recipes also deduct the sellable SKU. Stock is found by product and clamped to zero. Missing balance starts from 100. Each deduction appends a separate movement and catches its own errors. `bomService.ts processSale/deductInventoryStock`.
- **PARTIAL** Receipt uses a copy of draft items, totals, tender/change, store and current device time. Print button has no handler. Close advances back to the register. `POSLayout.vue handleCheckoutSuccess`, `ReceiptModal.vue formatTime/formatDate`.
- **PARTIAL** Refund/exchange search calculates prior returned quantities. Submission writes a return header, returned lines, restocks or puts damaged/expired goods on hold, issues exchanges and can add a cash drop. The service has no transaction or fresh server-side check of remaining quantity. `SaleReturnModal.vue handleSearchSales/executeSubmitReturn`, `bomService.ts searchSalesForReturn/processSalesReturnExchange`.

## Login and approval

```mermaid
flowchart LR
    A["App onMounted"] --> B["initDb and runInitialSeed"]
    B --> C["useAuthStore.loadUsers"]
    C --> D["LoginModal.handleLogin"]
    D --> E["verifyPinAndLogin / comparePin"]
    E --> F["Pinia currentUser, role and rights"]
    F --> G["App view and action visibility"]
    F --> H["ManagerPinModal.handleVerify"]
    H --> I["verifyManagerPin against local users"]
```

- **IMPLEMENTED** Selected account PIN check or scan across loaded users on calls with no target. PIN migration hashes old records. Login success updates Pinia and resets portal navigation. `src/stores/useAuthStore.ts loadUsers/verifyPinAndLogin`, `src/components/modals/LoginModal.vue handleLogin`, `src/App.vue handleRoleChanged`.
- **PARTIAL** Approval uses `verifyManagerPin` across local users with privileged rights. Views and services do not share a hardened authorization boundary. Session open and checkout use session state plus configured/fallback cashier rather than a persisted authenticated principal binding. `src/stores/useSessionStore.ts openSession`, `src/stores/useCartStore.ts checkout`, `src/components/modals/ManagerPinModal.vue handleVerify`.

## State and offline behavior

| Status | State | Lifetime and evidence |
| --- | --- | --- |
| IMPLEMENTED | Products, stock, sales, cash, local users, returns, vendors | SQLite persistence through `src/db/client.ts initDb` and `src/db/schema.sql.ts schemaSql`; persisted cash session reopened by `src/stores/useSessionStore.ts loadLatestSession`. |
| PARTIAL | Cart, pending table orders, table map, customer list, PO draft | Memory state in `useCartStore.ts`, `useTableStore.ts`, `CustomerModal.vue`, `usePurchaseOrderStore.ts`. Reload loses unsaved work. |
| IMPLEMENTED | Node/storage preferences, register mode and view | Local storage in `useNodeConfigStore.ts`, `useSettingsStore.ts`; selected main view in sessionStorage from `App.vue currentAppView`. |
| PARTIAL | Snapshot write and reload | `client.ts initDb` attempts Electron custom/default file then IndexedDB. Existing OPFS with tables takes precedence. Empty OPFS or memory can import bytes with `tryImportBytes`. Each matching SQL write schedules a 50 ms full snapshot via `autoSave`. No freshness/conflict marker. |
| PARTIAL | Offline sales | Local DB operations do not require a successful master health check. Failed order sends are discarded. `App.vue onMounted`, `useMasterDbStore.ts testConnection`, `bomService.ts processSale`. |
| PARTIAL | Offline launch | `vite.config.ts VitePWA` generates a worker; `src/main.ts` unregisters service workers at boot and Electron clears cache/service workers in `createWindow`. External avatars/icons are network assets. Offline cold launch and OPFS on deployment origins are UNKNOWN. |
