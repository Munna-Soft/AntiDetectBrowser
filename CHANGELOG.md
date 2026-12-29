# Changelog

All notable changes to **Autoguard Anti-Detect Browser** are documented here.  

---

## [3.3.0] - 2026-12-23 — *Event-Driven License Enforcement*

- [Added] Unified event-driven license enforcement on Windows, Linux and Android:
  clients subscribe to a per-license Supabase Realtime channel, receive immediate
  Broadcast and Postgres Changes wake-up signals, and re-run the strict tri-fold
  check (HWID + key binding, `active` status, future expiry) on every signal,
  app start, reconnect and expiry boundary.
- [Changed] Revocation, suspension, expiry or a failed recheck now instantly sets
  `is_locked`, purges the local license/session cache, cancels protected jobs and
  sessions, locks the vault, restricts desktop API routes and replaces the
  interface with the non-dismissable License gate; renewals unlock automatically.
- [Changed] Android keeps the Realtime listener in a foreground service, guards
  every screen, and closes active isolated browser processes; desktop adds a
  revisioned sidecar watch channel for sub-second UI lockout.

---

## [3.2.0] - 2026-12-22 — *Anti-Detect Hardening, Strict License Gate & Cross-Platform*

- [Added] WebGPU adapter spoofing and per-profile speech synthesis voices, plus
  `prefers-reduced-motion` support and stricter browser-engine coherence across
  all stealth surfaces.
- [Added] Cross-platform releases: Android app with the same HWID-based license
  gate and stealth surfaces, and a Linux `.deb` desktop package with the
  obfuscated engine sidecar.
- [Changed] Strict, cache-free license verification: every check queries Supabase
  immediately and unlocks only when HWID + key binding, `active` status and a
  future expiry all confirm; any failure locks the app and purges the local
  license token.
- [Changed] License wizard redesign with the "Starting AutoGuard..." boot splash,
  single-line desktop buttons (stacked on mobile) and consistent `License`
  spelling.
- [Changed] Performance and security hardening: profile-list caching and atomic
  saves, vault-safe encrypted backups, broader canvas uniqueness and
  parallel proxy testing.

---

## [3.1.0] - 2026-12-08 — *Tauri Desktop Shell*
- [Added] Rust + Tauri 2 Windows desktop shell with a React/TypeScript UI and
  light/dark/system themes, command palette, toasts and native dialogs.
- [Added] The existing Python engine ships as a frozen onedir sidecar. Tauri
  starts it on loopback with a random bearer token and proxies all API calls,
  so the webview never sees the port or token.
- [Added] New `/api/desktop/*` API reads and writes the real `profiles/*.json`
  records, preserving every fingerprint field, existing profile id, vault secret
  and session directory. The old lossy dashboard store is not used.
- [Added] Profile list/editor, proxy manager, cookie manager, warm-up/batch/CDP
  attach, engine gallery, schedules, health, vault, Gmail login, synchronizer,
  mobile profile creation, import/export/backup/restore and settings parity.
- [Added] `packaging/build_sidecar.py`, `scripts/build-windows.ps1` and
  `TAURI.md` build documentation.
- [Kept] The Python source and the old CustomTkinter build remain in the repo
  as a source fallback; the Tauri installer does not ship the Python GUI.
- [Fixed] Cache cleanup and automatic maintenance from 3.0.1 are included
  in the sidecar.

---

## [3.0.1] - 2026-12-08 — *Disk-Space Fix*
- [Fixed] Profile cache cleanup now covers every engine: Chromium (media,
  shader, shared-dictionary, component/model and crash caches) and WebKit.
  Previously only a handful of Chromium folders were removed, so browser
  sessions grew and were never reclaimed.
- [Fixed] Cleanup now runs after every launch/session (not only warm-up), is
  retried when Windows still holds a cache file open, and runs automatically
  in the background while the app is open.
- [Added] Orphaned profile session directories (no matching profile JSON) are
  reclaimed; `autoguard cleanup --all --orphans` exposes this from the CLI.

---

## [3.0.0] - 2026-09-15 - *Added Brand New Features.*
- [Added] Bulk profile creation with custom templates and settings.
- [Added] Bulk Mobile Profiles creation with custom templates and settings.
- [Added] Auto Gmail Login system in Profiles Section.
- [Added] Bulk Gmail Login system in API/Automation Section.
- [Added] Profile Synchronizer & Stimulate multiple profiles with the same settings in the API/Automation Section.
- [Added] New Fingerprint Generator with 100+ new options.
- [Fixed] License Validation system optimization with SHA256 Encryption.
- [Fixed] Create profiles Bug fixes and performance improvements.
- [Fixed] Cascading Proxy deletion system in the Proxy Manager Section.
- [Fixed] Some UI/UX improvements and major and minor bug fixes.

---

## [2.0.0] - 2026-08-17 — *UI/UX & Enterprise Polish*
- Settings dashboard with theme toggle, default engine, storage info, and data summary.
- Global command palette (⌘K) for fuzzy search and quick actions.
- Light/dark theme with localStorage persistence.
- Toast notifications replacing `alert()` popups.
- Headless attach mode for CI/automation.
- License validation system (hardware‑based).

---

## [1.75.0] - 2026-08-10 — *Health, Scheduling & Collision Detection*
- Profile health overview page with coherence, proxy status, trust grades.
- Fingerprint collision detector (shared FP across profiles).
- Backup & restore (full browser session as ZIP).
- Bulk grid actions (warm‑up, export) and tag filtering.
- Scheduled warm‑up with vertical presets (ads, ecommerce, crypto, etc.).

---

## [1.5.0] - 2026-08-03 — *Network Layer & Large‑Scale Ops*
- DNS leak checker integrated with proxy test.
- Full proxy pool management (import, health‑check, round‑robin assignment).
- Dashboard import from GoLogin/Multilogin/AdsPower.
- Auto‑adjust alignment (rewrites fingerprint to match real browser).
- Bulk profile creation (up to 10,000 profiles).
- TLS/JA3 handshake checker.

---

## [1.25.0] - 2026-07-27 — *Automation & Trust Foundation*
- CDP automation API with Playwright/Puppeteer/Selenium snippets.
- Fingerprint trust checker (grades real browser output).
- Proxy connection tester with WebRTC leak detection.
- Multi‑profile bulk editor.
- Account warm‑up engine (human‑like browsing).
- Extensions manager and cookie import/export.
- Geolocation & WebRTC alignment with proxy.

---

## [1.0.0] - 2026-07-20 (Initial Release) — *Core Foundation*
- Profile management with coherent fingerprint generation.
- Stealth script injection (webdriver, plugins, permissions).
- Playwright/Chromium launcher with proxy support.
- CustomTkInter dashboard for editing, monitoring, and bulk operations.
- CLI for full control (launch, validate, import/export).