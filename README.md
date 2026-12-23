# Hi, I'm Saabith Jiffry

Software builder focused on practical classroom, live-streaming, and cross-device tools for Windows, Android, and the browser.

---

## Featured Project: PresenterSync

[![Website Portal](https://img.shields.io/badge/Portal-saabithjiffry.github.io-10B981?style=for-the-badge)](https://saabithjiffry.github.io)
[![Latest Release](https://img.shields.io/github/v/release/SaabithJiffry/PresenterSync?style=for-the-badge&color=0EA5E9)](https://github.com/SaabithJiffry/PresenterSync/releases/latest)
[![Source Repo](https://img.shields.io/badge/GitHub-PresenterSync-111827?style=for-the-badge)](https://github.com/SaabithJiffry/PresenterSync)

**PresenterSync (v10.6.1)** bridges **OBS Studio**, **Zoom / Microsoft Teams / Google Meet**, **Microsoft PowerPoint**, **Windows Remotes**, **65"+ Android Smart Boards**, **Android Phones**, and a **Zero-Install Browser Web Remote** (iOS, iPadOS, macOS, Linux, Chromebook) into one synchronized presenter workflow:

* **Dual-Deck Synchronized Slide Control & Scenarios A–F Playbooks:** Advance two side-by-side presentations simultaneously (generic editable labels defaulting to `Deck A` / `Deck B` with a 1-click `English / Sinhala` preset) via independent multi-instance `POWERPNT.EXE /x` COM (`AccessibleObjectFromWindow`), targeted browser/PDF control, bidirectional LAN/WAN `slide_sync` with 3-layer echo-loop shielding, crisp Dark/Light Live Operator Console drift controls (`Link/Unlink`, `±1` nudges, `Goto All`, `Resync B->A`, opt-in `B` blackout), conditional Web Remote & Android Podium strips, a 5s Animation Diagnostic, NDI-over-Gigabit LAN guidance, and built-in step-by-step Scenarios A–F Help playbooks across all 4 apps.
* **Adaptive 5-Layer Host HUD, Pre-Flight Check, Stage Timer & Smart Watchdogs:** CoreAudio VU meter, dedicated Layer 2 Zoom Chat + Zoom Rec (independent sub-toggles), Layer 3 OBS Rec + Virtual Camera, Layer 4 Studio Mode + opt-in **OBS Freeze Filter (`[FRZ]`, flush 168px Text / 2-row 80px vector Snowflake Icon-Only)** + Active Program Scene marquee, and Layer 5 OBS Stream Health + 1s live Bitrate popover; 1-click **6-Gate Pre-Flight Readiness Check** with inline fixes; drift-free **Synced Stage Countdown Timer** & 1-click **Mark Edit Point / OBS Auto-Chapters**; **Sustained Audio Clipping (0 dBFS)**, **Recording Still Paused / Not Recording** safety reminders, and isolated 3s **Test Alert Sandbox**; universal live **Exclude HUDs & Windows from Screen Capture** (`WDA_EXCLUDEFROMCAPTURE` / Android `FLAG_SECURE`); dual-slot PiP **Frozen Source, Corrupted Feed & Dual-Metric Dead-Mic / Voice-While-Muted** alerts; unified all-pill 4-gesture selector; Control Center **Quick Search** with zero-artifact first-open rendering; and harmonized **Grouped Mic + Freeze + Scene HUD stacks** on Android (with 1-tap **Quick Settings HUD Tile**) & lean Windows Remote.
* **Cross-Network QR Linking, E2EE WAN Relay Sync, Portable JSON & Browser Float HUD:** Compact QR payloads encode LAN & `PSGCM2` AES-256-GCM WAN Relay metadata (zero embedded secrets) with CameraX tap-to-focus/pinch-zoom/torch scanning, Gallery QR import & PNG save across Android & Windows, **ephemeral P-256 ECDH WAN credential bootstrap**, zero-secret portable **JSON Preferences Export/Import** (`schemaVersion: 1`), passive **Podium Device Battery & Network Roster**, single-use `128-bit`-nonce Android-to-Windows local handoff (`Pair via Android Phone`), zero-overflow responsive Browser Web Remote (`360px`–Desktop) + 3-tier **Desktop Floating Pop-Out HUD**, and DPI-safe scrollable Win32 dialogs.
* **Protocol v2, RBAC, Zero-Trust Security & Interactive Help:** 3-tier Role-Based Access Control (`Tally-Only`, `Presenter`, `Director`) with policy-gated Direct OBS `:4455` fallback, strict device-to-token binding, fail-closed relay authorization & revocation credential wipe, capture-excluded Kiosk PIN lock, Windows DPAPI & Android Keystore secret storage, Classroom UDP auto-discovery (`:4457`), QPC-bounded Zoom UIA scans, Live Operator Console, 2×1 Android Home Widget, searchable Interactive Help & Quick Pair wizard, and 43 1-click **Capture Keystroke** shortcut fields.
* **Session Timeline, Classroom Reset & Interactive Dual-Channel Verified Updates:** Bounded 2,000-event timeline exporting Video Editor CSV chapters, Markdown summaries, and YouTube timestamps, 1-click Classroom Session Reset, plus always-interactive **Stable Release & Nightly Build Selector** fail-closed SHA-256 updaters across Windows & Android.

---

## Tech Stack
`AutoHotkey v2` · `Win32 GDI+ / UIA / WinINet` · `Kotlin` · `Jetpack Compose` · `HTML5 / ES6 Web Remote` · `OkHttp WebSockets` · `OBS WebSocket v5` · `Python E2E`
