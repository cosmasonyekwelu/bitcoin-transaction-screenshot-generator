# Codebase Review Report

**Project:** BTC Transaction Screenshot Generator (`btc-tx-screenshot`)  
**Repository:** `cosmasonyekwelu/bitcoin-transaction-screenshot-generator`  
**Review Date:** November 26, 2026  
**Tech Stack:** React 19.2, Vite 7.3, Tailwind CSS 3.4, Axios 1.13, `html-to-image` 1.11  

---

## 1. Executive Summary

**BTC Transaction Screenshot Generator** is a lightweight, client-side React single-page application (SPA) that inspects Bitcoin addresses and transactions, renders transaction receipts inside mobile device frames (iPhone and Samsung Galaxy), exports high-resolution PNG screenshots, and provides an unconfirmed transaction rebroadcast ("acceleration") workflow across multiple public Bitcoin endpoints.

The production build succeeds cleanly (`dist/assets/index-*.js` at ~278.7 kB / ~90.1 kB gzipped), and the UI is modular, responsive, and accessible. However, the review uncovered **several actionable technical issues**—most notably `AbortController` signals that are created in `App.jsx` and `AccelerationForm.jsx` without being wired into the underlying Axios service calls, address validation regex gaps (Bech32m Taproot `bc1p` length constraints and uppercase Bech32 inputs), a fee-rate unit mismatch (`sat/byte` vs `sat/vB`), and documentation drift across `docs/HISTORICAL_PRICING.md`, `.env.example`, `SECURITY.md`, and `docs/DEPLOY.md`.

### Overall Health Scorecard

| Area | Rating | Summary |
| :--- | :---: | :--- |
| **Architecture & Modularity** | **8.5 / 10** | Clean separation between components, hooks, services, and utilities. |
| **Domain & Bitcoin Logic** | **7.5 / 10** | Net-value calculation handles self-change properly, but fee-rate (`sat/vB`) and Taproot address regexes have edge cases. |
| **Async & State Management** | **6.5 / 10** | `AbortController` instances are created in multiple places but not passed to Axios requests, leaving race conditions possible. |
| **UI, UX & Accessibility** | **8.5 / 10** | Semantic HTML, ARIA attributes, focus management, and localized ("Naija-style") error messaging are well executed. |
| **Security & Privacy** | **8.0 / 10** | 100% client-side, proper `encodeURIComponent` usage, no `dangerouslySetInnerHTML`, `withCredentials: false`. |
| **Testing & CI/CD** | **6.0 / 10** | GitHub Actions CI builds the app, but there are no unit/integration tests or linter checks (`eslint`). |
| **Documentation Alignment** | **6.0 / 10** | Extensive docs exist, but several reference non-existent files (`historicalPriceService.js`, `netlify.toml`) or outdated APIs. |

---

## 2. Architecture & Code Organization

### Strengths
- **Clear Directory Layout**: `src/` is logically partitioned into `components/` (`acceleration`, `address`, `common`, `layout`, `preview`), `constants/`, `hooks/`, `services/`, and `utils/`.
- **Net Value Transaction Classification**: In `src/App.jsx` (`classify`, lines 86–99), transaction direction and value are computed as `outToAddr - inFromAddr`. This accurately accounts for self-change outputs when an address sends BTC and receives change back in the same transaction.
- **Toast & Timer Cleanup**: `src/hooks/useToasts.js` tracks active timeout IDs in a `Map` ref (`timeoutRefs`) and clears all pending timers on unmount, avoiding memory leaks.
- **High-DPI Screenshot Export**: `src/App.jsx` (`downloadPNG`, lines 446–467) synchronizes the status bar clock via `requestAnimationFrame` before invoking `toPng` with `pixelRatio: 2` and `cacheBust: true`.
- **Accessibility & Error Recovery**: Interactive controls include `aria-label` and `aria-describedby` attributes, `AccelerationForm` auto-focuses the fee input on mount, error banners use `role="alert"` and `aria-live="polite"`, and `ErrorBoundary` provides a full-page recovery fallback.

---

## 3. Key Findings & Technical Issues

### 3.1 High Priority: Unwired `AbortController` Signals & Race Conditions
- **Locations**:
  - `src/App.jsx` (`fetchAddressSummary` lines 155–200, `fetchAddressTxs` lines 203–299, `useEffect` hydration lines 302–352, `fetchUsdFromBlockchainCharts` lines 112–152)
  - `src/components/acceleration/AccelerationForm.jsx` (`useEffect` lines 23–50)
  - `src/services/blockchainApi.js` (lines 4–42)
  - `src/services/mempoolApi.js` (lines 3–32)
- **Issue**:
  1. `App.jsx` and `AccelerationForm.jsx` instantiate `const controller = new AbortController()`, check `controller.signal.aborted`, and call `controller.abort()` in cleanup functions. However, **none of the `blockchainAPI` or `mempoolApi` methods accept or forward a `signal` option to Axios**. As a result, `controller.abort()` never actually cancels the in-flight HTTP requests.
  2. In `fetchAddressSummary` and `fetchAddressTxs` (which are event callbacks, not `useEffect` hooks), `const controller = new AbortController()` is created locally and `return () => controller.abort()` is returned to the caller—where the returned cleanup function is ignored. Thus `controller.signal.aborted` is always `false`.
  3. In `fetchUsdFromBlockchainCharts(timestamp)`, an `AbortController` is created inside the function and passed to `axios.get`, but the controller is never exposed to the calling `useEffect` in `App.jsx` (line 335), so switching transactions rapidly cannot abort the in-flight chart request.
- **Recommendation**:
  - Update `blockchainAPI` and `mempoolApi` functions to accept an optional `{ signal }` config parameter and merge it with `API_CONFIG` (`{ ...API_CONFIG, signal }`).
  - Store the active `AbortController` in a `useRef` for `fetchAddressTxs` / `fetchAddressSummary` so starting a new fetch aborts any previous in-flight request.
  - Pass `controller.signal` from the hydration `useEffect` directly into `fetchUsdFromBlockchainCharts(selectedTx.time, controller.signal)`.

---

### 3.2 Medium Priority: Fee Rate Calculation (`sat/byte` vs `sat/vB`)
- **Locations**:
  - `src/App.jsx` (lines 327–333 and line 400)
  - `src/components/preview/TransactionPreview.jsx` (lines 87–91)
- **Issue**:
  In `src/App.jsx`:
  ```javascript
  const sizeBytes =
    typeof txd?.size === "number"
      ? txd.size
      : typeof txd?.weight === "number"
      ? Math.round(Number(txd.weight) / 4)
      : null;
  ```
  Blockchain.com's `rawtx` endpoint returns both `size` (total serialized byte length, including witness data) and `weight` (BIP141 weight units) or `vsize`. Because `typeof txd?.size === "number"` is checked first, SegWit and Taproot transactions use total `size` instead of virtual size (`vsize = weight / 4`), understating the fee rate displayed as `sat/vB` in `TransactionPreview.jsx`.
- **Recommendation**:
  Prefer `txd?.vsize` or `txd?.weight / 4` over `txd?.size` when calculating `sat/vB`:
  ```javascript
  const vBytes =
    typeof txd?.vsize === "number"
      ? txd.vsize
      : typeof txd?.weight === "number"
      ? Math.ceil(Number(txd.weight) / 4)
      : typeof txd?.size === "number"
      ? txd.size
      : null;
  ```

---

### 3.3 Medium Priority: Bitcoin Address Validation Regex & Input Normalization
- **Locations**:
  - `src/utils/validators.js` (lines 4–5)
  - `src/App.jsx` (lines 220–226)
- **Issue**:
  1. `isLikelyBtcAddress` uses `/^(bc1[a-z0-9]{10,}|[13][a-km-zA-HJ-NP-Z1-9]{20,})$/`.
     - Uppercase Bech32 addresses (valid per BIP173 when all-uppercase, e.g., from QR codes) fail validation because the regex only matches lowercase `bc1[a-z0-9]`.
     - Lowercase Bech32 excludes characters `1`, `b`, `i`, `o` in the data part (`[ac-hj-np-z02-9]`), and lengths range from 14 to 74 characters.
  2. In `src/App.jsx` (line 220):
     ```javascript
     if (isLikelyTxid(address) && !isLikelyBtcAddress(address))
     ```
     If a user enters a malformed address that is *not* a 64-char hex TXID (e.g., `"hello"`), `fetchAddressTxs` does not short-circuit before calling `blockchainAPI.getAddressTransactions(address)` and `fetchAddressSummary()`, firing 5 unnecessary network requests that all fail with 400/404.
- **Recommendation**:
  - Validate `!isLikelyBtcAddress(address)` upfront in `fetchAddressTxs` before firing the 5 API requests.
  - Refine `isLikelyBtcAddress` to support case-insensitive Bech32/Bech32m (`bc1q...`, `bc1p...`) and standard Base58Check length bounds (`26–35` characters).

---

### 3.4 Medium Priority: Rebroadcast Flow UX & Sequential Requests
- **Locations**:
  - `src/services/broadcastService.js` (lines 8–58)
  - `src/components/acceleration/AccelerationForm.jsx` (lines 80–93)
- **Issue**:
  1. `broadcastEverywhere` executes POST requests sequentially (`blockchain.info`, then a `for...of` loop over `ESPLORA_TARGETS`), each with a 20-second timeout. If endpoints are slow or timing out, the user can wait up to 60 seconds.
  2. In `AccelerationForm.jsx` (lines 87–93), `onAccelerate(...)` is called unconditionally even when `okCount === 0` (all broadcast endpoints failed), and calling `onAccelerate` immediately closes the modal (`setShowAcceleration(false)` in `App.jsx` line 422). This hides the per-endpoint result table (`result.results`) and error details that `AccelerationForm` just rendered on line 78.
  3. `estimatedConfirmationTime: Math.floor(Math.random() * 6) + 1` generates a random block estimate (1–6 blocks) unrelated to the transaction's actual fee rate vs. `mempool.space` recommended fees.
- **Recommendation**:
  - Run the broadcast requests in parallel using `Promise.all`.
  - Keep `AccelerationForm` open after broadcasting so the user can actually inspect the `result` table (`blockchain.info`, `mempool.space`, `blockstream.info`), or pass the results to `AccelerationHistory`.
  - Derive `estimatedConfirmationTime` from comparing `currSatVb` against `fees.fastestFee`, `fees.halfHourFee`, and `fees.hourFee`.

---

### 3.5 Low Priority: `useRateLimit` Silent Drop & Per-Second Root Re-renders
- **Locations**:
  - `src/hooks/useRateLimit.js` (lines 6–17)
  - `src/App.jsx` (lines 74, 79–83)
- **Issue**:
  1. `useRateLimit(2000)` silently drops calls made within 2 seconds of the previous call with no user feedback.
  2. `statusBarTime` state lives at the top of `App` and updates every 1,000 ms via `setInterval` (`App.jsx` line 81). This causes the entire `App` component and all non-memoized children (`Header`, `AddressInput`, `AddressSummary`, `TransactionSelector`, `TransactionPreview`) to re-render every second.
- **Recommendation**:
  - Move the 1-second clock timer inside `StatusBar.jsx` (or update every 15–30 seconds, since only `hour` and `minute` are displayed), eliminating per-second root re-renders in `App.jsx`.

---

### 3.6 Low Priority: Minor Styling & UI Details
- **Locations**:
  - `src/components/address/AddressSummary.jsx` (lines 32, 39, 62) & `src/components/preview/TransactionPreview.jsx` (lines 58, 71)
  - `src/components/preview/StatusBar.jsx` (lines 37–39 vs 58–60)
- **Issue**:
  - **Non-standard Tailwind class `bg-neutral-850/40`**: Tailwind CSS v3 does not define `neutral-850` by default, and `tailwind.config.js` has an empty `theme.extend`. As a result, `bg-neutral-850/40` generates no CSS class and falls back to a transparent background.
  - **Battery Indicator Mismatch on Galaxy Frame**: In `StatusBar.jsx`, the iPhone frame displays a `77%` bar width and `77%` label, whereas the Galaxy frame displays a `77%` green bar width (`w-[77%]`, line 58) paired with a hardcoded `45%` text label (line 60).
  - **Self-Transfer (`netValue === 0`)**: If a transaction consolidates UTXOs within the same address, `netValue` is `0` (minus fee), which classifies `isIncoming` as `false` ("Sent BTC") with `0.00 BTC` amount.

---

## 4. Documentation & Configuration Drift

Several documentation and configuration files are out of sync with the actual source code:

1. **`docs/HISTORICAL_PRICING.md` & `.env.example`**:
   - Both describe `src/services/historicalPriceService.js` and `VITE_BITQUERY_API_KEY` (Bitquery GraphQL + `mempool.space` historical price fallback).
   - **Actual Code**: `src/services/historicalPriceService.js` does not exist. `App.jsx` fetches historical prices directly from `https://api.blockchain.info/charts/market-price`.
2. **`SECURITY.md`**:
   - Lists **CoinGecko API** as an external API dependency and states **Blockchain.com API** only makes `GET` requests.
   - **Actual Code**: CoinGecko is not used; the app uses `blockchain.info` (including `POST /pushtx`), `mempool.space`, and `blockstream.info`.
   - Lists dependency versions as React `v18.2.0+` and Vite `v4.4.5+` (actual: React `19.2.3`, Vite `7.3.0`).
3. **`docs/DEPLOY.md`**:
   - Claims the repository includes `netlify.toml` and `public/_redirects`. Neither file exists in the repository.
4. **`package.json`**:
   - Version is `"0.0.1"`, whereas `CHANGELOG.md` and `docs/RELEASE_NOTES.md` document releases up to `0.4.0` (and `PRD.md` says `v0.2.0`).

---

## 5. Actionable Roadmap & Recommendations

### Immediate Fixes (Quick Wins)
1. **Wire `AbortController` signals** into `blockchainAPI` and `mempoolApi` Axios calls, and validate `isLikelyBtcAddress(address)` before firing network requests.
2. **Fix fee-rate calculation** in `App.jsx` to prioritize `weight / 4` (or `vsize`) over raw `size` so SegWit/Taproot fee rates are accurate in `sat/vB`.
3. **Keep `AccelerationForm` open** after rebroadcasting so users can view the per-endpoint broadcast status table, and parallelize `broadcastEverywhere` with `Promise.all`.
4. **Relocate `statusBarTime` interval** into `StatusBar.jsx` (or tick once per minute) to stop full-tree re-renders every second.
5. **Define `neutral-850`** in `tailwind.config.js` (e.g., `#1f1f1f`) or replace `bg-neutral-850/40` with `bg-neutral-800/40`, and align the Galaxy battery bar width (`w-[45%]`) with its `45%` label.

### Medium-Term Improvements
1. **Align or Implement `historicalPriceService.js`**: Either implement the documented `src/services/historicalPriceService.js` (using `mempool.space/api/v1/historical-price` and optional Bitquery) or update `docs/HISTORICAL_PRICING.md` and `.env.example` to reflect the Blockchain.com Charts implementation.
2. **Add Automated Testing & Linting**:
   - Add **Vitest** unit tests for `utils/validators.js`, `utils/formatters.js`, `utils/dateUtils.js`, and transaction net-value classification.
   - Add **ESLint** (`npm run lint`) and include it in `.github/workflows/ci.yml`.
3. **Sync Documentation & Version Metadata**: Update `package.json` version to `0.4.0`, update `SECURITY.md` API/dependency lists, and add `netlify.toml` (or remove the reference from `docs/DEPLOY.md`).
