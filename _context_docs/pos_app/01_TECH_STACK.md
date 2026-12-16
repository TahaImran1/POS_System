# Terminal technology stack

| Area | Status | Evidence |
| --- | --- | --- |
| Languages | IMPLEMENTED | TypeScript and Vue SFCs in `src/`, CommonJS for Electron, SQL for bootstrap/migration, HTML/CSS/ES modules for the prototype. Entry points `src/main.ts createApp`, `electron/main.cjs createWindow`, `prototype/index.html AppModule`. |
| Renderer | IMPLEMENTED | Vue/Pinia, Tailwind/PostCSS, Vite/PWA. Font Awesome CDN 6.4.0 from `index.html`. Routes are conditional Vue views plus History API in `src/App.vue currentAppView`. |
| Data | IMPLEMENTED | SQLite WASM through Drizzle sqlite-proxy. OPFS and memory plus snapshots. `src/db/client.ts initDb/autoSave`. |
| Server packages | PARTIAL | Fastify, native SQLite, PostgreSQL and WebSocket packages are declared. The active terminal uses fetch and WASM, and the Electron direct-sync handler returns stub counts. `package.json dependencies`, `src/services/bomService.ts processSale`, `electron/main.cjs direct-db-sync`. |
| Packaging | IMPLEMENTED | `package.json build` emits Windows NSIS, selectable install directory and start/desktop shortcuts. Packaging inputs are dist, electron and manifest plus production dependencies. GitHub provider configured. `.github/workflows/release.yml jobs.release` uses Node 22 on Windows for v*.*.* tags and publishes through electron-builder. |
| Web configuration | PARTIAL | `vite.config.ts defineConfig` uses relative base, port 5173 strict, COOP same-origin and COEP require-corp and WASM prebundle exclusion. `vercel.json headers` adds frame/content/XSS headers; the checked-in rules omit COOP/COEP. `vite.config.js` and `vite.config.d.ts` are tracked alongside the TS config. |

## Exact direct dependency versions

All version claims derive from `package.json dependencies/devDependencies` and `package-lock.json packages`. Installed depths were checked using npm ls --depth=0.

| Status | Package | Declared | Lock resolution | Role/evidence |
| --- | --- | --- | --- | --- |
| PARTIAL | `@fastify/static` | ^10.1.2 | 10.1.2 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@fastify/websocket` | ^11.0.2 | 11.3.0 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| IMPLEMENTED | `@sqlite.org/sqlite-wasm` | ^3.53.0-build1 | 3.53.0-build1 | Renderer engine in src/db/client.ts initDb |
| PARTIAL | `better-sqlite3` | ^11.8.1 | 11.10.0 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `dotenv` | ^16.4.7 | 16.6.1 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| IMPLEMENTED | `drizzle-orm` | ^0.38.4 | 0.38.4 | SQLite proxy and queries in src/db/client.ts initDb and src/db/schema.ts |
| PARTIAL | `fastify` | ^5.2.1 | 5.10.0 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `lucide-vue-next` | ^1.0.0 | 1.0.0 | Declared. No src/electron import found. |
| PARTIAL | `pg` | ^8.13.1 | 8.22.0 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| IMPLEMENTED | `pinia` | ^4.0.2 | 4.0.2 | Stores installed by src/main.ts createPinia |
| IMPLEMENTED | `uuid` | ^14.0.1 | 14.0.1 | Business identifiers in src/services/bomService.ts processSale |
| IMPLEMENTED | `vue` | ^3.5.40 | 3.5.40 | Renderer in src/main.ts createApp |
| PARTIAL | `vue-router` | ^4.5.0 | 4.6.4 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `ws` | ^8.18.0 | 8.21.1 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@types/better-sqlite3` | ^7.6.12 | 7.6.13 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@types/node` | ^22.10.10 | 22.20.1 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@types/pg` | ^8.11.10 | 8.20.2 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@types/uuid` | ^10.0.0 | 10.0.0 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| PARTIAL | `@types/ws` | ^8.5.14 | 8.18.1 | Declared dependency or type metadata. Active runtime use not established in src/main.ts or electron/main.cjs. |
| IMPLEMENTED | `@vitejs/plugin-vue` | ^5.2.4 | 5.2.4 | SFC compiler in vite.config.ts vue |
| IMPLEMENTED | `@vue/tsconfig` | ^0.9.1 | 0.9.1 | Base config via tsconfig.app.json extends |
| IMPLEMENTED | `autoprefixer` | ^10.5.4 | 10.5.4 | CSS pipeline in postcss.config.js |
| IMPLEMENTED | `drizzle-kit` | ^0.30.6 | 0.30.6 | SQLite schema tooling via drizzle.config.ts |
| IMPLEMENTED | `electron` | ^33.2.1 | 33.4.11 | Desktop shell in electron/main.cjs createWindow |
| IMPLEMENTED | `electron-builder` | ^25.1.8 | 25.1.8 | Windows installer via package.json build |
| IMPLEMENTED | `postcss` | ^8.5.23 | 8.5.23 | CSS pipeline in postcss.config.js |
| IMPLEMENTED | `tailwindcss` | ^3.4.19 | 3.4.19 | CSS pipeline in src/style.css and postcss.config.js |
| PARTIAL | `tsx` | ^4.19.2 | 4.23.1 | Used by stale package.json scripts.seed and scripts.server |
| IMPLEMENTED | `typescript` | ^5.7.3 | 5.9.3 | Compiler via tsconfig.json references |
| IMPLEMENTED | `vite` | ^6.4.3 | 6.4.3 | Build and development in vite.config.ts defineConfig |
| IMPLEMENTED | `vite-plugin-pwa` | ^1.3.0 | 1.3.0 | Manifest/service worker in vite.config.ts VitePWA |
| IMPLEMENTED | `vue-tsc` | ^3.3.8 | 3.3.8 | Type check via package.json scripts.build |

## Commands and observed results

Windows audit host, Node 24.19.0 and npm 11.17.0. Build/install probes used scratch copies. Operational shop data, publishing and interactive payment/hardware were outside the verification.

| Command | Status | Verified behavior and evidence |
| --- | --- | --- |
| npm install | PARTIAL | README and CI use it. Existing installed tree passed npm ls --depth=0. Fresh normal install UNKNOWN. Scratch npm ci --offline --ignore-scripts failed ENOTCACHED on ajv metadata and showed peer warnings. `README.md`, `.github/workflows/release.yml`, `package-lock.json`. |
| npm run dev | IMPLEMENTED | Script exists. Equivalent Vite invocation using the native config loader served the mount document with HTTP 200, COOP and COEP on port 5173. `package.json scripts.dev`, `vite.config.ts server`, `index.html`. Browser mount and transaction smoke UNKNOWN. |
| npm run build | PARTIAL | Stock command passed the Vue type-check phase, then bundled config loading failed under the Windows scratch sandbox with directory access denied. `npm run build -- --configLoader native` completed in the scratch copy and emitted JS, WASM and PWA files. Main JS was ~854 kB minified and SQLite WASM ~865 kB. `package.json scripts.build`, `vite.config.ts VitePWA`. |
| npm run preview | IMPLEMENTED | Equivalent Vite preview with native loader and scratch dist served HTTP 200 and the HTML mount document. `package.json scripts.preview`. |
| npm run electron / npm run app | PARTIAL | Both invoke electron dot. The binary probe ran in Node mode (the audit shell sets ELECTRON_RUN_AS_NODE). Interactive desktop boot, store writes and peripherals UNKNOWN. `package.json scripts.electron/app`, `electron/main.cjs createWindow`. |
| npm run electron:dev | PARTIAL | Runs Vite and wait-on through npx helpers; concurrently and wait-on are not direct manifest dependencies. Combined launch UNKNOWN. `package.json scripts.electron:dev`. |
| npm run dist:win | IMPLEMENTED | Component commands verified with native-loader build and `electron-builder --win --publish never` in scratch. Produced unsigned Windows x64 1.0.3 NSIS installer and blockmap. Exact chained invocation uses stock build loader and was not rerun after its sandbox failure. Install/launch and signing UNKNOWN. `package.json scripts.dist:win/build`. |
| npm run launch-app | PARTIAL | Calls Windows start with browser app-mode URL. Neither executable resolved on PATH through where.exe. Edge was located by absolute path. A separate headless Edge probe exited before DOM capture with a Windows profile encryption error. App-mode launch remains UNKNOWN. `package.json scripts.launch-app`. |
| npm run seed / npm run server | MISSING | Declared TSX command paths `server/db/seed.ts` and `server/src/index.ts` are absent from the terminal. Actual local seed runs via `src/App.vue` → `src/db/seed.ts runInitialSeed`. |
| npm test | MISSING | npm reports Missing script: test. No tracked automated test or test runner configuration found. `package.json scripts`, `tsconfig.app.json`, tracked files. |

## Configuration names

| Status | Names | Evidence |
| --- | --- | --- |
| IMPLEMENTED | GITHUB_TOKEN | CI publication environment only, `.github/workflows/release.yml jobs.release`. |
| MISSING | Terminal runtime environment file/variable contract | No .env file in target root and no process.env or import.meta.env reads in checked application/desktop sources. `src/main.ts`, `src/App.vue`, `electron/main.cjs`, `vite.config.ts`. |
| IMPLEMENTED | master_db_url, ws_sync_url, master_api_key | SQLite app settings keys, `src/stores/useMasterDbStore.ts loadSettingsAndNodes/saveSettings`. Key and WebSocket URL are stored config. See 05 for actual requests. |
| IMPLEMENTED | pos_universal_node_config, pos_active_mode, pos_active_store_name, pos_terminals_list, pos_active_view | Browser storage keys, `src/stores/useNodeConfigStore.ts`, `src/stores/useSettingsStore.ts`, `src/App.vue currentAppView`. Node config includes upstream_primary/upstream_fallback and their password fields, db_storage_path, node/branch/register IDs, role and sync flags. `src/types/nodeConfig.ts NodeConfig/UpstreamDbConnection`. |
