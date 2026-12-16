# Terminal UI and UX inventory

Scope includes all Vue components mounted by the terminal and committed components without a live import. The standalone HTML and its visual reference evidence are in the final section.

## Navigation

```mermaid
flowchart TD
    A["App.vue bootstrap"] --> B["Initial setup wizard when incomplete"]
    A --> C["PIN login or switch account"]
    B --> C
    C --> D["Local POS dashboard"]
    C --> E["Manager portal"]
    C --> F["Developer portal"]
    D --> G["POSLayout: register"]
    E --> G
    F --> G
    F --> H["Node and sync settings"]
    G --> I["Floor plan in restaurant mode"]
    G --> J["Orders"]
    G --> K["Checkout"]
    K --> L["Receipt then next order"]
    G --> M["Closing cash and denomination count"]
    J --> N["Sale return or exchange"]
    E --> O["Inventory, purchase orders, vendors"]
    E --> P["Reports / item CSV"]
```

The primary view comes from `src/App.vue currentAppView`. URL handling is manual. Browser navigation writes /pos/ui/2/floor or /odoo/point-of-sale; file URLs skip pushState. Register subviews derive from `src/components/POSLayout.vue currentView`. Navigation availability depends on `src/stores/useAuthStore.ts hasManagerPrivileges/isDeveloper` and the template's conditions.

## Root screens and register components

| Status | File and source anchor | Screen or interaction |
| --- | --- | --- |
| IMPLEMENTED | `src/App.vue onMounted/currentAppView` | Initialization/error overlay, top navigation, role label, switch account, selected body view and toast host. |
| PARTIAL | `src/components/setup/InitialNodeSetupWizard.vue selectDeploymentRole/handleNext` | Deployment role → store/mode/storage → developer details → finalize. Leaf and branch roles show unfinished notice. |
| PARTIAL | `src/views/POSDashboardView.vue handleOpenRegisterClick/handleConfirmOpenSession/handleCreateTerminal/handleDeleteTerminal` | Terminal cards, opening float and session display, terminal creation/deletion and actions. App-level orders/products/settings events each map to the terminal view in `App.vue`. |
| PARTIAL | `src/views/DeveloperPortalView.vue handleSaveConfig/handleSaveUser/handleSaveNode/handlePurgeDatabase` | Nodes, connection, users and diagnostics tabs. Local edits, data export/purge, disk folder and update status. |
| PARTIAL | `src/views/ManagerPortalView.vue activeTab/handleEditProduct/handleCreateTaxGroup/handleAddBomItem/handleSaveStaff` | Products/categories, combos/BOM, taxes, inventory, reports and users. Itemwise report preview/export and rights management. |
| STUBBED (UI only) | `src/views/NodeConfigView.vue triggerManualSync/licenseInfo` | Upstream form and role controls, fixed license/fingerprint display, simulated manual sync count. Form settings are stored by `useNodeConfigStore.ts`. |
| PARTIAL | `src/views/InventoryHistoryView.vue fetchData/executeSubmitBatch/openVendorPayment` | POS-style PO register, movement ledger, price history, vendor/payables expansion and payment/debit-note flow. |
| PARTIAL | `src/views/ReportsView.vue loadReportData/printReport` | Local financial report with date filtering, metrics, breakdowns and print. Manager parent has additional itemwise CSV/preview. |
| PARTIAL | `src/components/POSLayout.vue handleGlobalKeydown/handleMenuAction/handleCheckoutSuccess` | Main register shell, restaurant/retail navigation, search, barcode and register/menu controls, modal orchestration. |
| PARTIAL | `src/views/FloorPlanView.vue handleTableClick/handleAddTable` | Fixed-coordinate table canvas; select/occupy tables and add one in memory. |
| PARTIAL | `src/views/OrdersView.vue loadCompletedSales/handleLoadOrder` | Active and completed tickets, selection/detail, load open order and initiate sale return. |
| IMPLEMENTED | `src/components/LeftPane.vue` template | Sale lines, totals, empty state and Numpad. |
| IMPLEMENTED | `src/components/RightPane.vue` template | Category/filter and product grid. |
| IMPLEMENTED | `src/components/ProductCard.vue addToCart` | SKU tile, stock/price, tap to add, product info interaction. |
| IMPLEMENTED | `src/components/CartItem.vue loadUoms/selectItem/selectUomTier` | Selected order line, quantity, price/discount data and UOM tier selection. |
| PARTIAL | `src/components/Numpad.vue handleKey/handleActionTrigger/handleTransfer` | Quantity/discount/price and payment controls, restaurant action row, notes/customers, returns and vendor payment. Some actions prompt or toast only. Customer emits select-customer while Numpad listens for select. |
| IMPLEMENTED | `src/components/PurchaseOrderProductCard.vue handleAddBase/handleAddSpecificUom` | PO product tile and base/specific pack add. |
| IMPLEMENTED | `src/components/PurchaseOrderCartItem.vue handleSetMode/handleSelectUom/handleAssignVendor` | PO row selection, cost/sale rate entry, pack and vendor choice. |
| IMPLEMENTED | `src/components/PurchaseOrderNumpad.vue handleKey/handleApplyVendorToAll/handleEditInvoiceRef` | PO keypad, target scope, supplier assignment and invoice reference prompt. |
| IMPLEMENTED | `src/components/AppToast.vue` template and `src/composables/useToast.ts useToast` | Global severity-coloured auto-dismiss messages. |

## Dialog inventory

All paths in the first column are relative to `src/components/modals/`.

| Component/functions | Status | Reachability and UX |
| --- | --- | --- |
| `ActionsModal.vue handleAction` | PARTIAL | Numpad action grid; business behavior delegated to handleActionTrigger. |
| `CashDenominationsModal.vue handleConfirm/handleReset` | IMPLEMENTED | Closing cash count sheet with denomination increments, quantities, total and reset. |
| `CheckoutModal.vue validateOrder/handleCheckoutKeydown` | PARTIAL | Payment label, keypad, quick cash amount, change and validation. Card and credit labels only. |
| `ClosingCashModal.vue handleConfirmClose/handleSaveCashInOut/handlePrint` | PARTIAL | Summary, cash-in/out subdialog, counted/expected cash, warning/confirmation, print and close. |
| `CreateProductModal.vue executeCreateProduct/executeUpdateProduct` | IMPLEMENTED | Create/edit details, taxes, barcode, image and UOM tiers; manager PIN path for guarded action. |
| `CustomerModal.vue handleSaveCustomer/handleSelect` | STUBBED (UI only) | Search/form and local selection. No persisted customer and parent event mismatch. |
| `HeaderMenuModal.vue handleAction` | PARTIAL | Register commands menu feeding `POSLayout.vue handleMenuAction`. The menu cash-in/out branch only prompts and toasts; `ClosingCashModal.vue handleSaveCashInOut` is the actual recording path. |
| `LoginModal.vue selectUser/handleLogin/handleKeydown` | IMPLEMENTED | Account selection with PIN grid and physical key handling. |
| `ManagerPinModal.vue handleVerify` | IMPLEMENTED | PIN approval prompt for selected product, inventory, return or payable operations. |
| `MoreOptionsMenu.vue handleAction` | PARTIAL | Overflow menu implementation. No live caller/import found in tracked src. |
| `OrderHistoryModal.vue loadOrders` | PARTIAL | Separate sale-history modal. No live caller/import found; mounted history is OrdersView. |
| `PricelistModal.vue selectPricelist` | STUBBED (UI only) | Local list selection opened from Numpad. |
| `ProductInfoModal.vue handleAddToCart` | IMPLEMENTED | SKU info modal and action to add to sale. |
| `QuotationModal.vue handleConfirm` | STUBBED (UI only) | Confirmation reports success with a toast and closes. |
| `ReceiptModal.vue formatTime/formatDate` | STUBBED (UI only) | Receipt preview, unwired print and Next Order. |
| `SaleReturnModal.vue handleSearchSales/handleRequestReturn/executeSubmitReturn` | PARTIAL | Search, select lines/condition, exchange rows, financial settlement and PIN approval where required. |
| `SessionModal.vue openSession/handleBack` | IMPLEMENTED | Opening float modal invoked from register flow. |
| `SettingsModal.vue save` | IMPLEMENTED | Local store settings dialog reached via register menu; control restrictions depend on live view state. |
| `TablePromptModal.vue submit` | PARTIAL | Numeric prompt implementation. No live caller/import found in tracked src. |
| `TransferModal.vue handleTransferToTable` | STUBBED (UI only) | Select target table; parent handler only toasts. |
| `VendorPaymentModal.vue loadData/handleSubmitPayment` | PARTIAL | Vendor, amount, payment label, claims, and PIN-gated submission; real local ledger writes with integrity gaps. |

## Odoo resemblance and usability gaps

| Aspect | Status | Evidence and observed limitation |
| --- | --- | --- |
| Odoo-style register convention | IMPLEMENTED | Odoo design intent appears in `vite.config.ts VitePWA` name, `src/App.vue currentAppView` URL names, `prototype/css/odoo-pos.css` styling and `POSLayout.vue` dual pane, floor/orders, keypad, burgundy accents. This is a source-structure comparison. Screenshot-level fidelity to an Odoo version is UNKNOWN. |
| Feature parity | PARTIAL | Register shape, floor and cash counting are recognizable. `ReceiptModal.vue`, `Numpad.vue handleTransfer`, `useCartStore.ts fireCourse` and `CustomerModal.vue` establish functional gaps. |
| Touch | PARTIAL | Large keypad and product cards exist. Small text/compact actions in `Numpad.vue`; native prompt for notes/guests/name and invoice ref in `PurchaseOrderNumpad.vue handleEditInvoiceRef`. Physical touch target validation UNKNOWN. |
| Responsive layout | PARTIAL | Full-screen overflow rules in `index.html` and `App.vue`, desktop min window 1024×600 in `electron/main.cjs createWindow`, fixed/two-pane and spatial table layouts in `POSLayout.vue` and `FloorPlanView.vue`. Narrow/touch browser testing UNKNOWN. |
| Consistency and theming | PARTIAL | Hardcoded colours and repeated Tailwind utilities, empty Tailwind theme extension, mixed Font Awesome and emoji/SVG icons. `tailwind.config.js`, `index.html`, `POSLayout.vue`, `ManagerPortalView.vue`, `Numpad.vue`. No live theme selector found. |
| Keyboard/accessibility | PARTIAL | Global scanner, login and payment key handlers. Modal focus trap and recovery testing UNKNOWN; check `POSLayout.vue handleGlobalKeydown`, `LoginModal.vue handleKeydown`, `CheckoutModal.vue handleCheckoutKeydown` and modal templates. |
| Legacy prototype | STUBBED (UI only) | `prototype/index.html` → `prototype/js/appModule.js AppModule`. Register/pricelists/tables via PosController/TableMapController; kitchen via KdsController/kdsRenderer; inventory via InventoryController/inventoryRenderer; uiRenderer, mockData, soundEffects and styles support the demo. Production `index.html` loads Vue instead. |
