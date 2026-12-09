# Chrome Extension Invariants & Development Rules

This document defines the implementation guidelines, security invariants, storage rules, and Side Panel architecture for the Manifest V3 browser extension (`chrome-extension/`).

---

## 1. Zero-Build Architecture & Static Type Safety (ADR 004)

* **0ms Latency Development Loop**:
  - The extension runs directly from source. Chrome loads raw JS directly via "Load unpacked", avoiding compilation watcher latency.
  - Plain vanilla JavaScript (ES modules for background/popup/options/sidepanel, and classic scripts for content scripts).
* **Static Semantic Type Checking (`checkJs: true`)**:
  - `chrome-extension/tsconfig.json` MUST configure `"checkJs": true` and `"useUnknownInCatchVariables": false` with `"noEmit": true`.
  - Type checking is executed compile-free via `npm run typecheck` (`tsc --noEmit`).
* **Ambient Typings & Vendor Isolation**:
  - Ambient extension globals, DOM element augmentations (`currentTime`, `duration`, `dataset`), and window methods are declared in `chrome-extension/globals.d.ts`.
  - Third-party vendor bundles in `chrome-extension/vendor/` MUST include `// @ts-nocheck` and be excluded from `tsconfig.json`.
  - DOM element attribute setters MUST cast values to strings (`String(...)`) to satisfy semantic validation.
* **Packaging Toolchain (Vite 8 & Archiver 8)**:
  - Distribution bundling (`npm run build`) uses Vite 8 with native `rolldownOptions` and Archiver 8's ES6 `ZipArchive` streaming via `stream/promises.pipeline` to generate `perspective-prism-extension.zip`.

---

## 2. Security & Storage Invariants

* **BYOK Storage Isolation**:
  - User API keys, credentials, and sensitive settings MUST be stored exclusively in `chrome.storage.local` across both module (`config.js`) and script (`config-script.js`) variants.
  - `chrome.storage.sync` is strictly prohibited for secrets.
* **IPC Origin Verification**:
  - Service worker `background.js` MUST validate `sender.id === chrome.runtime.id` for all `chrome.runtime.onMessage` listeners, returning structured error objects `{ success: false, error: "...", code: "UNAUTHORIZED" }`.
* **Storage Eviction & Reserved Key Protection**:
  - When enumerating `chrome.storage.local` keys starting with `cache_` for TTL eviction or LRU pruning, all operations MUST filter targets using an `isCacheEntry(key, entry)` validator to exclude reserved non-analysis metadata keys (`cache_metrics`, `cache_metadata`, `cache_stats`, `cache_settings`).
* **Content-Hashed Storage Keys**:
  - Analysis cache entries must use key format `cache_${videoId}_${contentHash}`. If a response does not supply `content_hash`, compute a deterministic SHA-256 digest of the payload locally (`computeContentHash(data)`).
* **Storage Key Video ID Parsing**:
  - Extract video IDs from storage keys using `key.replace("cache_", "").split("_")[0]`.
* **Configurable TTL Propagation**:
  - All cache expiration routines (`checkCache`, `isExpired`, `cleanupExpiredCache`, `evictExpiredAndLRU`) MUST load the user-configured `cacheDuration` setting and pass the calculated `ttlMs` to all expiration checks.
* **Non-Cryptographic Fallback Hashing**:
  - Fallback hashing implementations used when `crypto.subtle` is unavailable MUST employ a 64-bit dual-pass algorithm combining DJB2 and SDBM formatted as a 16-character hex string.
* **Storage Migration Write & Cleanup Protection**:
  - Deletion of legacy keys (`chrome.storage.sync.remove(...)`) MUST be strictly guarded behind verified completion of `chrome.storage.local.set` (checking `chrome.runtime.lastError` or using `await`).
* **Strict URL Protocol Allowlisting**:
  - `sanitizeUrl()` and link sanitizers MUST enforce an explicit protocol allowlist (`protocol === "http:" || protocol === "https:"`). Non-allowlisted URLs MUST resolve to `"#"` and render as plain text.

---

## 3. Content Scripts & Load Order

* **Content Script Load Order**:
  - Scripts are injected into YouTube pages in this strict sequence:
    `logging-utils-script.js` → `config-script.js` → `video-utils-script.js` → `consent.js` → `claim-navigator.js` → `timeline-utils-script.js` → `content-markers-script.js` → `content.js`
* **Dual Script/Module Invariant**:
  - Shared utilities MUST maintain two variants when exposed to content scripts: a module version (`*.js`) with `export` statements, and a classic script version (`*-script.js`) without `export` statements.
* **ESLint Globals & Scoped Overrides**:
  - Functions defined in classic scripts (`*-script.js`), shared module classes (`CacheManager`), and Web APIs must be explicitly added to `globals` in `eslint.config.js`.
  - Transitive dependency overrides in `package.json` must always use parent-scoped overrides (e.g. `"minimatch@3": { ... }`).
* **Lint Hygiene & Intentional Non-Use**:
  - `no-unused-vars` in `eslint.config.js` MUST configure both `argsIgnorePattern: "^_"` and `caughtErrorsIgnorePattern: "^_"` so intentionally unused callback parameters and `catch` bindings are explicitly marked with a leading underscore.
  - Genuinely dead locals, functions, and legacy no-op shims MUST be deleted rather than silenced with underscore prefixes or inline disable comments.
* **Semantic Version Contracts in `overrides`**:
  - When configuring parent-scoped dependency overrides in `package.json` (e.g. `"minimatch@N": { ... }`), NEVER override a transitive dependency with an incompatible major version (e.g. pinning `brace-expansion@2.x` on `minimatch@10`, which requires `5.x`).
  - When performing major package upgrades, agents MUST audit existing `"overrides"` blocks to remove obsolete overrides that conflict with upstream dependencies.

---

## 4. Native Side Panel UI & Progressive Streaming

* **Zero-Latency Optimistic UI**: On analysis start or cache miss, `sidepanel.js` must immediately render 4 animated CSS shimmer cards (<50ms execution latency).
* **Progressive Stream Chunk Morphing**: As backend progress broadcasts arrive, skeleton cards morph into populated claim stance cards with confidence fill meters and stance chips.
* **Idempotent Skeleton Rendering**: Skeleton loaders (`renderOptimisticSkeletons`) MUST check if the container already has child nodes before clearing contents (`container.innerHTML = ""`). Clearing is restricted to context switches (`videoId`/`tabId` changes) or resets (`idle`/`error`).
* **SPA State Sync**: Content script broadcasts `VIDEO_NAVIGATED` and `YOUTUBE_NAVIGATED` upon `yt-navigate-finish`. Side Panel resets generation state, checks local cache (<20ms hit), or renders skeletons (<50ms miss).
* **State Preservation on Rebind**: When rebinding media playback listeners, do not reset monotonic sequence counters (`playbackSequence`). Compare node instances directly (`video !== activeVideoElement`).
* **Tab Context Isolation**: Reset generation IDs, sequence state, and tab scoping when switching active tabs or when tabs query returns no active tab.
* **UI Overlay Excise & Privacy Isolation**: Excised in-page overlays must not alter independent user dialogs (Privacy & Consent modals managed by `ConsentManager`).
* **Idempotent Service Worker Promise Getters**: Lazy initialization getters (`getClient()`) must return the cached Promise reference (`clientPromise`) directly to preserve promise identity during Service Worker wake-up.
* **Pre-Classification Disclaimer State**: When the backend returns an ineligible result (`eligibility.is_analysable === false`), the Side Panel MUST render `#state-ineligible` with category tags, confidence meter, and a prominent `[⚡ Analyze Anyway]` force-override button.
* **Epistemic Lens UI Component**: In `#state-results`, each claim card MUST render the interactive Epistemic Lens badge (primary/secondary theory chips), neutral summary, and collapsible quote accordion, ensuring all text content is sanitized prior to DOM insertion.
* **Onboarding Form Accessibility & Enter Key Submission**:
  - All form input fields in the Side Panel (such as `#supadata-key-input`) that lack a wrapping `<form>` element MUST implement an explicit `keydown` handler for the `"Enter"` key that prevents default form submission (`e.preventDefault()`) and programmatically triggers the primary action button (`keySaveBtn.click()`), ensuring seamless keyboard submission without page reloads.
  - Interactive onboarding inputs MUST include associated `<label>` elements with matching `for`/`id` attributes, dynamic `aria-label` updates on visibility toggles, and auto-focus (`input.focus()`) on state entry.

---

## 5. Analysis Concurrency, Override Replacement & Generation Invariants

* **Forced Override Replacement Protocol**:
  - When initiating an analysis with `forceOverride: true` (e.g., user clicks "⚡ Analyze Anyway") while an ordinary analysis is in flight or persisted:
    1. The client MUST abort the active `AbortController` via `cancelAnalysis(videoId)`.
    2. The client MUST clean up persisted request state and notify/clear pending resolvers.
    3. If an in-flight execution promise exists in `pendingRequests`, the client MUST explicitly `await` its settlement (catching rejections) before starting the forced analysis.
* **Service Worker Recovery Promise Lifecycle**:
  - In `recoverPersistedRequests()`, resumed execution promises MUST be registered into `this.pendingRequests` and `this.pendingRequestOptions`.
  - All registered recovery promises MUST be wrapped in a `try...finally` block that removes the promise from `pendingRequests` upon settlement, preventing memory leaks and ensuring subsequent ordinary requests do not deduplicate against stale settled promises.
* **Request Ownership & Superseded Event Filtering**:
  - Unique `requestId` values MUST be generated for analysis requests and propagated through all background state transitions (`in_progress`, `complete`, `cancelled`, `error`).
  - `sidepanel.js` MUST ignore `in_progress`, `complete`, and `cancelled` broadcast events if `state.requestId` is present and does not match `activeRequestId`.
* **Stale Completion & Cache Token Guard**:
  - `sidepanel.js` MUST NOT initiate `CHECK_CACHE` lookups for superseded completion events. Mismatched completions must break immediately without advancing `pendingCheckCacheToken` to prevent older results from validating themselves over newer active requests.
* **Active Override Alarm Suppression & Alarm Clearing**:
  - `cancelAnalysis(videoId)` MUST immediately clear scheduled alarms for that video (`chrome.alarms.clear(...)`).
  - `PerspectivePrismClient` MUST maintain an in-memory `activeOverrideVideoIds` Set tracking active overrides from the start of `performAnalysis` through completion.
  - The alarm listener MUST inspect `activeOverrideVideoIds` both before and after reading persisted state to suppress ordinary retries from running during override replacement windows.
* **Synchronous Pre-Registration for Alarm Retries**:
  - In `setupAlarmListener()`, the alarm retry execution promise wrapper and `AbortController` MUST be inserted into `this.pendingRequests`, `this.abortControllers`, and `this.pendingRequestOptions` *synchronously before* calling `this.executeAnalysisRequest()`.
  - `executeAnalysisRequest()` MUST check `signal.aborted` and `activeOverrideVideoIds` both before and after `await this.persistRequestState()` to abort cleanly before network dispatch.
  - `makeAnalysisRequest()` MUST reuse any pre-registered `AbortController` rather than overwriting it.
* **Strict Non-Null Request Ownership**:
  - `background.js` MUST guarantee unique, non-null `requestId` fallback generation for any request lacking one.
  - Background state transition guards MUST strictly require `!currentState || currentState.requestId === requestId`, forbidding `!currentState.requestId` fallback matching that allows unowned requests to overwrite active state.
* **In-Progress Ownership Stealing Prevention**:
  - In `background.js` `handleAnalysisRequest`, if an analysis is already `in_progress` and an incoming request is non-forced (`!options.forceOverride`), it MUST adopt `existingState.requestId` without overwriting `in_progress` storage state.
* **Side Panel Request ID & Timestamp Tracking Sets**:
  - `sidepanel.js` MUST maintain `supersededRequestIds` (`Set`), `completedRequestIds` (`Set`), and `lastCompletedAnalyzedAt` (`number`).
  - When replacing an active request in `startAnalysis`, the old `activeRequestId` MUST be added to `supersededRequestIds`.
  - Upon rendering or receiving a completion, the request ID MUST be recorded in `completedRequestIds` and `lastCompletedAnalyzedAt` updated.
  - `handleAnalysisState` MUST discard `complete` events whose `requestId` is present in `supersededRequestIds` or `completedRequestIds`, or whose `analyzedAt < lastCompletedAnalyzedAt`.
  - Tab and video navigation handlers MUST clear `supersededRequestIds`, `completedRequestIds`, and reset `lastCompletedAnalyzedAt = 0`.
* **Cross-Video Timestamp Isolation**:
  - `activeAnalysisStartTime` in `sidepanel.js` MUST be paired with `activeAnalysisVideoId` and only checked when `activeAnalysisVideoId === currentVideoId`.
  - On `VIDEO_NAVIGATED`, `YOUTUBE_NAVIGATED`, or tab change, `sidepanel.js` MUST reset `activeRequestId = null`, `activeAnalysisStartTime = 0`, and `activeAnalysisVideoId = null` to prevent timestamp leakage across different videos.
* **Synchronous Ownership Clearing on Complete**:
  - In `sidepanel.js`, `activeRequestId`, `activeAnalysisStartTime`, and `activeAnalysisVideoId` MUST be cleared synchronously upon receiving the matching `complete` status event before dispatching `CHECK_CACHE`.
  - Completed requests MUST NOT retain `activeRequestId` across the asynchronous cache lookup round-trip, as retaining ownership causes incoming progress and completion events from newer externally initiated analyses to be discarded by `(activeRequestId && state.requestId !== activeRequestId)`.
  - Cache staleness detection during asynchronous cache retrieval MUST rely exclusively on monotonic generational tokens (`pendingCheckCacheToken`) and checking `activeRequestId && expectedRequestId && activeRequestId !== expectedRequestId`.
* **Intermediate Retry Resolver Attachment**:
  - In `client.js` `performAnalysis()`, concurrent callers joining an in-flight execution that yields `{ isRetry: true }` MUST attach to `pendingResolvers` to await the terminal settlement broadcast by `notifyCompletion()`, preventing premature resolution during background retries.
* **Stale Cancellation Target Guard**:
  - In `background.js` `handleCancelAnalysis()`, the handler MUST capture `targetRequestId = message.requestId || preCancelState?.requestId || null` and verify that `message.requestId` matches `preCancelState.requestId` before calling `activeClient.cancelAnalysis(videoId)`.
  - State MUST only be transitioned to `cancelled` if `currentState.requestId === targetRequestId`.
* **Post-Persistence Abort Cleanup**:
  - In `client.js` `executeAnalysisRequest()`, the controller signal MUST be checked both before and after `await this.persistRequestState()`. If aborted post-persistence, the client MUST call `await this.cleanupPersistedRequest(videoId)` to prevent stranded recovery state in storage.

---

## 6. Quota Exhaustion & Client Fallback Invariants

* **`isModalHost` Gate for HTTP 402 Quota Detection**:
  - In `client.js` and `client-script.js`, the quota exhaustion path (`code: "QUOTA_EXHAUSTED"`, `isExhaustion: true`) MUST only activate when BOTH conditions are true:
    1. The HTTP response status is 402.
    2. `isModalHost` is `true` (i.e., `backendUrl` matches `*.modal.run`).
  - A non-Modal host returning 402 MUST be treated as a generic error, not a quota exhaustion event.
  - Tests MUST assert that a non-modal 402 does NOT set `isExhaustion: true` or `code: "QUOTA_EXHAUSTED"`.
* **Case-Insensitive Body Scanning for Exhaustion Signals**:
  - All response body text checks for quota/credit exhaustion signals MUST normalize to lowercase first:
    ```js
    const bodyText = (await response.text()).toLowerCase();
    const isExhausted = bodyText.includes("out of credits") || bodyText.includes("quota exceeded");
    ```
  - Never use bare `.includes("Out of credits")` (capital-O) or any case-sensitive variant. Modal's error message casing is not guaranteed stable across SDK versions.

---

## 7. BYOK Config & Live Key Synchronization Invariants

* **New Config Fields Must Survive Options Saves**:
  - User-facing options-page save paths that write a full `config` replacement (`saveApiKeys()`, `saveSettings()`) MUST use read-modify-write (`{ ...await configManager.load(), ...updates }`) so any field added to `DEFAULT_CONFIG` (in BOTH `config.js` and `config-script.js`) survives every save. (Implemented for `supadataApiKey` in Track 4 of the BYOK spec, PR #108.) `resetToDefaults()` is the deliberate exception: it intentionally replaces the stored config with `DEFAULT_CONFIG` and MUST NOT be converted to read-modify-write.
  - Overlapping config saves MUST be rejected via the shared `isConfigSaveInFlight` guard (`options.js`), with both save controls disabled for the save duration and validation-derived button state restored on completion. Any new config-writing control — including reset paths — MUST join the guard: concurrent read-modify-write invocations that each disable only their own button silently drop the other save's fields (Greptile P1, PR #108).
* **Single Live-Sync Listener & Fresh Dispatch**:
  - `sidepanel.js` and `background.js` MUST each register exactly one `chrome.storage.onChanged` listener scoped to local `config` changes, normalizing missing/non-string keys to `""` (never reusing a stale key after deletion).
  - The side panel MUST re-read `ConfigManager.load()` immediately before every `ANALYZE_VIDEO` dispatch, with request-ownership/token rechecks after the await; the background MUST resolve `message.supadataApiKey || config.supadataApiKey` from its event-updated snapshot.
  - Key changes MUST NOT recreate the analysis client; the `getClient()` cached-Promise identity is preserved across config updates.
* **Credential Lifetime Boundary**:
  - `supadataApiKey` MUST NOT be persisted into pending/retry request state; `persistRequestState()` strips it from the merged options copy without mutating caller-owned objects.
  - Request execution rehydrates the latest local-config key only when options lack their own `supadataApiKey` property (explicit empty strings are preserved, so keyless intent stays keyless).
  - `createAnalysisJob()` sends `X-Supadata-Key` only for a non-empty string options key, and `pollJobStatus()` attaches `statusData.error_code` (canonical backend field) to the thrown error as `err.code`.

