# MultiClone v2.0.3 — PROBLEM-LIST (written AS I GO — loud thinking)

**Version:** 2.0.3 (code 7) — hybrid: stock upstream NewBlackbox + Island work-profile mode + our audio engine (ONE pipeline).
**Base:** pristine NewBlackbox (ALEX5402/NewBlackbox, Apache-2.0), cloned fresh to `~/workspace/multiclone-hybrid/`. NOT the MultiClone Pro worktree, NOT Gemini's modified source.
**Date:** 2026-11-19. **Status:** IN PROGRESS — rebrand + privacy fix done; debug build retry pending; audio integration + Bcore fixes + work-profile mode pending.
**Standard:** professional-grade. Root causes, not band-aids. Every entry: problem, file + line, evidence, severity, fix + reasoning.

---

## A. PRIVACY / DATA LEAKS (owner: "keep hunting for loopholes")

### P1 — CRASH-LOG UPLOAD LEAK (upstream author's Telegram) — FIXED + VERIFIED
- **Problem:** On ANY crash, the engine silently uploads device info + full `logcat -d -v threadtime` to the upstream author's Telegram chat.
- **File + line:** `Bcore/src/main/java/top/niunaijun/blackbox/app/configuration/ClientConfiguration.java:39-40` — `getLogSenderChatId()` returns hardcoded `"-1003719573856"`. `Bcore/src/main/java/top/niunaijun/blackbox/BlackBoxCore.java:2072` — `sendLogs()` returns early only if chatId is null/empty, else writes device info + logcat and POSTs via `LogSender` to `https://logs-sender-api.vercel.app/api/<chatId>/upload`. `SimpleCrashFix` calls `sendLogs()` automatically on crashes — no tap needed. Settings also had a manual `send_logs` trigger.
- **Evidence:** grep found the chat ID in `ClientConfiguration.java:39`; `BlackBoxCore.java:2072` `sendLogs()`; Settings `send_logs` preference.
- **Severity:** CRITICAL (privacy — every crash leaks device data + logs to a stranger's Telegram).
- **Fix applied:** (a) base class `getLogSenderChatId()` now returns `null`; (b) `BlackBoxLoader.kt` anonymous `ClientConfiguration` overrides `getLogSenderChatId()` to return `null`; (c) Settings `send_logs` preference + handler removed. **Verified:** chat ID `"-1003719573856"` = 0 hits anywhere in `~/workspace/multiclone-hybrid/`; `getLogSenderChatId` returns null in both places; `send_logs` = 0 hits; `sendLogs` early-return on null confirmed (`BlackBoxCore.java:2073`). Owner said "very good".
- **Standing order:** null override must stay. NEVER set a chat ID.

### P2 — NO OTHER NETWORK LEAKS FOUND (checked)
- **Checked:** all network calls in the base. ONLY `LogSender.java` (fixed in P1). Hardcoded URLs: ONLY the logs-sender-api URL (now unreachable — chatId null). NO Proxy/IP-leak code (no ProxyManager / NetworkCountryDetector / proxyscrape / geonode / ip-api). NO telemetry / analytics / Firebase / Crashlytics.
- **Evidence:** grep for `http`, `URL(`, `OkHttp`, `Retrofit`, `Firebase`, `Crashlytics`, `analytics` across `app/src/main/java` + `Bcore/src/main/java`.
- **Severity:** none. **Fix:** none needed. Recorded so the hunt is auditable.

### P3 — EXPORTED COMPONENTS (checked — correct)
- **Checked:** app manifest `exported=true` only on launcher / shortcut / Main activities (correct). Bcore providers `exported=false`. One stub receiver `exported=true` with app-specific action `${applicationId}.stub_receiver` (by design — the stub must be reachable by the system).
- **Severity:** none. **Fix:** none needed.

### P4 — VPN SERVICE BLACKHOLES CLONE TRAFFIC IF ENABLED — FIXED 2026-11-19 ~07:40 IST
- **Problem:** `ProxyVpnService` establishes a local TUN (10.0.0.2, DNS 8.8.8.8/8.8.4.4) but NEVER forwards packets — the loop only sleeps 10 s + checks the fd. There is NO `Socket` / forwarding code. If the user enables the VPN, ALL clone network traffic is blackholed (apps appear offline / hang on network).
- **File + line:** `Bcore/.../ProxyVpnService` (TUN setup + sleep loop, no forwarding). Toggle: `app/src/main/res/xml/setting.xml:25` (`use_vpn_network`), handler `app/src/main/java/com/prem/multiclone/view/setting/SettingFragment.kt:34`, permission flow `app/src/main/java/com/prem/multiclone/view/main/MainActivity.kt:208-222` (`VpnService.prepare`).
- **Evidence:** read `ProxyVpnService` — TUN established, loop sleeps, no packet forwarding. Default OFF (`BlackBoxLoader.kt:24` `mUseVpnNetwork` default `false`), so it only bites if the user turns it on.
- **Severity:** HIGH (breaks all clone networking if enabled).
- **Fix applied:** REMOVED the `use_vpn_network` toggle from Settings (`setting.xml`), its handler + `when` branch in `SettingFragment.kt`, the `checkVpnPermission()` call in `MainActivity.onCreate` (line 70 — it asked for VPN permission on EVERY launch), and the dead `checkVpnPermission()` function + `vpnPermissionResult` launcher + `VpnService` import. Verified: `use_vpn_network` = 0 hits in `app/src/main/res/xml/` + `app/src/main/java/`. The engine-side `mUseVpnNetwork` stays default `false` in the loader (inert, no UI trigger). Do NOT attempt to "fix" the VPN by writing a forwarder in this round (a correct userspace VPN forwarder is a large, risky feature; removing the dead toggle is the professional fix). Recorded as a known limitation if the owner later wants a real VPN.

### P5 — LOCATION: virtual location is FAKE location TO clones, not a leak
- **Checked:** `BLocationManagerService` / `BLocationManager` / `ILocationManagerProxy` provide (fake) location TO clones. They do NOT send the real location out.
- **Severity:** none. **Fix:** none needed.

---

## B. CRASH / FREEZE — ROOT CAUSES

### P6 — `doCreate()` ON THE MAIN THREAD = THE ANR ROOT CAUSE — FIX PENDING
- **Problem:** `BlackBoxLoader.doOnCreate` calls `BlackBoxCore.doCreate()` synchronously on the main thread. Engine init (native load, package scan, service start) blocks the UI thread → ANR / freeze at app start. This is the same root cause v2.0.0/v2.0.1 fixed in Gemini's source, but pristine upstream still has it.
- **File + line:** `app/src/main/java/com/prem/multiclone/view/main/BlackBoxLoader.kt` (`doOnCreate` → `BlackBoxCore.doCreate()` on main thread).
- **Severity:** CRITICAL (the #1 freeze).
- **Fix (planned):** move `doCreate()` to a background thread + readiness latch (same pattern as v2.0.1: init off main thread, UI shows loading until ready, clone actions wait on the latch). Reason: engine init is heavy I/O + native work; it must never run on the UI thread. This is a root-cause fix, not a timeout tweak.

### P7 — GMS FAIL-FAST GAP (login freeze) — FIX PENDING
- **Problem:** upstream has NO fail-fast at all for unresolvable GMS service binds. When a clone binds a GMS service that does not exist in the virtual environment, the intent falls through to the REAL ActivityManager and stalls → "Continue with Google" / "Get OTP" freezes the whole app. Upstream also has NO VirtualProfileStore / spoof toggle and NO GMS spoof in `IPackageManagerProxy`, so the fix is applied WITHOUT the spoof condition.
- **File + line:** `Bcore/.../fake/service/IActivityManagerProxy.java` (`BindServiceCommon` — no `resolveInfo == null` fail-fast).
- **Severity:** CRITICAL (the login freeze).
- **Fix (planned):** C1/C1b fail-fast — if `resolveInfo == null` for a GMS service intent, fail fast (return null / throw `NameNotFoundException`) so the clone falls back to manual OTP / web login instead of freezing. Reason: a virtual environment must never forward an unresolvable virtual bind to the real system — the real system cannot resolve a virtual service, so it stalls.

### P8 — GMS INSTALL ROLLS BACK ON FIRST FAILURE — FIX PENDING
- **Problem:** `GmsCore` install returns on the FIRST failure and does a FULL rollback (`uninstallGApps`). One flaky GMS component kills the whole GMS install → virtual Google Play Services never completes → login fails.
- **File + line:** `Bcore/.../GmsCore` (install returns on first failure + full rollback via `uninstallGApps`).
- **Severity:** HIGH.
- **Fix (planned):** best-effort install — try each GMS component, log failures, continue with the rest, no full rollback. Reason: GMS is many components; a single component failing must not destroy the rest. Partial GMS is strictly better than no GMS.

### P9 — SPLIT-APK GMS GAP — NOT FIXED IN THIS ROUND (honest limit)
- **Problem:** `installPackageAsUser` installs only the BASE APK; `splitSourceDirs` is never handled anywhere in Bcore. GMS is a split APK, so virtual GMS can never install completely through this path.
- **File + line:** `Bcore/.../pm/BPackageManagerService.java` (`installPackageAsUserLocked` — no split handling); grep for `splitSourceDirs` in Bcore = 0 hits.
- **Severity:** HIGH (caps how complete virtual GMS can be).
- **Fix:** NOT in this round. Needs a framework-level change (split-APK install through the virtual package manager + split native-lib extraction + split dex handling) and on-device verification. Doing it blind risks breaking all installs. Recorded honestly; the work-profile mode (real GMS) is the clean path to working Google login in v2.0.3.

### P10 — ANTI-DETECTION SELF-KILL: `AntiVirtualDetectProxy` IS A STUB (no-op) — GAP RECORDED
- **Problem:** When a cloned app detects the sandbox it kills ITSELF via `Process.killProcess()` / `System.exit()`. The engine's defence is a stub: `AntiVirtualDetectProxy.install()` only logs "AntiVirtualDetect proxy installed" and sets `sInstalled = true` — the comments admit the hook "needs to be done differently" and "for now, let's just log". The `BrowserEngineProxy.KillProcess` proxy only LOGS the kill and then INVOKES the original method (passes the kill through). So nothing stops a clone from killing itself on detection.
- **File + line:** `Bcore/src/main/java/top/niunaijun/blackbox/fake/service/AntiVirtualDetectProxy.java:40-80` (install is a no-op); `Bcore/src/main/java/top/niunaijun/blackbox/fake/service/BrowserEngineProxy.java:73-84` (`KillProcess` passes through).
- **Evidence:** read both files. `install()` has no hooking code; `KillProcess.hook()` calls `method.invoke(who, args)`.
- **Severity:** MEDIUM (only affects apps with aggressive anti-detection; most apps do not self-kill).
- **Fix:** NOT in this round — a real `Process.killProcess` / `Runtime.exit` hook needs a framework-level method hook that is proven safe; a wrong hook can break the whole engine. The WORKING protection that does exist is `BActivityThread.installContentProvider` (`BActivityThread.java:813`) which SKIPS known anti-detect providers (Hades, etc.) so they never load and never call `System.exit()`. Recorded as a known gap.

---

## C. BACKGROUND KILL — THE OWNER'S CORRECTION (our app's fault, not the phone's)

### P11 — NO BACKGROUND-KILL CODE EXISTS IN OUR APP (proven) — the Home cut-off is a MISSING keep-alive, not a kill
- **Owner's claim:** "The phone is NOT killing it — OUR clone app itself is doing the background kill. All other apps run smoothly; only our clone app has this problem."
- **Investigation (grep, whole tree — host app + Bcore):**
  - `killProcess` / `System.exit` (Java/Kotlin): only `ProcessRecord.java:63` (`Process.killProcess(pid)` inside `ProcessRecord.kill()`), `BActivityThread.java:813` (comment — clones' anti-detect providers call `System.exit()`), `AntiVirtualDetectProxy.java:55` (comment), `BrowserEngineProxy.java:73` (proxy, passes through).
  - `killBackgroundProcesses` / `forceStopPackage`: 0 hits.
  - `finishAndRemoveTask` / `removeTask` / `removeAllTasks`: 0 hits.
  - Native `kill(` / `exit(` / `_exit` / `abort(` in `Bcore/src/main/cpp/`: 0 hits.
  - `onTaskRemoved` / `onTrimMemory` / `onLowMemory` in app + Bcore: only `AppJobServiceDispatcher` / `AppServiceDispatcher` / `ProxyJobService` forwarding lifecycle to the CLONE's own services (normal Android behaviour, not a kill).
  - `removeStaleTasksForClone`: 0 hits. `CrashGuard`: DOES NOT EXIST in upstream (no such file).
  - App module: NO kill calls on destroy/background (0 hits).
- **The 4 `.kill()` call sites (`BProcessManagerService.java`):**
  - `:168` `attachClientL` — `app.kill()` when the client binder is null during process ATTACH (startup-failure cleanup, not background).
  - `:194` `onProcessDie` — `record.kill()` when the binder ALREADY died (death-notification cleanup; the process is already dead).
  - `:230` `killAllByPackageName` — kills all processes of a package. Callers: ONLY `BPackageManagerService.java:559` (`uninstallPackage`) and `Settings.java:213,228` (`updatePackageLP` — package removed/updated in the package database).
  - `:246` `killPackageAsUser` — kills all processes of a package for a user. Callers: ONLY `BPackageManagerService.java:534` (`uninstallPackageAsUser`), `:578` (`clearPackage` — clear data), `:587` (`stopPackage` — explicit force-stop), `:703` (`installPackageAsUserLocked` — kill old process before reinstall/update).
- **Conclusion (proven):** EVERY kill path is gated behind an explicit lifecycle operation — uninstall, clear-data, force-stop, reinstall/update. NONE fires on Home / background. There is NO code in our app that kills clones when they go to background. The owner's literal claim ("our app kills it") is not what the code does — BUT the observed symptom is real, and the REAL cause is the next entry (P12): the app has NO keep-alive, so when it goes to background Android is free to kill the host process, and the clone (which lives INSIDE the host process) dies with it. Other apps survive Home because they are separate processes; a clone is not.
- **Severity:** the symptom is CRITICAL; the diagnosis matters because the fix is keep-alive, not removing a kill.
- **Fix:** see P12. No kill code is removed (all kill paths are legitimate lifecycle operations — removing them would break uninstall / force-stop / reinstall).

### P12 — KEEP-ALIVE MISSING: daemon OFF by default, NO battery exemption, NO KeepAliveService — PARTLY FIXED
- **Problem:** Upstream has essentially NO keep-alive by default. (a) `DaemonService` (Bcore, a foreground service that keeps the server process alive) is gated on `isEnableDaemonService()`, which the loader overrides to `mDaemonEnable` — and `mDaemonEnable` defaults to FALSE (`BlackBoxLoader.kt:20`). (b) NO battery-optimization exemption anywhere in upstream (grep = 0). (c) NO `KeepAliveService` / `CloneKeepAliveService` in upstream (the v2.0.x trio does not exist here). So when the user presses Home, the host process has no foreground-service anchor and no battery exemption — Android (and Motorola's background manager) can kill it at any time, and every clone inside it dies.
- **File + line:** `app/src/main/java/com/prem/multiclone/view/main/BlackBoxLoader.kt:20` (`mDaemonEnable` default false), `:255-259` (`isEnableDaemonService()` returns `mDaemonEnable`); `Bcore/src/main/java/top/niunaijun/blackbox/BlackBoxCore.java:877` (daemon start gated on `isEnableDaemonService()`); Settings toggle `app/src/main/res/xml/setting.xml:21` (`daemon_enable`).
- **Evidence:** `mDaemonEnable` default false; grep `BatteryExemption` / `REQUEST_IGNORE_BATTERY` / `KeepAliveService` = 0 hits in upstream.
- **Severity:** CRITICAL (this IS the Home cut-off).
- **Fix applied (a):** `mDaemonEnable` default changed to TRUE (`BlackBoxLoader.kt:20`, verified). **REVISED 2026-11-19 ~08:00 IST (L1/L2 research):** (b) a separate host `KeepAliveService` and (c) a battery-optimization exemption are DROPPED — they would add a SECOND always-on keep-alive on top of the daemon, which is exactly the auto-run bug (L1/L2). The conditional `DaemonService` (stops on task-removed / idle, no auto-restart) IS the keep-alive. A battery exemption would let the app linger in the background after the user is done, which is the bug. The daemon's foreground-service status already protects the app while a clone is in use; no exemption is needed. Reason recorded so the dropped items are a decision, not an oversight. (b) add a foreground `KeepAliveService` (START_STICKY, persistent notification) started from `App.onCreate` / `MainActivity`; (c) add a battery-optimization exemption request (`ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) on first run. Reason (root cause, not band-aid): a virtualization host MUST hold a foreground anchor, because all clones live inside its process — if the host dies, every clone dies. A real app survives Home because the system manages it as its own process; a clone has no process of its own, so the host must be kept alive explicitly. Note: `DaemonService.DaemonInnerService` (`DaemonService.java:157,162`) calling `stopSelf()` is BY DESIGN (the standard notification-hide trick for the inner service), not a kill path — it stops the inner helper, not the daemon.

---

## D. RAM / STORAGE — "BEHAVES LIKE A CHEAP PHONE"

### P13 — `largeHeap` NOT SET in either manifest — FIXED 2026-11-19 ~07:40 IST
- **Problem:** `largeHeap` is NOT set in the app manifest or the Bcore manifest (grep = 0). Without it, the host app AND every clone/agent process get the DEFAULT heap limit (typically 256 MB, can be 128–192 MB on some devices). A virtualization engine that loads multiple apps + hooks + native libs in one process, on a 256 MB heap, GCs constantly (freeze / glitch) and can OOM-crash. This is WHY the app "behaves like a cheap phone with no RAM" — it is running with a small heap on a phone that has plenty.
- **File + line:** `app/src/main/AndroidManifest.xml` (`<application>` — no `android:largeHeap`); `Bcore/src/main/AndroidManifest.xml` (same).
- **Evidence:** grep `largeHeap` = 0 hits in both manifests. v2.0.x HAD `largeHeap="true"` (it was in the v2.0.x manifest) — pristine upstream lost it.
- **Severity:** HIGH (directly explains the "no RAM" symptom + contributes to freeze/glitch).
- **Fix applied:** added `android:largeHeap="true"` to `<application>` in `app/src/main/AndroidManifest.xml` (verified, line 20). (application-level attribute — applies to ALL processes of the app: main + agent + server). Reason: the host is a multi-app runtime, not a single app; the default heap is sized for one app. This is the standard, correct fix for a virtualization host. It does not "waste" RAM — it only raises the ceiling; the app still uses only what it needs.

### P14 — `JarConfig.getOptimalBufferSize()` degrades on a small heap — FIXED BY P13
- **Problem:** `JarConfig.java:98-103` reads `Runtime.getRuntime().maxMemory()` and picks a buffer size: >512 MB → MAX, >256 MB → DEFAULT, else MIN. With `largeHeap` off, `maxMemory` is small, so the engine picks the MIN buffer — slower I/O everywhere.
- **File + line:** `Bcore/src/main/java/top/niunaijun/blackbox/core/system/JarConfig.java:98-103`.
- **Severity:** MEDIUM (a consequence of P13, not a separate bug).
- **Fix:** fixed by P13 (`largeHeap` raises `maxMemory`, so the buffer size picks MAX/DEFAULT). No separate change needed. Recorded so the mechanism is understood.

### P15 — PER-CLONE STORAGE: layout correct, data dir IS created at install — VERIFIED (first finding corrected)
- **Problem:** The per-clone storage LAYOUT is correct — `BEnvironment.getDataDir(packageName, userId)` returns `<virtualRoot>/data/user/<userId>/<packageName>`, separate per clone. BUT `getDataDir()` does NOT call `mkdirs()` (it only returns the `File` path), and `BPackageManagerService.installPackageAsUserLocked` (line 648) contains NO `getDataDir` / `mkdirs` call — so the data dir is NOT created during install. Whether it is created lazily before first use (and whether a missing dir can crash a clone) is still being investigated. If a clone starts and its data dir does not exist, file writes fail and the clone can crash.
- **File + line:** `Bcore/.../BEnvironment.getDataDir` (returns path, no mkdirs); `Bcore/.../pm/BPackageManagerService.java:648` (`installPackageAsUserLocked` — no data-dir creation).
- **Evidence:** read both; grep `mkdirs` in the install path = 0.
- **Severity:** HIGH (a missing data dir is a crash path).
- **CORRECTION 2026-11-19 ~08:00 IST — my first finding was WRONG.** I grepped only `installPackageAsUserLocked` for `mkdirs` and missed the installer chain. The data dir IS created at install: `installPackageAsUserLocked` (line ~703) calls `BPackageInstallerService.installPackageAsUser()`, whose executor chain runs FIRST `CreateUserExecutor` (`BPackageInstallerService.java:30`), which does `FileUtils.mkdirs(getDataDir)` + `getDataCacheDir` + `getDataFilesDir` + `getDataDatabasesDir` + `getDeDataDir` (`CreateUserExecutor.java:17-21`). `updatePackage` skips CreateUserExecutor (only CreatePackage + Copy) — correct, because the data dir already exists from the original install. `clearPackage` runs RemoveUser + CreateUser (recreates the dir after clearing). `shared_prefs` is created lazily by Android on first write (normal). So per-clone storage IS correctly allocated and isolated at install. **No fix needed. No change made.** The lesson is recorded: a narrow grep is not proof — the executor chain is where install work happens.
- **Status:** VERIFIED WORKING (corrected). No fix needed.

### P16 — COMPRESSION HYPOTHESIS: REFUTED WITH EVIDENCE (no compression in the install/storage path)
- **Owner's hypothesis:** "the compression/squeezing of the clone's storage might be causing the crashes/freezes."
- **Investigation:** `CopyExecutor.java` copies the APK by plain `FileUtils.renameTo` or `FileUtils.copyFile` (byte-for-byte, `FileChannel` / 4 KB buffer, NO compression) and sets it read-only. Native libs are EXTRACTED from the APK (decompression, not compression). All `Zip` / `GZIP` / `ZipFile` / `ZipInputStream` use in Bcore is READ-ONLY extraction (`AbiUtils`, `DexFileRecovery`, `JarUtils`, `NativeUtils` — reading APK contents). NO `ZipOutputStream` / `GZIPOutputStream` / `Deflater` anywhere in the tree.
- **Evidence:** read `CopyExecutor.java`; grep `ZipOutputStream|GZIPOutputStream|Deflater|compress` in Bcore = 0 hits (write side).
- **Conclusion:** (a) NO compression in the storage path. (b) Compression does NOT cause the crash/freeze. (c) NO change made. The REAL causes are the known ones: main-thread stalls (P6), GMS fail-fast gaps (P7), missing keep-alive (P12), small heap (P13), and the split-APK GMS gap (P9). Recorded so the hypothesis is closed with evidence, not dismissed on say-so.

### P17 — BIG APPS (50–300 MB): NO SIZE LIMIT, NO TIMEOUT, NO SPACE CHECK — VERIFIED, NO BLOCKER
- **Owner's lead:** "Many apps are 50–300 MB. The clone app may not support big applications."
- **Investigation:** No size limit, no timeout, no storage-space check in the install path (grep `getFreeSpace` / `getUsableSpace` / `MAX` / `TIMEOUT` / size-limit = 0). The APK is passed by FILE PATH to the server process (`installPackageAsUserLocked` opens it from disk), NOT by Binder bytes — so the 1 MB Binder transaction limit does NOT apply. `installPackageAsUserLocked` parses the APK (`getPackageArchiveInfo`) and checks ABI support (`AbiUtils.isSupport`).
- **Evidence:** read `installPackageAsUserLocked`; grep for size/timeout/space checks = 0.
- **Conclusion:** Big apps are supported in principle — no hard limit. The real cost is a DOUBLE COPY for large APKs (URI → cache dir → base APK dir = 2× the APK size in I/O), which makes big-app install slow but not failing. Install runs on a background thread (`AppsRepository` uses `Dispatchers.IO`), so it does not freeze the UI. No fix needed for a limit that does not exist; the double-copy is a performance note, not a crash cause.

---

## E. SDK / ANDROID 15 + 16

### P18 — SDK LEVELS: targetSdk 36 bump REVERTED to 34/35 (L10 — blind bump, needs proxy-layer audit)
- **Owner's order:** must work on all phones, Android 15 and 16. Raise SDK as high as the engine safely allows (up to API 36) if it builds cleanly; if not, report the exact blocker.
- **Current:** `build.gradle` `compileSdkVersion = 35`, `targetSdk` 34 (set in app `build.gradle`). Installed platforms: `android-34`, `android-35`, `android-36`, `android-36-ext19`. Build-tools: `34.0.0`, `35.0.0` (no 36.0.0 — build-tools 35.0.0 can still build against compileSdk 36). AGP 8.13.2; `gradle.properties` has `android.suppressUnsupportedCompileSdk=35`.
- **Note (professional judgment):** `targetSdk` 34 already RUNS on Android 15/16 — `targetSdk` only controls which behaviour changes apply, it does not prevent running on newer Android. Raising `targetSdk` to 36 enables Android 16 behaviour changes (16 KB page size, edge-to-edge, foreground-service rules) that the engine's heavy reflection may not handle — and runtime behaviour on Android 16 CANNOT be verified on this VM (no emulator, no KVM). The honest test the owner set is "builds cleanly": if the debug/release build compiles with compileSdk 36 + targetSdk 36, use it; if it fails, record the exact blocker and fall back to 34/35. On-device testing on Android 15/16 is still required to confirm runtime behaviour.
- **Severity:** MEDIUM. **REVERTED 2026-11-19 ~08:00 IST (L10):** the 36 bump was a BLIND bump — no proxy-layer audit was done, and upstream pins targetSdk 28 deliberately because raising it changes platform behaviours the engine relies on (implicit-intent visibility, package visibility, background limits, storage). "Builds cleanly" does NOT prove the ~80 I*Proxy classes work at targetSdk 36 (runtime behaviour, not compile-time). Reverted to the PROVEN v2.0.x values: compileSdkVersion 35, targetSdkVersion 34, `android.suppressUnsupportedCompileSdk` 35 (all verified). targetSdk 34 RUNS on Android 15/16 (it only opts out of the newest behaviour changes) — so Android 15/16 compatibility is kept. A 35/36 move needs the proxy-layer audit as separate work, not a blind bump. This supersedes the earlier P18 bump; the conflict is recorded here deliberately.

---

## F. BRANDING / LICENSE (owner: "make it look 100% his")

### P19 — REBRAND DONE
- Package `com.prem.multiclone`, app name "MultiClone", versionCode 7, versionName 2.0.3, targetSdk 34 (→ 36 per P18), minSdk 21, compileSdk 35 (→ 36 per P18). App-module source moved `top.niunaijun.blackboxa` → `com.prem.multiclone`; Bcore engine package kept `top.niunaijun.blackbox` (native JNI bindings depend on it). `AntiDetection.cpp` data path updated to `/data/data/com.prem.multiclone`. `BPackageManager.java` host-prefix check changed to dynamic `BlackBoxCore.getHostPkg()`. Whole app DARK MODE (`Theme.MultiClone`, parent `Theme.MaterialComponents.DayNight.NoActionBar`, `MODE_NIGHT_YES` forced, dark palette, `values-night/colors.xml`). Green "M" icon from v2.0.x (all densities + adaptive icon). Branding/links removed from UI: GitHub + Telegram menu items + handlers removed, `open_source_path` / `tg_group` strings removed, `app_name` changed in all 3 locales, beta icons deleted. `NOTICE` file at repo root (NewBlackbox attribution + Apache-2.0, SOURCE ONLY, not in app UI).
- **Remaining branding — FIXED 2026-11-19 ~07:40 IST (+ notification 08:00 IST):** (a) `BPackageManagerService` error string "Cannot clone BlackBox app from within BlackBox" — still says BlackBox (user-facing); changed to MultiClone (verified, line 675). (b) `DaemonService` notification channel name "BlackBox Daemon Service" / channel ID `blackbox_daemon_channel` — renamed to "MultiClone Daemon Service" / `multiclone_daemon_channel` (verified). (c) `DaemonService.createNotification()` text "BlackBox Core / Core services are running" → "MultiClone / Virtual clones are running" (fixed 2026-11-19 ~08:00 IST, L2). (c) `BPackageManagerService.java:672` warning log for package names containing "blackbox"/"niunaijun"/"vspace"/"virtual" — log only, not user-facing; leave (it is a debug log, not branding).

### P20 — LICENSE KEPT IN SOURCE, NOT IN APP UI (correct)
- Apache-2.0 license text + copyright notices kept in the SOURCE (`NOTICE` file at repo root). NO license text in the app UI. This is legally required to use the open-source code and is invisible to users. Do NOT delete the license from the source.

---

## G. AUDIO ENGINE — ONE PIPELINE (pending)

### P21 — AUDIO AAR COPIED, INTEGRATION PENDING
- `app/libs/audioengine-release.aar`, 556,862 B, sha256 `fb166077…` (matches original). App `build.gradle` already has `fileTree(dir: "libs", include: ["*.jar", "*.aar"])` so it is picked up.
- **Integration (planned):** `AudioEngineHost` + ONE pipeline, `LocalSocket com.rahul.micbooster.vmic` (same protocol as v2.0.2). ALL virtualized clones get Golden Mic's boosted audio through this single pipeline (ShareChat, WhatsApp, ANY cloned app). Work-profile clones can NEVER do the virtual mic (they run outside our process — a hard Android limit, not a bug).
- **Status:** NOT yet done. Do NOT rebuild the AAR.

---

## H. HYBRID MODE — WORK PROFILE (Beta) (pending)

### P22 — WORK-PROFILE MODE NOT YET IMPLEMENTED (planned per research)
- Research plan (2026-11-19 ~07:09 IST): Island pattern — thin DPC: `ACTION_PROVISION_MANAGED_PROFILE` intent + `DeviceAdminReceiver` + profile-owner callbacks (`setProfileName`, `enableSystemApp` Play Store + GMS, `setProfileEnabled`) + clone via `installExistingPackage` + launch via `LauncherApps.startMainActivity`. 6 new classes planned (`com.prem.multiclone.workprofile`: `MultiCloneDeviceAdminReceiver` [frozen name — never rename], `WorkProfileProvisioning`, `WorkProfileManager`, `WorkProfileInstaller`, `WorkProfilePolicy`, `WorkProfileStateReceiver`) + `CloneMode` enum (VIRTUAL / WORK_PROFILE) + unified clone list with mode badge.
- **Critical:** the profile copy of MultiClone must show a minimal stub UI and NOT start Bcore / audio engine.
- **Hard limits (not bugs):** exactly ONE managed profile per user; NO virtual mic in work-profile mode; one extra copy per app; profile-owner identity frozen (package + receiver + signing cert); scary system consent screens; OEM variance; Android 16 role-holder routing.
- **Status:** NOT yet implemented. Deliver as "Work Profile (Beta)" in v2.0.3. On-device test on moto g62 5G is the only real verification (no KVM/emulator on this VM). A mode that does not work is a problem, not a "limitation" to hide — its status will be reported honestly.

---

## I. BUILD STATUS

### P23 — DEBUG BUILD — **SUCCESSFUL 2026-11-19 ~08:10 IST (6m 38s, 82 tasks)**
- **Verified APKs:** `app/build/outputs/apk/debug/MultiClone_2.0.3_universal-debug.apk` (9,772,909 B), `..._arm64-v8a-debug.apk` (9,273,292 B), `..._armeabi-v7a-debug.apk` (9,221,488 B). aapt2: package `com.prem.multiclone`, versionCode 7, versionName 2.0.3, compileSdk 35, label "MultiClone". `libblackbox.so` + `libmulticlone_audioengine.so` present (arm64 + armeabi-v7a). `TaskManagerActivity` in dex (classes4/5). `largeHeap=true` in merged manifest. `DaemonService stopWithTask=true` in merged manifest. "Golden" refs in resources = 0. This build validates: the MainActivity repair, the Task Manager (2 layouts + binding), all L1/L2/L5/L7 Bcore changes, the SDK revert to 35/34, and the VPN removal (no dangling references).
- **RELEASE BUILD — SUCCESSFUL 2026-11-19 ~03:22 IST (7m 58s, 107 tasks).** Signed LAST with the MultiClone release keystore (alias `multiclone`, cert SHA-256 `e4824bde11c6532cef31ccc86c1ed82caa4beab159a415758fa5bde7aa73b4d5` — IDENTICAL to v2.0.2, so it updates cleanly over existing installs). **Final APK:** `multiclone-v2.0.3.apk`, 4,583,722 B, sha256 `48bc334227fd966e6bc169160055e9df5989bcb41a21d7b32725116b70e14076`. Verified: aapt2 package `com.prem.multiclone` versionCode 7 versionName 2.0.3 compileSdk 35; apksigner Verifies (v1+v2+v3 true); zipalign OK; `libblackbox.so` + `libmulticlone_audioengine.so` present (arm64 + armeabi-v7a); "Golden" refs in resources = 0; vmic socket `com.rahul.micbooster.vmic` present in dex (audio pipeline in); `TaskManagerActivity` + `WorkProfileActivity` + `MultiCloneDeviceAdminReceiver` in dex/manifest; `DaemonService stopWithTask=true` + `largeHeap=true` in merged manifest. **Note:** a first release sign caught a "Golden Mic" string in my own Settings status text (`virtual_mic_waiting`) — fixed to "virtual mic not connected" and the release was rebuilt + re-signed (2m 31s) before delivery. Also: I typed the keystore alias as "multiclon" three times before using the value read from keystore-info.txt (`multiclone`) — recorded as a self-correction, no password was exposed.
- **Earlier failure (kotlin-stdlib version) — FIXED:**
- **Failure (2026-11-19 ~07:23 IST):** `:app:dataBindingMergeDependencyArtifactsDebug` — could not resolve `kotlin-stdlib-jdk7:1.8.22` / `kotlin-stdlib-jdk8:1.8.22` offline (mirror has 1.9.23 but not 1.8.22). Root cause: upstream lacks the version-pinning constraints v2.0.x had.
- **Fix applied:** full constraints block added to `app/build.gradle` (activity 1.8.0, collection 1.4.2, lifecycle 2.6.2, kotlin-stdlib 1.9.23 — all in the mirror).
- **Status:** debug build retry NOT yet run. (Note: v2.0.x built fine with material 1.12.0, so the old AGP-NPE worry does not apply; upstream catalog has material 1.12.0, AGP 8.13.2, Kotlin 1.9.23.)
- **BUILD FAILURE 2026-11-19 ~07:52 IST (my error, fixed):** the retry failed at `:app:compileDebugKotlin` — my Python line-deletion for the dead VPN code removed 3 lines too many (lines 203–235 instead of 203–232), deleting `showErrorDialog`'s header + `try {` + `MaterialDialog(this).show {`. The rest of the function body floated outside the class ("Unresolved reference: TAG", "'override' is not applicable to 'top level function'"). **Fix:** re-inserted the 3 lines (`private fun showErrorDialog(message: String) {`, `try {`, `MaterialDialog(this).show {`). Verified: braces 127/127, parens 187/187, VPN refs 0, `showErrorDialog` still called at line 76. Lesson: never delete by line-number range without verifying the boundary — use anchored text replacement instead.

---

## K. AUDIO ENGINE — ONE PIPELINE (P21) + BCORE FIXES P6/P7/P8 (applied 2026-11-19 ~08:10–08:40 IST)

### P21 — Audio engine integrated (ONE pipeline, virtual mic) — APPLIED
- **What:** the audio-engine AAR (`app/libs/audioengine-release.aar`, 556,862 B, sha256 `fb166077…` — copied, NOT rebuilt) is now wired into the hybrid so ALL virtualized clones get Golden Mic's boosted audio through ONE pipeline (LocalSocket `com.rahul.micbooster.vmic`).
- **Fix:** (a) new `AudioEngineHost` (`app/src/main/java/com/prem/multiclone/engine/AudioEngineHost.kt`) — ONE `AudioEngine` per process (with `HardwareMicSource` fallback), `start()` idempotent + fail-soft, `installHooks()` resolution only (the native hook is deliberately NOT installed — E2 unverified on-device), `onCloneStarted()` sets `currentCloneId` + `setVirtualMicEnabled(pkg, true)`, `onCloneStopped()` disables it. (b) `App.onCreate()` starts it on a background daemon thread ("multiclone-audio-start") — runs in every process (main, server, each clone's stub process); mic open + reflection never on the main thread. (c) `BlackBoxLoader.beforeApplicationOnCreate` calls `AudioEngineHost.onCloneStarted(ctx, packageName)` — fires in the clone's stub process when the clone's Application is created (the callback is registered in every process via `AppManager.doAttachBaseContext` → `addLifecycleCallback`); the host package itself is skipped. (d) Settings gets a read-only "MultiClone virtual mic" status row (`setting.xml` + `SettingFragment.initVirtualMic()`) showing Connected / Waiting for Golden Mic / Engine not started — NO "Golden" branding, the label is "MultiClone virtual mic".
- **Evidence:** debug build SUCCESS (see P23, second build) — `libmulticlone_audioengine.so` present in the APK; `AudioEngineHost` compiles against the AAR's API (verified via javap: `AudioEngine`, `HardwareMicSource`, `installHooks`, `setVirtualMicEnabled`, `currentCloneId` all present).
- **Honest limits:** virtual mic allows ONE consumer at a time (two live clone processes → the most recent holds the socket, the other falls back to hardware mic); cross-UID socket reachability (E1) unproven; only PCM16 clones are pipeline-routed; the native hook is NOT installed (E2 unverified — needs the dynamic native_setup trace on the moto g62 5G); work-profile clones can NEVER use the virtual mic (hard Android limit). On-device audio test (ShareChat/WhatsApp loudness) still awaited.

### P6 — doCreate() on the main thread (ANR root cause) — APPLIED (main process only)
- **Problem:** `BlackBoxLoader.doOnCreate()` called `BlackBoxCore.doCreate()` synchronously on the main thread in `Application.onCreate()`. doCreate blocks for seconds (starts the server process, sleeps waiting for it up to 2.5 s, then ~17 blocking Binder/ContentProvider calls) — the v2.0.0 ANR root cause.
- **Fix:** (a) `BlackBoxLoader.doOnCreate` — in the MAIN process, doCreate runs on a dedicated daemon thread ("multiclone-bcore-init") with a `CountDownLatch` + `engineReady` flag + `isReady()`/`awaitReady(timeoutMs=30s)` (returns false immediately if called on the main thread before ready — never blocks the UI). In NON-main processes (clone stub :p0, server :black) doCreate stays SYNCHRONOUS (upstream behaviour) — the clone bind path runs right after onCreate there, and making init async would race it. The process is chosen via `BlackBoxCore.get().isMainProcess` (public, safe to call early). (b) `MainActivity.initViewPager` — the user list is now fetched on a background thread after `awaitReady()`, then the ViewPager is built on the main thread (with an isFinishing/isDestroyed guard). (c) `AppsRepository.getVmInstallList` — an `awaitReady()` guard at the top (it already runs on Dispatchers.IO, so waiting is safe); shows an empty list if the engine is not ready in 30 s.
- **Reasoning (why this shape):** a blanket async doCreate would race the stub-process clone bind (BActivityThread.bindApplication needs the server up). The main process is where the user-facing ANR lives; the stub/server processes have no UI yet at init time, so synchronous init there is acceptable. This is a targeted fix, not a blanket change.
- **Evidence:** debug build SUCCESS (second build). On-device ANR behaviour still needs the owner's test.

### P7 — GMS service binds fall through to the real AMS (login freeze) — APPLIED (C1 + C1b, no spoof condition)
- **Problem:** `IActivityManagerProxy.BindServiceCommon` (`Bcore/.../fake/service/IActivityManagerProxy.java:341`) — when a clone binds a GMS service that cannot be resolved virtually (`resolveInfo == null`), the code fell through to `method.invoke(who, args)` — the REAL ActivityManagerService. The real GMS sees a host-UID caller claiming a clone package (UID/package mismatch) and the GMS client's connection stalls indefinitely (login freeze, OTP box never opens).
- **Fix:** (a) new helpers `isGmsServiceIntent()` (intent package/component is `com.google.android.gms`) and `bindFailureResult()` (returns `false`/`0`/`null` by the method's return type). (b) C1: if a GMS service intent is bound and GMS is NOT installed in the virtual user → fail fast. (c) C1b: if a GMS service intent is bound and `resolveInfo == null` (and not an open package) → fail fast. Failing fast makes the GMS client fail with a non-user-resolvable error, so the app falls back to its no-GMS path (manual OTP) instead of freezing. (d) Upstream has NO VirtualProfileStore/spoof toggle, so the fix applies WITHOUT the spoof condition (unlike v2.0.2, where it was gated on the per-clone spoof switch).
- **Evidence:** debug build SUCCESS. `GmsCore.GMS_PKG` exists in the hybrid; `BPackageManager.getPackageInfo(pkg, flags, userId)` (3-arg) exists. On-device login behaviour (Google sign-in / OTP box) still needs the owner's test — the split-APK GMS gap (P4) is still open, so GMS services that live in split APKs will now fail fast (no freeze) but still will not WORK until the split-APK install is fixed.

### P8 — GMS install: first failure + full rollback (no GMS at all) — APPLIED (best-effort, no rollback)
- **Problem:** `GmsCore.installPackages()` returned on the FIRST failed package, and `installGApps()` then called `uninstallGApps()` (full rollback) — so one optional package failing (e.g. Play Games) wiped GMS/GSF/Play Store that had installed fine, leaving the user with no GMS at all.
- **Fix:** (a) `CORE_PACKAGES = {GMS, GSF, Play Store}` + `isCorePackage()` helper. (b) `installPackages()` is now best-effort: a failed install is recorded and the loop CONTINUES; only a CORE package failure is fatal (first core error returned). Non-core failures are listed as "skipped (not fatal)". (c) After the loop, the core set is verified present in the virtual space (a core package absent on the host is skipped, so it must be checked — otherwise we would report success with no GMS). (d) `installGApps()` no longer rolls back — it just returns the installPackages result.
- **Note:** while applying this I found my first insertion landed INSIDE the existing static initializer (there were more `GOOGLE_SERVICE.add` lines after my anchor than I had seen) — that would not have compiled. I caught it by reading the file and moved the block after the static block's closing brace. Verified: braces 0, parens 0; debug build SUCCESS.
- **Evidence:** debug build SUCCESS. On-device GMS install behaviour still needs the owner's test.


### P22 — Work Profile clone mode (Beta) — APPLIED
- **What:** a second clone mode using Android's managed work profile (Island pattern) — "Work Profile (Beta)". The user picks per-clone: Virtual (runs inside our process, virtual mic WORKS) or Work Profile (real system app in a work profile, REAL Google Play Services + rock-solid login, NO virtual mic — hard Android limit).
- **Fix/implementation:**
  - `MultiCloneDeviceAdminReceiver` (`workprofile/`, FROZEN name — never rename; the profile-owner identity is package + receiver + signing cert) — `onProfileProvisioningComplete` sets the profile name ("MultiClone Work"), enables the profile, and enables Play Store + GMS + GSF system apps.
  - `WorkProfileManager` — `isSupported` (provisioning allowed), `isProvisioned`, `getProfileUserHandle` (scans `UserManager.getUserProfiles()` for a non-current profile, preferring one containing our app — there is NO public `UserManager.isManagedProfile(int)`, verified via javap on android-35), `provisioningIntent` (ACTION_PROVISION_MANAGED_PROFILE + admin component), `cloneApp` (`installExistingPackage`, API 24+), `removeClone` (HIDE via `setApplicationHidden` — there is NO public cross-profile uninstall; `DevicePolicyManager.uninstallPackage` does not exist, verified via javap), `listClones` (LauncherApps into the profile, skips system apps + our own copy), `launchClone` (`LauncherApps.startMainActivity`), `listClonableApps` (installed user apps not yet in the profile), `removeProfile` (`removeUser`, API 24+).
  - `WorkProfileActivity` — status + Set up / Add clone (dialog of clonable apps) / Launch + Hide per clone / Remove profile (confirmation). All DPM/LauncherApps calls on Dispatchers.IO (L6). Menu item "Work Profile (Beta)" in MainActivity.
  - `device_admin.xml` (force-lock + wipe-data policies) + manifest receiver (BIND_DEVICE_ADMIN, PROFILE_PROVISIONING_COMPLETE) + activity.
  - **Profile-copy stub (critical):** when MultiClone runs INSIDE the managed profile, it shows a minimal stub ("This is the work-profile copy...") and does NOT start Bcore or the audio engine — implemented in `App.attachBaseContext` (early return), `App.onCreate` (early return), and `MainActivity.onCreate` (stub TextView). Verified via `UserManager.isManagedProfile` (no-arg, public).
- **Honest limits (by design):** exactly ONE managed profile per user; one extra copy per app; NO virtual mic in work-profile mode (hard limit, not a bug); provisioning shows scary system consent screens (Android requires it); OEM variance (some devices restrict/rename the flow); `installExistingPackage`/`removeUser` need API 24+ (moto g62 5G is fine); the profile-owner identity is frozen (rename = orphan the profile); "Remove" is really "Hide" (no public cross-profile uninstall — the app's data stays until the profile is removed). On-device provisioning + clone + launch test still awaited (no emulator/KVM here).
- **Evidence:** debug build SUCCESS (see P23, third build). `MultiCloneDeviceAdminReceiver` + `WorkProfileActivity` in the APK manifest/dex.


## L. CLONE-APP LOGIC RULES L1–L12 (research: CLONE-APP-LOGIC-RESEARCH.md, 22 sources — applied 2026-11-19 ~08:00 IST)

Headline: the auto-run bug is a DESIGN CONFLICT, not a typo. BlackBox is engineered to keep its daemon alive forever (foreground + specialUse + dual-service keep-alive + doCreate retry/rescheduling). Our host added its own always-on keep-alive on top. Nothing ever asked "is a clone actually in use?" Clone Master's logic is the opposite: clones do NOT auto-launch on boot; the virtual space starts only when the user opens a clone; Parallel Space has a Task Manager to close background clones.

### L1 — Stop everything on swipe from recents — APPLIED
- **Problem:** the owner removed MultiClone from recents, was using other apps, but it still showed "MultiClone is running" and the clone kept running.
- **Fix:** (a) `DaemonService.onTaskRemoved()` (`Bcore/.../core/system/DaemonService.java`, new) — stops all clones via `BProcessManagerService.killAll()`, then `stopForeground(true)` + `stopSelf()`. `onDestroy()` is NOT guaranteed; `onTaskRemoved()` is the reliable callback. (b) `BProcessManagerService.killAll()` (new, `BProcessManagerService.java:312`) — kills every tracked clone process, clears the maps; only clone processes, never host main/server. (c) `android:stopWithTask="true"` on the DaemonService in `Bcore/src/main/AndroidManifest.xml`. No `AlarmManager` reschedule anywhere (verified: 0 hits).
- **Evidence:** grep — `onTaskRemoved` present in DaemonService; `stopWithTask` present in manifest; `killAll()` present; `AlarmManager` 0 hits in DaemonService/BlackBoxCore.
- **Note:** the delayed daemon-restart in BlackBoxCore (one-shot, server-recovery only) could theoretically re-fire if the `:black` process survives task-removal AND a pending delayed start fires — in practice Android kills the process on task removal (DualSpaceLivre logcat), so the delayed start dies with it. If it ever resurrects once, the owner stops it via the Task Manager (L5). Recorded honestly.

### L2 — Keep-alive CONDITIONAL, not always-on — APPLIED
- **Problem:** `DaemonService.onStartCommand` returned `START_STICKY` (3 places) — Android auto-restarts a sticky service after it is killed, and that restart IS the "keeps running" bug. Plus the DaemonInnerService dual-service pattern keeps it alive forever.
- **Fix:** (a) all 3 `START_STICKY` → `START_NOT_STICKY` in `DaemonService.onStartCommand` (verified: 0 `START_STICKY` left in the file). (b) Idle-stop: `BProcessManagerService.onProcessDie` — when the last clone process dies (`mProcessMap.isEmpty()`), `stopDaemonIfIdle()` stops the DaemonService (done outside `mProcessLock`, no Binder call under the lock). (c) Restart-on-launch: `BProcessManagerService.startProcessLocked` — after a clone process starts successfully, `startDaemonIfNeeded()` (re)starts the daemon if the Settings toggle allows it (new `BlackBoxCore.isDaemonEnabled()` facade, null-safe). This pairs with (b): the daemon's lifetime is exactly "while ≥1 clone process is alive", and a launch never strands a clone without its keep-alive. (d) `mDaemonEnable` default TRUE is KEPT — with L1/L2 the daemon no longer means "runs forever", it means "available when the app is in use"; it stops on task-removed/idle and never auto-restarts.
- **Evidence:** grep — `START_NOT_STICKY` ×5 in DaemonService (3 outer + 2 inner); `stopDaemonIfIdle` + `startDaemonIfNeeded` + `noClonesLeft` present in BProcessManagerService; `isDaemonEnabled()` present in BlackBoxCore. `startProcessLocked` adds the ProcessRecord to the map BEFORE `initAppProcessL` (line ~80-88), so the idle-stop cannot fire during a launch (no race).
- **Edge case (recorded):** starting a foreground service from a background context can throw `ForegroundServiceStartNotAllowedException` on Android 12+; `startDaemonIfNeeded()` catches it, so the clone still launches (just without the daemon for that launch). The normal path (user taps a clone while MainActivity is foreground) is allowed.

### L3 — No auto-start on boot — VERIFIED (already satisfied, no change)
- **Evidence:** grep `BOOT_COMPLETED` in both manifests = only the unused `RECEIVE_BOOT_COMPLETED` *permission* (`Bcore/.../AndroidManifest.xml:299`); NO receiver with a BOOT_COMPLETED intent-filter in either manifest. A permission alone starts nothing. The virtual space starts only when the user opens the app/clone. No change made.

### L4 — Home / switch-to-another-app KEEPS the clone alive — VERIFIED BY DESIGN (no change)
- **Evidence:** `onTaskRemoved()` fires ONLY when the task is removed from recents — NOT on Home, screen-off, or switching apps (RadioE45 precedent: "Home button, screen off, switching to another app — keeps playing exactly as before. Only *removing* the app stops it"). The L1 fix uses only `onTaskRemoved` (not `onDestroy` or a lifecycle callback that fires on Home), so Home backgrounding is untouched. The owner should know: Home = still in recents = may return = keeps running (correct); swipe away = done = stops (fixed). Recorded so the distinction is explicit.

### L5 — Task Manager screen (Parallel Space model) — APPLIED
- **Problem:** the owner had no way to see what was running or stop it.
- **Fix:** new `TaskManagerActivity` (`app/src/main/java/com/prem/multiclone/view/task/TaskManagerActivity.kt`, 7,741 B) + `activity_task_manager.xml` + `item_task.xml`. Lists every installed clone (all users) with label + package + Running/Not running state, a Stop button per running clone, and a "Stop all" button. Running state from `BlackBoxCore.isRunningApplication(pkg, userId)` (live activity in the virtual ActivityStack); Stop via `BlackBoxCore.stopPackage(pkg, userId)`. All IPC on `Dispatchers.IO` (lifecycleScope); refreshes on resume. Wired: menu item `task_manager` in `menu_main.xml`, handler in `MainActivity.onOptionsItemSelected`, manifest entry, strings (`task_manager`, `stop_all_clones`, `no_clones_running`, `stop`, `running`, `not_running`).
- **Evidence:** files exist; manifest/menu/MainActivity reference them (grep counts 1/2/3). Build will prove the binding/compile.

### L6 — Binder / PackageManager / ContentResolver off the main thread — VERIFIED (already satisfied, no change)
- **Evidence:** `AppsViewModel.getInstalledApps` → `launchOnUI { repo.getVmInstallList(...) }`; `ListViewModel` → `launchOnUI { repo.previewInstallList() }`; `FakeLocationViewModel.getInstallAppList` → `launchOnUI { ... }`. `BaseViewModel.launchOnUI` = `viewModelScope.launch { withContext(Dispatchers.IO) { block() } }` (`BaseViewModel.kt:10-16`). `safeLoadAppIcon` (getApplicationIcon) runs inside `getVmInstallList` (IO thread). NO `runBlocking` in the app module. `Thread.sleep(100)` in the getVmInstallList retry loop is on the IO thread, not main. No change made.

### L7 — 100-jobs-per-UID JobScheduler limit — APPLIED
- **Problem:** `BJobManagerService.mJobRecords` was an unbounded `HashMap`; every scheduled virtual job adds a record and a real host-side proxy job. All virtual apps share the host UID, so proxy jobs count against Android's 100-jobs-per-UID limit — exceeding it crashes the host repeatedly (DualSpaceLivre).
- **Fix:** `BJobManagerService.java` — `mJobRecords` changed to `LinkedHashMap` (insertion order) + `MAX_JOB_RECORDS = 64` (reserves capacity for the host's own WorkManager/jobs). `scheduleJob()` evicts the eldest record at the cap and best-effort cancels its host-side job (`JobScheduler.cancel(eldest.mJobInfo.getId())`, wrapped in try/catch). An evicted job no-ops when it fires (`AppJobServiceDispatcher` catches the null-record path).
- **Evidence:** grep — `MAX_JOB_RECORDS = 64`, `LinkedHashMap`, cap check at `scheduleJob`. `JobRecord.mJobInfo` is public (verified).

### L8 — Preserve crash-hardening fallbacks — VERIFIED (no change)
- **Evidence:** I have NOT touched `BlackBoxCore.doCreate()` retry machinery, `HookManager` per-hook isolation, or `BActivityThread` context-creation fallback chains (`createPackageContext` → `createMinimalPackageContext` → `createWrappedBaseContext`). The L1/L2 changes only add a stop path and change a restart flag; they do not strip any fallback. No change made.

### L9 — Per-clone storage via BEnvironment only — VERIFIED (see P15 correction)
- **Evidence:** storage layout is `BEnvironment`-defined (`blackbox/data/user/<userId>/<pkg>/`); APK copied as-is, native libs extracted, NOT compressed (P16); no hardcoded sandbox paths in the install path. P15 corrected: the data dir IS created at install via CreateUserExecutor. No change made.

### L10 — Audit before raising targetSdk — APPLIED (reverted the blind bump, see P18)
- **Fix:** reverted compileSdk 36→35, targetSdk 36→34, suppression 36→35 (proven v2.0.x values). A 35/36 move needs the proxy-layer audit as separate work. No further change in this round.

### L11 — Do not auto-upload crash logs — VERIFIED (null override still in place)
- **Evidence:** `BlackBoxLoader.kt:233` overrides `getLogSenderChatId()` → null; base class `ClientConfiguration.java:42`; chat ID `"-1003719573856"` = 0 hits in the tree. No change made.

### L12 — When a virtual app won't start / black-screens, investigate BActivityThread.handleBindApplication first — ADOPTED (diagnostic rule, no code change)
- **Reason:** `handleBindApplication` loads the virtual APK, creates LoadedApk/Resources/ClassLoader, builds the package Context (layered fallbacks), installs providers, calls virtual `Application.onCreate()`. That is where a non-starting clone is diagnosed first. Recorded as the standing procedure for any black-screen report.


## J. STILL TO DO (in order)

1. ~~Apply fixes: largeHeap (P13), daemon default ON (P12), VPN toggle removal (P4), SDK raise attempt to 36 (P18), branding leftovers (P19).~~ DONE 2026-11-19 ~07:40 IST.
2. ~~Apply L1–L12 (auto-run fix + Task Manager + Job cap + SDK revert + P15 correction).~~ DONE 2026-11-19 ~08:05 IST.
3. ~~Retry debug build.~~ DONE 2026-11-19 ~08:10 IST — BUILD SUCCESSFUL (6m 38s). Debug APKs verified (see P23).
4. ~~Audio engine integration — ONE pipeline (P21).~~ DONE 2026-11-19 ~08:40 IST.
5. ~~Bcore fixes: C1/C1b fail-fast (P7), GMS best-effort (P8), doCreate off main thread (P6).~~ DONE 2026-11-19 ~08:40 IST. (P15 data-dir creation is DONE — verified working, no fix needed.)
6. ~~Work-profile mode (Beta) (P22).~~ DONE 2026-11-19 ~09:00 IST.
7. ~~Release build + sign + verify.~~ DONE 2026-11-19 ~03:28 IST — release APK verified (see P23).
8. Report back to parent agent with the APK path/size/sha256, verification, this PROBLEM-LIST, honest limits, work-profile status. Do NOT distribute (no Telegram, no link). (THIS REPORT)

---

## K. HONEST LIMITS (what is NOT fixed in v2.0.3)

- Split-APK GMS (P9) — needs framework-level change + device test; not in this round.
- Anti-detection killProcess hook (P10) — stub in upstream; a real hook is risky without device verification; the working provider-skip protection stays.
- Work-profile mode is Beta (P22) — on-device test is the only real verification.
- TargetSdk 36 runtime behaviour on Android 15/16 cannot be verified on this VM (no emulator) — build-clean is the test used; device test required.
- No on-device test has been run for v2.0.3 yet — all fixes are code-verified (grep + read), not device-verified. The owner tests on moto g62 5G.
- L1/L2 lifecycle (onTaskRemoved stop, START_NOT_STICKY, idle-stop/restart-on-launch) is code-verified only. The exact on-device behaviour (does the notification go away on swipe? does a clone survive a brief Home press? does the daemon restart cleanly on the next clone launch?) needs the owner's device test. The delayed-daemon-restart edge case (L1 note) is theoretical.
- The Task Manager's running state uses `isRunningApplication` (live activity in the virtual stack). A clone with only a background service and no live activity shows as "Not running". That matches the user-facing meaning of running, but it is not a process-level check.
- Split-APK GMS install (P4) is STILL NOT FIXED — GMS is a split APK and `installPackageAsUser` installs only the base APK (`splitSourceDirs` is never handled). P7 (fail-fast) means a clone that needs a split-APK GMS service now fails fast (falls back to manual OTP) instead of freezing, but the service still will not WORK until the split-APK install is fixed. That needs a framework-level change + device test; it is the biggest remaining gap.
- Work Profile mode is BETA — provisioning + clone + launch have NOT been tested on a device (no emulator/KVM here). The profile-owner identity is frozen; the provisioning flow shows system consent screens.
- The audio engine's native hook is NOT installed (E2 unverified) and cross-UID socket reachability (E1) is unproven — the on-device ShareChat/WhatsApp loudness test is the real proof, still awaited.
- No on-device test has been run for v2.0.3 at all — everything is code-verified (grep + read + 3 green builds), not device-verified. The owner tests on moto g62 5G.
