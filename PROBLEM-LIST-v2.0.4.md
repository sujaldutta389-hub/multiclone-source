# PROBLEM-LIST — MultiClone v2.0.4 (blank-screen regression fix)

Owner's report (2026-11-19 ~09:36 IST, moto g62 5G): v2.0.3 does not open
properly — after opening, the screen is COMPLETELY BLANK, nothing shows.
v2.0.2 at least worked (cloning happened, it showed ANR "App isn't
responding" sometimes) — v2.0.3 is a regression to a fully blank screen.
He updated (installed v2.0.3 over v2.0.2) and opened it: blank.

Owner's clarifications (2026-11-19 ~09:38 IST):
1. Do NOT blame the hybrid combination (Island + NewBlackbox). The
   work-profile mode is a separate Activity + DeviceAdminReceiver and does
   not affect main-screen rendering. Focus on the STARTUP path only.
2. The blank screen means the INSIDE is broken too, not just the UI. The
   app is completely blank, nothing is visible, he cannot test anything.
   When the screen shows blank, something inside must also be wrong — the
   internal functions will not be in sync/working. Fix the startup chain
   so the app opens AND the inside works in sync.

## 1. Startup chain (v2.0.3, main process)

```
App.attachBaseContext
  -> BlackBoxCore.closeCodeInit / onBeforeMainApplicationAttach /
     AppManager.doAttachBaseContext (BlackBoxLoader.attachBaseContext) /
     onAfterMainApplicationAttach          (all try/catch)
App.onCreate
  -> AppManager.doOnCreate
       -> BlackBoxLoader.doOnCreate
            -> starts "multiclone-bcore-init" daemon thread:
               BlackBoxCore.doCreate() -> engineReady = true
               (latch counted down in finally, always)
       -> addServiceAvailableCallback
  -> AudioEngineHost.start (background daemon thread)
WelcomeActivity.onCreate   (LAUNCHER, theme WelcomeTheme)
  -> previewInstalledAppList()   (ViewModel + async repo call)
  -> jump() -> MainActivity.start() + finish()
MainActivity.onCreate
  -> super.onCreate -> work-profile stub check
  -> BlackBoxCore.onBeforeMainActivityOnCreate (try/catch)
  -> setContentView(viewBinding.root)   [toolbar + ViewPager2 + FAB]
  -> initToolbar -> initViewPager (background thread)
  -> initFab -> initToolbarSubTitle -> checkStoragePermission()
  -> BlackBoxCore.onAfterMainActivityOnCreate (try/catch)
MainActivity.initViewPager (background thread "multiclone-init-viewpager")
  -> awaitReady()  (30 s, one-shot)
  -> if false: log "Engine not ready — ViewPager will stay empty
     until refresh" and RETURN. No retry. No fallback.
  -> if true: BlackBoxCore.get().users -> build AppsFragment list ->
     set ViewPager adapter + dots indicator + page-change callback
AppsFragment.onStart
  -> registers BlackBoxCore.addServiceAvailableCallback (refresh list)
  -> viewModel.getInstalledAppsWithRetry(userID)  (3 retries, 1 s apart)
AppsRepository.getVmInstallList
  -> awaitReady() guard; if engine not ready, posts emptyList()
```

## 2. ROOT CAUSE — P1 (CRITICAL, proven by code reading)

**The home screen is populated ONLY if the engine reports ready within
30 seconds of launch, one-shot, with no retry and no fallback. If the
engine is slow or not ready in that window, the ViewPager is NEVER
populated and the screen stays empty (no clone list, no content) for the
whole session — which the owner (low vision) reads as a completely
blank screen.**

Evidence:
- `MainActivity.initViewPager()` (view/main/MainActivity.kt ~264-310):
  background thread calls `AppManager.mBlackBoxLoader.awaitReady()` with
  the 30 s default; on `false` it logs "Engine not ready — ViewPager
  will stay empty until refresh" and `return@Thread`. There is no retry
  loop, no fallback fragment, and no user-visible loading/error state.
  The comment itself admits the ViewPager "will stay empty".
- `BlackBoxCore.getUsers()` (`Bcore/.../BlackBoxCore.java:1195`) is
  `BUserManager.get().getUsers()` — a Binder call to the `:black`
  server process. It needs the engine/server up, which is WHY
  initViewPager waits. So the UI has a hard dependency on engine
  readiness to show ANY content.
- `AppsFragment` DOES have a retry (`getInstalledAppsWithRetry`, 3
  retries, plus a service-available callback in `onStart()`), but the
  fragment is only ever created if initViewPager populated the
  ViewPager. If initViewPager gave up, no fragment exists, so the retry
  never runs. The retry mechanism is unreachable exactly when it is
  needed most.
- `AppsRepository.getVmInstallList()` has an `awaitReady()` guard and
  posts an empty list when the engine is not ready, so even a created
  fragment shows "empty" until a retry succeeds.
- Comparison with the WORKING v2.0.2 (`~/workspace/new-clone-app/`):
  v2.0.2's launcher is `.HomeActivity`, which calls
  `setContentView(R.layout.activity_home)` IMMEDIATELY in onCreate and
  renders its clone list from LOCAL data (`CloneStore` /
  SharedPreferences) via `refreshCloneList()` — it does NOT wait for the
  engine to render. The engine is only touched when launching a clone
  (on a background thread). That is why v2.0.2 always showed its UI
  (and only ANR'd sometimes) while v2.0.3 shows nothing when the engine
  is slow. v2.0.3's fresh NewBlackbox base inverted this: its home
  screen REQUIRES the engine before showing anything.
- Why the engine may not be ready in 30 s on the owner's phone
  (contributing factors, not individually proven without logcat):
  `doCreate()` must start the `:black` server process
  (`ensureBlackProcessInitialized()`, up to 5 x 500 ms wait) and run
  `ensureProperInitialization()` + `ServiceManager.initBlackManager()`;
  on an UPDATE over v2.0.2 (stale engine data, first launch after
  install) this can be slow. `installSystemHooks()` is called OUTSIDE
  the try/catch in `doCreate()` (line 967), so a throw there fails the
  engine immediately. The exact sub-cause on his device needs logcat;
  the fix below removes the UI's hard dependency so ANY of these no
  longer blanks the screen.

## 3. ROOT CAUSE — P2 (HIGH, second single point of failure)

**`WelcomeActivity` has NO layout and NO guarantee that `jump()` runs.
If `previewInstalledAppList()` throws synchronously, `jump()` never
runs and WelcomeActivity (only a white splash window-background) stays
visible as a blank screen.**

Evidence:
- `WelcomeActivity.onCreate()` calls `previewInstalledAppList()` then
  `jump()` with no try/finally. `previewInstalledAppList()` builds a
  `ViewModelProvider` + `ListViewModel` and starts an async preview.
  Any synchronous throw there (ViewModel/factory/constructor) leaves
  the app stuck on a layout-less activity whose only visible content
  is the `splash.xml` window background (white + launcher icon).
- `WelcomeActivity` never calls `setContentView()`.

## 4. Ruled OUT (with evidence)

| Suspect | Evidence |
|---|---|
| Readiness latch deadlock | `BlackBoxLoader.doOnCreate()`: latch is counted down in a `finally` block in ALL paths (success, Exception, and the outer catch). `awaitReady()` also returns `false` immediately on the main thread and after the 30 s timeout on a background thread. The latch always releases; it cannot deadlock. The failure is engine-NOT-ready (or slow), not a stuck latch. |
| Work-profile (Island) hybrid | `WorkProfileManager.isRunningInWorkProfile()` is a simple, try/catch-wrapped `UserManager.isManagedProfile` call; it cannot throw or block. It is called in `App.attachBaseContext`, `App.onCreate`, `MainActivity.onCreate` only as a guard. The work-profile Activity + DeviceAdminReceiver are separate components, never invoked at startup. Per owner's clarification: not the cause, not removed. |
| Rebrand breaking a resource/manifest entry | `grep -r "blackboxa"` over app/src/main, Bcore/src/main/java, Bcore/src/main/cpp, app/src/main/res = 0 hits. Manifest launcher = `com.prem.multiclone.view.main.WelcomeActivity` (aapt2 badging). `MainActivity`, `WelcomeActivity`, `BlackBoxLoader` all present in the v2.0.3 dex. `ic_add`, `StateView`, `ViewPager2`, `WormDotsIndicator` all present in the APK. `splash.xml` exists. `Theme.MultiClone` (MaterialComponents DayNight) and `WelcomeTheme` (AppCompat DayNight + splash windowBackground) are valid. `activity_main.xml` and `themes.xml` were NOT modified by the v2.0.3 agent (git status). |
| Audio-engine hook blocking startup | `AudioEngineHost.start()` runs on a background daemon thread in `App.onCreate` (P2 fix from v2.0.1). It cannot block the main thread. |
| `checkStoragePermission()` dialog | Shows a MaterialDialog (title + buttons) when `MANAGE_EXTERNAL_STORAGE` is missing; a dialog is visible, not a blank screen. Not the blank-screen cause. |
| App/MainActivity never starts (manifest) | aapt2 badging: `launchable-activity: com.prem.multiclone.view.main.WelcomeActivity`; `MainActivity` is declared (MAIN, no LAUNCHER) and started internally by `WelcomeActivity.jump()`. |
| `doCreate()` on the main thread (v2.0.0 ANR) | v2.0.1/v2.0.3 run `doCreate()` on the "multiclone-bcore-init" background daemon thread in the main process (P1 fix kept). `awaitReady()` never blocks the main thread (returns false immediately there). |

## 5. FIXES (v2.0.4)

### F1 — MainActivity: render the home screen IMMEDIATELY, refresh when the engine is ready (P1)
`view/main/MainActivity.kt`, `initViewPager()` reworked:
- **Immediate (main thread, no engine wait):** build a default fragment
  list — `AppsFragment.newInstance(0)` (primary user) +
  `AppsFragment.newInstance(1)` (add-user page, matching the existing
  pattern where the last fragment is `newInstance(userList.size)`) —
  set the `ViewPagerAdapter`, dots indicator, and page-change callback
  right away in `onCreate`. The screen is NEVER blank: toolbar, FAB,
  and the fragment's loading/empty state are visible immediately.
- **Background refresh (retry, not one-shot):** a background thread
  waits with `awaitReady(120_000L)` (120 s, not a single 30 s shot).
  When the engine becomes ready it fetches the real user list
  (`BlackBoxCore.get().users`) and rebuilds the fragment list via
  `mViewPagerAdapter.replaceData(...)` on the UI thread. The fragments
  then load their data through the existing `onStart()` retry +
  service-available callback.
- If the engine never becomes ready, the default user-0 fragment stays
  visible (loading/empty state, toolbar, FAB) instead of a blank
  screen, and the fragment's own retry keeps trying.
- This restores the v2.0.2 property: the home screen renders without
  waiting for the engine.

### F2 — WelcomeActivity: always jump to MainActivity (P2)
`view/main/WelcomeActivity.kt`: wrap `previewInstalledAppList()` in
try/catch and call `jump()` in a `finally` block, so MainActivity
always starts even if the preview throws. Added `Log` import + TAG.

### Kept from v2.0.3 (no regression)
Auto-run L1–L12 (onTaskRemoved stops clones, stopWithTask=true,
START_NOT_STICKY, daemon stops when last clone dies, no boot
auto-start, Task Manager, JobScheduler cap 64, host KeepAliveService
dropped); privacy leak null override (`getLogSenderChatId()` = null);
GMS fail-fast (C1+C1b) + best-effort GMS install; audio ONE pipeline
(`AudioEngineHost` + AAR, background thread, per-clone vmic, native
hook NOT installed); work profile BETA (DeviceAdminReceiver,
WorkProfileManager/Activity); branding removed; Task Manager.

## 6. Version
- versionCode 7 -> 8, versionName "2.0.3" -> "2.0.4" (root build.gradle).

## 7. Verification (done 2026-11-19 ~10:00 IST)
- [x] Debug build green (2m 25s, BUILD SUCCESSFUL)
- [x] Release build green (5m 56s, BUILD SUCCESSFUL)
- [x] Signed APK: `~/workspace/multiclone-hybrid/multiclone-v2.0.4.apk`,
      4,583,722 B, sha256
      `69ae8f0a939d17a2e51d83a65387028c8ec0a59aea72d5e14afe09d7fb2102f7`
- [x] aapt2 badging: package `com.prem.multiclone`, versionCode **8**,
      versionName **2.0.4**, compileSdk 35; launcher
      `com.prem.multiclone.view.main.WelcomeActivity`
- [x] apksigner verify: **Verifies** (v1+v2+v3 true, 1 signer);
      signer cert SHA-256
      `e4824bde11c6532cef31ccc86c1ed82caa4beab159a415758fa5bde7aa73b4d5`
      — identical to v2.0.3, so it updates cleanly over v2.0.3
- [x] zipalign -c: OK (pre-sign and post-sign)
- [x] Bcore `libblackbox.so` (arm64 345,760 B + armeabi 221,352 B) +
      audio `libmulticlone_audioengine.so` (arm64 391,704 B + armeabi
      243,192 B) inside; vmic socket `com.rahul.micbooster.vmic` in dex
- [x] "Golden" = 0 in resources; LogSender chat ID `1003719573856` = 0
      in dex (privacy leak still fixed)
- [x] v2.0.4 fix markers in dex: "previewInstalledAppList failed,
      proceeding to MainActivity", "Engine not ready after 120s",
      "ViewPager refreshed with"
- [x] TaskManagerActivity + WorkProfileActivity +
      MultiCloneDeviceAdminReceiver in dex; release merged manifest has
      `android:largeHeap="true"` and DaemonService
      `android:stopWithTask="true"`
- [ ] On-device test (owner, moto g62 5G): app opens and shows the home
      screen (toolbar + clone list / empty state) immediately; clones
      appear when the engine is ready; no blank screen.

## 8. Honest limits
- No emulator on this VM, so the fix is code-verified only; the owner
  must confirm on-device that the home screen renders immediately.
- The exact sub-cause of the engine being slow/not ready on his phone
  (stale v2.0.2 data, slow `:black` start, `installSystemHooks` throw)
  is not proven without logcat; the fix removes the UI's hard
  dependency so any of these no longer blanks the screen, but if the
  engine itself never becomes ready, clones still cannot install/launch
  (the home screen will show, with an empty list). If that happens, a
  logcat capture at startup is the missing evidence.
- Split-APK GMS install still NOT fixed (biggest gap, carried from
  v2.0.2/v2.0.3); Google Sign-In still returns 0 in the worst case;
  Virtual Play Store unproven on-device; work profile still BETA.
