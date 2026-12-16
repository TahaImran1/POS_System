# POS App Terminal

| Item | Status | Evidence |
| --- | --- | --- |
| Audit scope | IMPLEMENTED | The current working directory is the selected target, `pos_app`, base commit `44cfcc6`. The local Manager and Developer views are part of this terminal via `src/App.vue currentAppView`. The sibling apps were checked only for the four Master HTTP call contracts, configured WebSocket path, and reporting consumer. |
| System role | IMPLEMENTED | Cashier-facing checkout and shop-floor register, plus local catalog, inventory, purchasing, users and reports. `src/App.vue`, `src/components/POSLayout.vue`, `src/views/ManagerPortalView.vue`, `src/db/client.ts initDb`. |
| Local-first | PARTIAL | The renderer stores sales in SQLite and can attempt an HTTP copy. Failure handling can report success with incomplete local data or a missing remote order. `src/services/bomService.ts processSale`, `src/stores/useCartStore.ts checkout`. |
| Maturity | PARTIAL | **Alpha** (audit judgment). Real local write paths and Windows packaging exist. Checkout can mask storage failures, receipt printing has no handler, branch sync is simulated, and the manifest exposes no test script. `src/services/bomService.ts processSale`, `src/components/modals/ReceiptModal.vue`, `src/views/NodeConfigView.vue triggerManualSync`, `package.json scripts`. |

## Folder tree

| Path | Status | Purpose and evidence |
| --- | --- | --- |
| `index.html`, `src/main.ts`, `src/App.vue` | IMPLEMENTED | HTML entry, Vue and Pinia mount, boot sequence and view selection. `createApp`, `currentAppView`. |
| `src/views/` | PARTIAL | Dashboard, register subviews, and local manager/developer/node screens. `App.vue`, `POSLayout.vue`, `ManagerPortalView.vue`. Full component inventory in 06. |
| `src/components/`, `modals/`, `setup/` | PARTIAL | Register/payables building blocks, dialogs and deployment wizard. `POSLayout.vue`, `InventoryHistoryView.vue`, `InitialNodeSetupWizard.vue handleNext`. |
| `src/stores/` | IMPLEMENTED | Ten Pinia stores for auth, carts, products, settings, session, tables, PO, master, node config and update. `defineStore` exports catalogued in 03 and 05. |
| `src/services/` | PARTIAL | Business functions for sale/BOM/stock, tax, UOM and vendors. Separate unused license and simulated direct sync service. `processSale`, `calculateTaxesForProduct`, `resolveBarcode`, `processVendorPaymentWithDebitNote`, `LicenseService`, `DirectDbSyncService`. |
| `src/db/`, `migrations/`, `migrations/meta/` | PARTIAL | WASM client, runtime DDL and seed, ORM schema and one earlier generated SQL migration plus journal/snapshot. `initDb`, `schemaSql`, `runInitialSeed`, `0000_ancient_dragon_man.sql`. |
| `src/composables/`, `src/types/`, `src/utils/` | IMPLEMENTED | Toast queue, deployment contracts and local PIN helpers. `useToast`, `NodeConfig`, `hashPin/comparePin`. |
| `src/style.css`, `src/vite-env.d.ts` | IMPLEMENTED | Tailwind directives, root dimensions and Vite/SFC type declarations. |
| `electron/` | PARTIAL | Desktop shell, IPC and local snapshot files, simulated direct DB sync. `main.cjs createWindow/ipcMain.handle`, `preload.cjs electronAPI`. |
| `prototype/` | STUBBED (UI only) | Standalone HTML/CSS/ES-module demo. `prototype/index.html` starts `AppModule` which composes `PosController`, `TableMapController`, `KdsController` and `InventoryController`. UI/KDS/inventory renderers and sound effects use prototype state and `mockData.js`. Separate from `index.html` → `src/main.ts`. |
| `doc/`, `README.md` | PARTIAL | SRS, architecture diagrams, milestones, accounting/inventory changes and onboarding narrative. For the actual runtime follow `App.vue`, `client.ts initDb` and `main.cjs`; for example, `doc/System_Architecture.md` describes direct DB sync while the live `NodeConfigView.vue triggerManualSync` simulates it. |
| `.agents/rules/`, `.github/workflows/` | IMPLEMENTED | Workspace guidance for commits/docs/GitHub and Windows tag release workflow. `release.yml jobs.release`. |
| Root build and workspace configs | IMPLEMENTED | npm manifest and lock, Vite/PWA configs, TS references, Tailwind/PostCSS, Drizzle generator, Vercel headers, Git ignore and editor workspace. See 01. |
| Root `pos_local.sqlite*` | PARTIAL | Tracked legacy DB and two sidecars. Audit read the structural catalog only. Current storage path is `src/db/client.ts initDb` and `electron/main.cjs load-local-db`. |
| `dist/`, `dev-dist/`, `release/`, `node_modules/`, `.electron-user-data/` | IMPLEMENTED | Ignored web/worker build outputs, installer/cache, installed modules and Chromium profile files. `.gitignore`, `package.json build`, `vite.config.ts VitePWA`, `electron/main.cjs` uses AppData for its current profile. |
| Test suite | MISSING | Git file inventory and package script inspection found no tracked test suite or runner. `package.json scripts`, `tsconfig.app.json exclude`, `.gitignore test_drizzle.ts`. |

Audit coverage used tracked source, configs, manifests and lock, DDL and migration metadata, structural SQLite catalog, prototype and documentation. Generated bundles, installers and profile internals were checked for presence. The static checkout findings, build checks and remaining runtime UNKNOWNs are documented in 01 and 07.
