<div align="center">
  <img src="assets/images/icon.png" alt="Locksy Logo" width="128" height="128">
  
  # 🔒 Locksy
  
  ### Privacy-First Tab Protection & Focus Shield for All Major Browsers
  
  [![Chrome Web Store](https://img.shields.io/badge/Chrome-Web%20Store-blue?style=for-the-badge&logo=google-chrome)](https://chromewebstore.google.com/detail/kiediieibclgkcnkkmjlhmdainpoidim)
  [![Edge Add-ons](https://img.shields.io/badge/Edge-Add--ons-0078D7?style=for-the-badge&logo=microsoft-edge)](https://microsoftedge.microsoft.com/addons/detail/igobelagfjckjogmmmgcngpdcccnohmn)
  [![Firefox Add-ons](https://img.shields.io/badge/Firefox-Add--ons-FF7139?style=for-the-badge&logo=firefox-browser)](https://addons.mozilla.org/en-US/firefox/addon/locksy/)
  [![YouTube Demo](https://img.shields.io/badge/YouTube-Video%20Demo-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=mZxIBLo9ezY)
  [![Version](https://img.shields.io/badge/version-3.8.0-green?style=for-the-badge)](docs/CHANGELOG.md)
  [![License](https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge)](LICENSE)
  [![Security](https://img.shields.io/badge/Security-PBKDF2%20(600k)-critical?style=for-the-badge)](https://github.com/vansh-121/Locksy)

**A modern browser extension that provides robust tab privacy, automated lock timers, and screen-share protection.**

**Compatible with:** • Chrome • Edge • Firefox (Desktop & Android) • Brave • Opera • Comet • Vivaldi and all Chromium-based browsers

[Features](#-features) • [Free vs. Pro](#-free-tier-vs-locksy-pro) • [Video Demo](https://www.youtube.com/watch?v=mZxIBLo9ezY) • [Recent Improvements](#-recent-improvements) • [Installation](#-installation) • [Security](#-security-notes) • [Privacy](docs/PRIVACY.md) • [Changelog](docs/CHANGELOG.md) • [Support](#-help--support)

> [!NOTE]
> This repository hosts the **public documentation, assets, changelogs, and issue tracker** for the Locksy browser extension. The extension itself runs entirely client-side on your local device and can be audited locally by inspecting the installed package files. Premium automation and convenience features are available via the upgraded Pro version.

## 💎 Free Tier vs. Locksy Pro

Locksy is free to use for core locking features. Upgrading to Locksy Pro (a **one-time lifetime purchase** with zero subscriptions) removes free tier restrictions and unlocks advanced browser automation and privacy features.

| Feature / Control                        | 🆓 Locksy Free (Core Features)       | 👑 Locksy Pro (Premium Upgrade)                            |
| :--------------------------------------- | :----------------------------------- | :--------------------------------------------------------- |
| **Domain-Based Auto-Locks**              | Max 3 Domains                        | **✅ Unlimited**                                           |
| **URL Path & Sub-Page Locking**          | Max 3 Rules Included                 | **✅ Unlimited Rules & Sub-Pages**                         |
| **Screen Share Shield**                  | Manual Toggle & Shortcut             | **✅ Auto-Arm on Shares/Calls, Title & Favicon Masking**   |
| **Device Manager**                       | 1 Active Device                      | **✅ Up to 5 Devices**         |
| **Biometric Unlocks (Fingerprint/Face)** | Max 5 per Day                        | **✅ Unlimited**                                           |
| **"Lock All Tabs" Action**               | Max 3 lifetime uses                  | **✅ Unlimited**                                           |
| **Intruder Photo Webcam Capture**        | Max 3 Photos stored                  | **✅ Up to 50 Photos**                                     |
| **Unlock All Tabs**                      | ❌ Not Available                     | **✅ 1-Click Unlock All**                                  |
| **Startup Session Lock**                 | ❌ Not Available                     | **✅ Lock Restored Tabs on Open**                          |
| **Stealth Mode**                         | ❌ Not Available                     | **✅ Hide all visual traces**                              |
| **Custom Lock Messages**                 | ❌ Not Available                     | **✅ Custom Lock Screen Text**                             |
| **Weekly Privacy Reports**               | ❌ Not Available                     | **✅ Metric Insights & Scores**                            |
| **Auto-Lock Timers**                     | Preset intervals only                | **✅ Custom timer values**                                 |
| **Scheduled Locking**                    | ❌ Not Available                     | **✅ Custom times/days lock**                              |
| **Privacy Blur Shield**                  | Basic Auto-Masking & Focus-Loss Blur | **✅ Full Manager UI (Custom Levels, Categories & Rules)** |
| **Smart Sessions & Re-Auth**             | 10 Min Default Window                | **✅ Custom Re-Auth Window (1–60 Min, Strict Mode)**       |
| **License Type**                         | Free Tier                            | **Lifetime Access License**                                |

---

## 🛡️ Trust & Privacy Badges

[![No Telemetry](https://img.shields.io/badge/🚫-No%20Telemetry-critical?style=flat-square)](docs/PRIVACY.md)
[![Offline-First](https://img.shields.io/badge/📡-Offline--First-blue?style=flat-square)](docs/SECURITY.md)
[![No Data Collection](https://img.shields.io/badge/🔒-No%20Data%20Collection-green?style=flat-square)](docs/PRIVACY.md)

**Privacy-First & Battle-Tested**: Verify our 100% offline-first operations! See [Security Notes](#-security-notes)

</div>

---

## ✨ Features in Action

<div align="center">

**See Locksy in action!** Watch how each feature works with these live demonstrations or watch our complete video walkthrough:

[![Watch Locksy Demo Video](https://img.youtube.com/vi/mZxIBLo9ezY/maxresdefault.jpg)](https://www.youtube.com/watch?v=mZxIBLo9ezY)

🎥 **[Watch the Complete Locksy Video Demo & Tutorial on YouTube](https://www.youtube.com/watch?v=mZxIBLo9ezY)**

</div>

### 🔐 Getting Started

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/videos/Part1.gif" alt="Setting Master Password" width="100%">
      <br>
      <b>1️⃣ Setting Master Password</b>
      <br>
      Create your secure master password with real-time strength indicator
    </td>
    <td align="center" width="50%">
      <img src="assets/videos/Part2.gif" alt="Locking Current Tab" width="100%">
      <br>
      <b>2️⃣ Locking Current Tab</b>
      <br>
      One-click tab protection with instant lock overlay
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/videos/Part3.gif" alt="Tab Locked" width="100%">
      <br>
      <b>3️⃣ Tab Locked</b>
      <br>
      Password-protected overlay secures your sensitive content
    </td>
    <td align="center" width="50%">
      <img src="assets/videos/Part4.gif" alt="Smart Authentication Protection" width="100%">
      <br>
      <b>4️⃣ Smart Authentication Protection</b>
      <br>
      Current password required to change settings - no bypass!
    </td>
  </tr>
</table>

### 🛡️ Advanced Features

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/videos/Part5.gif" alt="Domain Locking" width="100%">
      <br>
      <b>5️⃣ Domain & Subdomain Locking</b>
      <br>
      Lock entire domains with wildcard support for automatic protection
    </td>
    <td align="center" width="50%">
      <img src="assets/videos/Part6.gif" alt="Keyboard Shortcuts" width="100%">
      <br>
      <b>6️⃣ Keyboard Shortcuts</b>
      <br>
      Pre-defined shortcuts for power users - fully customizable
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/videos/Part7.gif" alt="Incognito Mode" width="100%">
      <br>
      <b>7️⃣ Incognito/InPrivate Mode</b>
      <br>
      Enable Locksy in private browsing for complete privacy protection
    </td>
    <td align="center" width="50%">
      <img src="assets/videos/Part8.gif" alt="Auto Lock Feature" width="100%">
      <br>
      <b>8️⃣ Auto Lock Timer</b>
      <br>
      Automatic tab locking after inactivity with smart detection
    </td>
  </tr>
</table>

### ⏱️ Automation Features

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/videos/Part9.gif" alt="Scheduled Lock" width="100%">
      <br>
      <b>9️⃣ Scheduled Lock Feature</b>
      <br>
      Time-based automatic locking with day selection and custom schedules
    </td>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/Intruder_detection.jpeg" alt="Intruder Detection" width="100%">
      <br>
      <b>🔟 Intruder Detection</b>
      <br>
      Capture local-only photos after repeated wrong password attempts
    </td>
  </tr>
</table>

---

## 📸 Screenshots

<div align="center">

### 🎯 Main Interface & Features

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/1.png" alt="Locksy Main Features" width="100%">
      <br>
      <b>Securely Lock & Manage Your Browser Tabs</b>
      <br>
      Lock individual tabs or windows with one-click privacy protection
    </td>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/2.png" alt="Security Features" width="100%">
      <br>
      <b>Your Passwords, Your Control</b>
      <br>
      No data collection, SHA-256 encryption, offline-only operation
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/3.png" alt="Locksy Branding" width="100%">
      <br>
      <b>Privacy-First Tab Protection</b>
      <br>
      Local-first tab protection for your sensitive browser tabs
    </td>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/Final.png" alt="Locked Tab" width="100%">
      <br>
      <b>Tab Secured - Password Protected</b>
      <br>
      Enter password to unlock and access your protected content
    </td>
  </tr>
</table

### 🚀 Quick Setup Guide

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/Step 1.png" alt="Setup Step 1" width="100%">
      <br>
      <b>Step 1: Set Master Password</b>
      <br>
      Create a strong password with real-time strength indicator
    </td>
    <td align="center" width="50%">
      <img src="assets/images/screenshots/Step 3.png" alt="Setup Step 3" width="100%">
      <br>
      <b>Step 2: Start Locking Tabs</b>
      <br>
      One-click tab protection or use keyboard shortcuts
    </td>
  </tr>
</table>

</div>

---

## 🆕 Recent Improvements

**📌 About Version Numbering**: Locksy follows semantic versioning. Each major version brings significant new capabilities. [See full version history →](docs/CHANGELOG.md)

### Version 3.8.0 - Subdomain Picker, Unlock All Shortcut & Team Plans (December 18, 2026) ✨

- **🌐 Subdomain Picker & Wildcard Exclusions**: Lock multi-service platforms like `*.google.com` while unchecking specific subdomains to leave open, or choose **Lock only checked** mode. Includes a built-in catalogue of popular subdomains plus open tabs, and stays synced across normal and incognito windows.
- **⌨️ Unlock All Tabs Shortcut (`Alt+Shift+6`, Pro)**: Press `Alt+Shift+6` to jump straight to unlocking all tabs with your password or Touch ID / Face ID / Windows Hello. Biometric prompts resume cleanly even when the popup closes and reopens mid-scan.
- **🏢 Team, Business & Enterprise Plans**: New multi-device lifetime plans — **Pro (5 devices, $4.99)**, **Team (15 devices, $12.99)**, **Business (50 devices, $29.99)**, and **Enterprise (50+ / custom)** — with clickable plan cards, live plan badges, and safer license switching.
- **🛡️ Privacy Blur, Auto-Lock & Security Fixes**: Tighter phone/card/OTP detection with fewer false positives, Auto-Lock activity tracking inside visible iframes, persisted rate-limiting across service-worker restarts, CSP & dark-mode fixes, and safer camera track cleanup in Intruder Detection.

### Version 3.7.5 - Christmas Theme, UI Redesign & Bundled Fonts (December 2, 2026) ✨

- **🎄 New Christmas Theme (Pro)**: Festive red lock screen with falling snow, jingle bells, a Christmas tree, and Santa behind snow-white cards with pine-green buttons.
- **🎨 Unified Design System**: Refreshed lock screen, popup, and management pages with DM Sans headings, Inter body text, pill-shaped buttons, and crisp line icons across all 7 themes.
- **🔒 100% Offline Bundled Fonts**: Fonts are bundled locally inside the extension with zero external Google Fonts requests.
- **👁️ Stealth Icon & Update Polish**: Improved Stealth Mode error icon visibility in light mode and added automatic changelog opening on extension updates.

### Version 3.7.0 - Introducing Locksy Themes & Color Palettes (November 9, 2026) 🎨

#### 🔥 What's New

- **🎨 Introducing Locksy Themes**: Personalize your tab protection with 6 handcrafted, distraction-free color palettes tailored for every lighting condition and workflow aesthetic.
- **☀️ Classic Light & Dark (Free)**: Choose between our iconic purple-blue gradient in **Classic Light** or the OLED-friendly midnight navy-indigo in **Dark Mode** to reduce eye strain.
- **👑 Premium Pro Palettes**:
  - **🌊 Ocean**: Deep aquatic marine blues with electric cyan accents.
  - **🌲 Forest**: Calming emerald and evergreen nature tones with soothing sage highlights.
  - **🔥 Ember**: Cozy dark roast charcoal, warm sunset amber, and rich copper accents.
  - **🌸 Rose**: Modern blush cream, soft dusty rose, and rich berry tones.
- **⚡ Zero-Flicker Pre-Rendering**: Synchronous background caching and head-script injection ensure themes apply instantly before first paint across the popup, lock screens, Domain Manager, and Privacy Report with zero visual flash.

---

### Version 3.6.5 - Window Scope Control ("This Window" vs "All Windows") (October 20, 2026) 🪟

#### 🔥 What's New

- **🪟 Window Scope Control (User-Requested)**: Take full control over your tab locking scope. Toggle between **This Window** (active workspace only) and **All Windows** (every open browser window) with an intuitive segmented selector.
- **🖥️ Active Window Isolation**: Lock or unlock all tabs in the active window without interfering with secondary windows, research setups, or background monitors.
- **🌐 Complete Multi-Window Lockdown**: Safeguard your entire browsing session across all windows with a single click or keyboard shortcut.
- **💾 Persistent Scope Memory**: Locksy automatically remembers your selected action scope across browser restarts.
- **⚡ Unified Unlock & Shortcut Support**: Integrates seamlessly with `Lock All Tabs` (`Alt+Shift+8`) and Pro `Unlock All Tabs`.

---

### Version 3.6.0 - Screen Share Shield & Licensing Hardening (October 5, 2026) 🎥

#### 🔥 What's New

- **🎥 Screen Share Shield**: Automatically covers sensitive tabs (domain-locked pages, banking, webmail, password managers) with an opaque shield the moment you start sharing your screen on Google Meet, Zoom, Teams, Webex, Slack, Discord, or Loom.
- **🎯 Smart Presentation Detection**: Distinguishes between whole-screen shares and single-tab shares — sharing one tab leaves the rest unblocked.
- **🏷️ Tab Strip Title & Favicon Masking**: Prevents title leaks in the top browser bar (e.g. masks banking headers) and swaps favicons with neutral placeholders during shares.
- **👁️ Click to Reveal & Switch to Re-Hide**: Need to access a shielded tab during a meeting? Click once to peek; switching away immediately re-arms the shield.
- **🛡️ Rock-Solid Pro Licensing & Device Safety**: Time-gated strike corroboration (1-hour window) and concurrency mutex locks prevent paying users from ever losing Pro access due to transient network hiccups or service worker restarts.
- **🔇 Silent Presentations**: Locksy notification toasts are suppressed while presenting to prevent private alerts from popping up on top of screen shares.
- **⌨️ Presentation Shortcut**: Dedicated shortcut command to arm/disarm the shield on demand.

---

### Version 3.5.5 - URL Path & Sub-Page Locking & Split Incognito Protection (September 23, 2026) 🔗

#### 🔥 What's New

- **🔗 URL Path & Sub-Page Locking**: Lock specific parts of a website (e.g. `notion.so/work/*` or `github.com/*/settings`) while keeping the rest of the site open.
- **🕵️ Isolated Incognito Mode**: Private browsing operates with dedicated split-mode session storage, wiping private lock states instantly when the last incognito window closes.

---

### Version 3.5.0 - Multi-Device Manager (September 16, 2026) 🖥️

#### 🔥 What's New

- **🖥️ Multi-Device Slot Manager (PRO)**: View all 5 active device slots directly inside the popup. Easily deactivate unused machines on-demand to free up slots without contacting support.
- **🔄 Auto-Recovering Licensing**: Upstream validation verifies device slots with automatic offline grace periods.

---

### Version 3.4.0 - Official Firefox for Android & Responsive Layouts (August 27, 2026)

- **📱 Official Firefox for Android Support**: Engineered full compatibility with mobile Firefox (`geckoView`), enabling powerful tab locking and privacy shields on smartphones and tablets.
- **🌐 Cross-Platform Capability Layer**: Integrated an intelligent API normalization shim bridging unsupported mobile WebExtension namespaces, preventing background service worker crashes on Android.
- **📐 Fully Responsive Mobile Layouts**: Comprehensively overhauled all 9 extension views (Popup, Lock Screen, Domain Manager, Intruder Log, Settings, Privacy Report, etc.) to gracefully scale down to 360px+ small screens.
- **👆 Touch-Optimized UI & Sticky Navigation**: Interactive buttons and controls enlarged to meet accessibility touch targets ($\ge 44\text{px}$), accompanied by sticky tab bars and full-screen modal overlays for seamless single-hand mobile operation.
- **🎯 Mobile Button Integrity & Flex Layout Fixes**: Resolved layout distortion where circular buttons collapsed on compact viewports, and fixed text clipping issues where the "All Tabs" button label truncated to `"All ..."` in Firefox flexbox containers.
- **🛡️ Biometric Fallback Arbitration**: Upgraded WebAuthn failure handling to smoothly fall back to the Master Password or PIN input screen whenever fingerprint/face authentication is cancelled or unsupported on mobile hardware.

---

### Version 3.3.0 - Master Recovery Key & Emergency Password Reset Flow (August 10, 2026) 🔑

#### 🔥 What's New

- **🔑 Emergency Master Recovery Key**: Automatically generates a 16-character secure recovery key (`LOCKSY-XXXX-XXXX-XXXX`) during master password creation or change, allowing account recovery if you forget your password.
- **📥 Key Export & Download**: Export your recovery key via one-click clipboard copy or download it directly as a formatted text file (`locksy-recovery-key.txt`) for offline vault storage.
- **❓ Interactive "Forgot Password?" Modal**: Accessible directly from the authentication modal to verify your recovery key or initiate an emergency account reset.
- **🚨 Emergency Account Reset & Data Safety**: Restore extension functionality by resetting forgotten passwords with explicit warnings and automatic local storage cleanup.
- **🎨 Dynamic Color Palette & Visual Polish**: Custom recovery screen UI with dynamic blue/violet theme, dark mode compatibility, and high-visibility status indicators.
- **🔄 Zero-Knowledge Migration**: Existing password hashes automatically migrate to generate recovery key hashes without interrupting daily usage.
- **🛡️ Smart Sessions & Sensitive Action Re-Authentication (PRO)**: Stay authenticated between popup opens for a configurable re-auth duration (Strict/0m, 2m, 5m, 10m default, or custom up to 60m). Critical security operations (unlocking tabs, removing domain locks, toggling stealth mode) require explicit password or biometric re-authentication.
- **📦 Single Icon Build Optimization**: Optimized extension package structure to bundle only the required `icon.png` in release ZIP archives (`dist/`), excluding redundant store promotional graphics and duplicate icon files.

---

### Version 3.2.1 - Domain Lock Reliability & Persistence Fixes (August 3, 2026) 🔒

#### 🔥 What's New

- **🛡️ Domain Lock Persistence After Inactivity**: Fixed an issue where domain locks could unlock after extended browser inactivity (Service Worker idle termination) by ensuring background storage state re-hydration before tab navigation evaluation.
- **🌐 Include Subdomains Toggle Preference**: The "Include subdomains" toggle in Domain Manager now persists across window opens and remains enabled after adding a domain.
- **🎯 Wildcard & Subdomain Matching Reliability**: Standardized wildcard domain matching (\*.example.com) to consistently cover apex domains and subdomains across all navigation flows.

---

### Version 3.2.0 - Startup Lock Reliability & Security Hardening (July 31, 2026) 🔒

#### 🔥 What's New

- **🚀 Startup Lock now fires every time (PRO)**: Startup Lock previously worked only some of the time. It relied on a single browser startup event that Edge's "Startup boost" suppresses entirely, kept its progress in memory that the browser discards after ~30 seconds, and skipped any tab that finished restoring late — so how many tabs got locked depended on how fast they loaded. Session detection, state persistence and tab sweeping have all been reworked, and a tab you unlock yourself during the catch-up window is no longer re-locked.
- **🧊 Browser no longer freezes on startup with biometric unlock**: With biometric as your default, reopening your browser with several locked tabs could leave it completely unresponsive, recoverable only via Task Manager — each tab raised its own Windows Hello dialog, and one raised behind an inactive window blocked everything while being impossible to reach. Prompts are now limited to the tab you're looking at, one at a time browser-wide, and a stuck prompt is cancelled automatically so the password field is always available.
- **🚫 Websites can no longer load Locksy's internal pages**: The lock screen and Intruder Log were marked as loadable by any site you visited — a leftover from an older design in which the lock screen was injected into pages as an overlay. Locksy now moves the whole tab to its own lock page and never needed that permission, so it has been removed. This closed a clickjacking surface (a site could invisibly embed the lock screen and stack fake buttons over it) and stopped sites from detecting that Locksy was installed. Your password and intruder photos were never readable by those sites — the browser blocks that regardless.
- **🖼️ Lock screen and Intruder Log refuse to run inside a frame**: Both pages now verify they own the entire tab before initialising, as a second layer in case that permission were ever reintroduced by mistake.
- **⬆️ Old password hashes upgrade themselves**: If you first set your master password on a much older Locksy version, it was still stored using single-pass SHA-256 rather than PBKDF2. It now upgrades to PBKDF2 (600,000 iterations) automatically the first time you unlock successfully. Nothing to re-enter, nothing to reset. Anyone who set or changed their password on a recent version was already on PBKDF2.

---

### Version 3.1.1 - Restart-Proof Locked Tabs (July 29, 2026) 🔧

#### 🔥 What's New

- **🔓 Fixed "No lock data found" after a browser restart**: Locked tabs restored when you reopen your browser now unlock correctly with your password. Previously these tabs could get permanently stuck on the lock screen, with no way back to the original page.
- **🔗 Restart-proof lock records**: Each lock now carries its own permanent identifier instead of relying on the browser's internal tab numbers, which are reassigned on every restart. Restored lock screens re-attach themselves automatically the moment your browser reopens.
- **🎯 Always the right tab**: Fixed a case where a reused tab number could send the wrong tab back to your page during unlock.
- **🔒 Security hardening**: Closed a path where a restored lock screen could reveal its protected page after a restart without asking for a password or biometric. Authentication is now always required.
- **🔢 Accurate badge count**: Tabs restored by your browser are recognised as locked again immediately, so the badge and Quick-Unlock panel stay in sync.

---

### Version 3.1.0 - Privacy Blur Shield & License Auto-Recovery (July 24, 2026) 🛡️

#### 🔥 What's New

- **🛡️ Privacy Blur Shield**: Automatically hide sensitive information like passwords, credit card numbers, OTPs, emails, and phone numbers on web pages, plus automatic page blurring when switching windows or leaving your device.
- **⚙️ Privacy Blur Manager**: Dedicated settings dashboard to adjust blur levels (Light to Solid), toggle specific targets, auto-blur categories (banking, webmail, password managers), and set domain rules or whitelists.
- **🔑 Seamless License Sync**: Your Pro status and custom settings stay saved permanently—even when your computer sleeps or loses Wi-Fi—and auto-sync instantly when back online.
- **⏱️ Smarter Auto-Lock & Speed**: Fixed an issue where Auto-Lock timers could trigger early. Your chosen lock duration is now strictly honored, along with smoother UI performance.

---

### Version 3.0.0 - Premium UI Redesign, Weekly Privacy Reports & Polar.sh Licensing (July 18, 2026) 💎

#### 🔥 What's New

- **🎨 Stunning UI Redesign**: Enjoy a completely redesigned, premium interface with sleek glassmorphism panels, tabbed app shell navigation, and smooth micro-animations.
- **📊 Weekly Privacy Reports (PRO)**: Gain security insights with an interactive local dashboard tracking locks, unlocks, failed intrusion attempts, and overall security score history.
- **💬 Custom Lock Messages (PRO)**: Customize your lock screen overlay text. Set your own message, instructions, or warnings.
- **🚨 Intruder Notification Alerts**: Receive instant desktop alerts and browser notifications when suspicious password failures occur on locked tabs.
- **💎 Polar.sh Integration & Monetization Limits**:
  - Secure Polar license validation and activation via Cloudflare Worker backend.
  - Free Tier limits: up to 3 domain locks, 3 intruder photos, 5 biometric unlocks per day, and 3 uses of "Lock All Tabs".
  - Pro Tier: unlimited locks/biometrics/domains, Custom Lock Messages, Startup Lock, Custom Auto-Lock Timers, Stealth Mode, and Weekly Privacy Reports.
- **⚡ Automated Build Minification**: Minify JavaScript build assets with Terser to improve extension loading performance and decrease memory footprint.

> 📖 **Looking for older releases?** See full changelog and release history for v2.x and earlier in [`docs/CHANGELOG.md`](docs/CHANGELOG.md).

---

## 🔒 Security & Verification

### 📦 Verify Our Offline-First Operations

**Concerned about what you're installing?** You should be! Since Locksy operates as a private repository, you can still verify that the extension is safe and respects your privacy by inspecting its runtime behavior:

#### 🚀 How to Verify Locksy is Safe (5-Minute Audit)

1. **Network Audit**: Open your browser's Developer Tools (`F12`), switch to the **Network** tab, and lock/unlock your tabs. You will confirm that **ZERO network requests** are sent (except for the secure Pro license key check to our Cloudflare Worker proxy if you activate Pro).
2. **Offline Test**: Fully disconnect your device from the internet. All core features — locking, unlocking, biometrics, auto-lock timers, scheduled locks, and webcam intruder logs — continue to function perfectly offline.
3. **Inspect Local Installation**: You can audit the source files directly inside your browser:
   - Go to `chrome://extensions/` (or `edge://extensions/` / `about:debugging` in Firefox).
   - Enable **Developer Mode**.
   - Find Locksy, click **Details**, and inspect the loaded background service worker and page scripts.

#### 🔐 Why We Need the `<all_urls>` Permission

The store listings warn: _"Read and change all your data on all websites"_.
Here is what that actually means:

- ✅ We need this permission to recognise when a tab navigates to a site on **your** domain-lock list, and for the optional Privacy Blur content script. We cannot know in advance which sites you will choose.
- ✅ Locking does **not** inject anything into the website — Locksy navigates the whole tab to its own internal lock page.
- ✅ We **never** read webpage content, input text, or personal credentials.
- ✅ The extension operates **100% offline** (except for the optional Pro licensing key validation check).
- ✅ Detailed security mechanics are documented in [docs/SECURITY.md](docs/SECURITY.md).

**[→ Read Full Security Analysis](docs/SECURITY.md)**

---

## 🔒 Security Architecture & Threat Model

### 🛡️ Local Password & Hash Protection

- **PBKDF2-SHA256**: Cryptographically salted key derivation using 600,000 iterations (OWASP recommendation).
- **No Plaintext Storage**: Only the salted cryptographic hash is stored on your machine.
- **Current Password Required**: Password modifications require successful verification of the existing password or recovery key.
- **Zero Cloud Transmission**: Passwords, hashes, and lock states are processed 100% locally on your machine.
- **Constant-Time Verification**: Prevents timing side-channel attacks during unlock attempts.
- **Biometric Integration via WebAuthn**: Raw biometric data never touches the extension; authentication is handled entirely by your operating system's hardware security module (TPM / Apple Secure Enclave).

### 🎯 Threat Model & Intended Use

Locksy is designed as a **privacy and distraction shield** to protect your browser workspace against common real-world exposures:

- ✅ **Shoulder-Surfing & Casual Peeking**: Prevents coworkers, family members, or bystanders from reading sensitive tabs when you step away from your desk.
- ✅ **Screen Share & Presentation Accidents**: Automatically hides confidential tabs, masks tab titles, and replaces favicons during video meetings (Meet, Zoom, Teams).
- ✅ **Short-Term Borrowed Devices**: Keeps your sensitive personal or work tabs locked behind a PIN or password when letting someone use your browser.
- ✅ **Focus & Habit Control**: Domain locks and auto-lock timers curb compulsive browsing.

#### ⚠️ Understanding Platform Boundaries (Non-Goals)
As a browser extension, Locksy operates within the WebExtension runtime sandbox. It is **not** an operating system security boundary:
- Users with physical device access who have administrative rights, access to browser DevTools inspection, or the ability to disable browser extensions can modify local extension states.
- Locksy is engineered to defend against casual snooping and accidental exposure — not hostile physical actors with full administrative access to your local computer.

For our comprehensive threat model and independent audit instructions, see [docs/SECURITY.md](docs/SECURITY.md).

---

## ✨ Features

<div align="center">

| 🔐 Security            | 🎯 Functionality      | ⚡ Performance    | 🛡️ Privacy          |
| ---------------------- | --------------------- | ----------------- | ------------------- |
| PBKDF2 (600k)          | One-Click Locking     | 70% CPU Reduction | Offline-First       |
| Brute Force Protection | Password-Only Unlock  | Lightweight       | No Tracking         |
| No Plain Text Storage  | Persistent Locks      | Instant Response  | GDPR Compliant      |
| Session Timeout        | Navigation Protection | Optimized Code    | No Data Collection  |
| Biometric (WebAuthn)   | Biometric Unlock      | Native OS Speed   | Zero Biometric Data |
| Stealth Mode           | Right-Click Menus     | Theme Toggle      | No Badge Leakage    |
| Intruder Detection     | Quick-Unlock Panel    | Real-time Panel   | Local Photos Only   |

</div>

### 🎯 Core Functionality

- **Toggle Activation**: Easy on/off switch to enable/disable the extension
- **Tab Locking**: Secure any tab with a password-protected overlay
- **Biometric Unlock**: Unlock tabs with fingerprint, Face ID, Touch ID, or Windows Hello via WebAuthn (5/day on Free Core, unlimited on Pro)
- **Domain Locking**: Lock entire domains with wildcard support (Up to 3 domains on Free Core, unlimited on Pro)
- **Password Protection**: Set a master password using PBKDF2 cryptographic hashing
- **Instant Unlock**: Quick unlock from the extension popup
- **Right-Click Context Menus**: Lock tab, domain, all tabs, or toggle stealth — without opening the popup
- **Stealth Mode (PRO)**: Hide badge counter and suppress all lock-state notifications from observers
- **Startup Lock (PRO)**: Automatically lock restored tabs on browser startup
- **Intruder Detection**: Capture a local webcam photo after repeated failed unlock attempts (Up to 3 photos on Free Core, up to 50 on Pro)
- **Keyboard Shortcuts**: Pre-configured shortcuts for power users (including `Alt+Shift+6` for Pro Unlock All Tabs)
- **Badge Counter**: See number of locked tabs at a glance (hidden automatically in Stealth Mode)
- **Incognito Mode**: Works seamlessly in private browsing windows (requires manual activation)
- **Unlock All Tabs (PRO)**: Single button to release every locked tab simultaneously
- **Locked Tabs Quick-Unlock Panel**: See all locked tabs in the popup and unlock any with one click — no password re-entry
- **Weekly Privacy Reports (PRO)**: Dashboard showing security scores, weekly metrics charts, and timeline logs
- **Custom Lock Messages (PRO)**: Display personalized messages or notes on locked tab overlays
- **Smart Sessions & Re-Auth (PRO)**: Bounded session duration with sensitive action re-authentication (unlocking tabs, removing domain locks, toggling stealth mode require re-auth)
- **Intruder Log**: Review and delete captured intruder photos from a dedicated local-only log page

### 🎨 Enhanced UI

- **Modern Design**: Clean, gradient-based interface with smooth animations
- **Manual Light/Dark Theme**: Persistent two-state theme toggle (☀️ Light / 🌙 Dark) synced across all extension pages
- **Status Indicators**: Clear visual feedback for extension state
- **Password Strength**: Real-time password strength indicator
- **Responsive Layout**: Optimized for the extension popup size
- **Smooth Animations**: Floating icons, glowing effects, and transitions
- **Collapsible Settings Panels**: Auto-Lock, Scheduled Lock, Biometric, and Stealth sections each collapse independently

### 🔒 Security Features

#### Cryptographic Security

- **PBKDF2-SHA256 Key Derivation**: Hardened local password hashing
  - 600,000 iterations (OWASP recommended baseline)
  - 256-bit derived keys with cryptographically random 128-bit salts
  - Computationally intensive derivation to resist brute-force and dictionary attacks
  - Protection against rainbow table lookups
- **Biometric Authentication (WebAuthn / FIDO2)**: Device-native unlock
  - Supports Windows Hello, Touch ID, Face ID, and all FIDO2-compatible platform authenticators
  - Zero biometric data stored by Locksy — only a public-key credential ID saved locally
  - Fully local — no server, no cloud, no data transmitted
  - Password fallback always available
  - Detailed in [docs/SECURITY.md](docs/SECURITY.md)
- **Timing Attack Protection**: Constant-time password comparison
- **Rate Limiting**: Exponential backoff with 5-minute lockout after 10 failed attempts
- **Secure Salt Generation**: Web Crypto API `crypto.getRandomValues()`

#### Privacy & Storage

- **100% Local Storage**: All settings, locked tab maps, intruder photo captures, and privacy score histories are stored securely on your local device.
- **Privacy-First Model**: Core locking, biometrics, intruder capture, and local photo logging operate completely offline. Pro licensing uses secure verification requests (no browsing data or passwords sent).
- **No Cloud Sync**: Your data never leaves your device and is not synchronized to external servers.
- **Backward Compatible**: Seamless migration from previous versions

#### Implementation Security

- **Race Condition Prevention**: Restoration flag pattern for lock consistency
- **Persistence Layer**: 6 modification points for service worker survival
- **Bypass Protection**: Security checks cannot be disabled via DevTools
- **Memory Security**: Password cleared immediately on rate limit
- **Extension State**: Only works when activated by the user
- **Tab Validation**: Cannot lock browser system pages
- **Secure Overlay**: Full-screen lock with blur effects

---

## 📥 Installation

### 🌐 From Official Stores (Recommended)

<div align="center">

#### Chrome & Chromium Browsers

**[Install from Chrome Web Store](https://chromewebstore.google.com/detail/kiediieibclgkcnkkmjlhmdainpoidim)** 🚀

Works on: Chrome • Brave • Opera • Vivaldi • and more

#### Microsoft Edge

**[Install from Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/igobelagfjckjogmmmgcngpdcccnohmn)** 🌐

#### Mozilla Firefox

**[Install from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/locksy/)** 🦊

</div>

**Installation Steps:**

1. Click the link above for your browser
2. Click **"Add to Chrome"**, **"Get"** (for Edge), or **"Add to Firefox"**
3. Confirm by clicking **"Add extension"** or **"Add"**
4. Locksy icon will appear in your toolbar! 🎉
5. Pin it for quick access (click puzzle icon → pin Locksy)

### 🕶️ Enable Incognito/Private Mode (Optional)

If you want to protect tabs in private browsing windows:

1. Go to your browser's extensions page (`chrome://extensions/` or `edge://extensions/`).
2. Locate the **Locksy** extension and click **Details**.
3. Scroll down and toggle **"Allow in Incognito"** (or **"Allow in InPrivate"**).

---

## 🚀 How to Use

### 🚀 First Time Setup

1. **Activate Extension**: Click the toggle switch to activate the extension
2. **Set Initial Password**: Enter a master password (you'll see "🔑 Set Master Password")
3. **Password Strength**: Use the real-time strength indicator to create a strong password
4. **Confirm Setup**: Click "Set Password" to save your master password

### 🔄 Changing Your Password (SECURE)

1. **Current Password Required**: You'll see "🔐 Current Password" field
2. **Enter Current**: You MUST enter your current password first
3. **Enter New**: Set your new master password (you'll see "🔄 New Password")
4. **Verification**: System verifies your current password before allowing change
5. **Security**: If current password is wrong, change is blocked for security

### 🔒 Locking Tabs

1. **Password Required**: Ensure you have set a master password first
2. **Lock Current Tab**: Click "🔒 Lock Current Tab" button in the popup  
   **— or —** Right-click any page → Locksy → 🔒 Lock this tab
3. **Secure Overlay**: Tab will be covered with password-protected overlay
4. **Unlock Only**: Enter correct password on the locked tab to unlock

#### ⚠️ Tabs That Cannot Be Locked

For security and technical reasons, the following types of tabs **cannot be locked**:

- 🚫 **Browser Settings Pages**: `chrome://`, `edge://`, `about:` pages (Firefox internal pages)
- 🚫 **Extension Pages**: Chrome Web Store, extension management pages
- 🚫 **New Tab Pages**: Empty tabs or browser new tab pages
- 🚫 **System Pages**: Browser internal pages and configurations

**Why?** Browsers restrict extensions from modifying these pages for security. When you try to lock these tabs, you'll now see a clear message explaining why it cannot be locked.

✅ **Lockable Tabs**: All regular websites (http://, https://) including news sites, social media, banking, email, etc.

### 🖱️ Right-Click Context Menus

Lock without ever opening the popup — just right-click on any webpage:

| Menu Item                       | Action                                          |
| ------------------------------- | ----------------------------------------------- |
| 🔒 Lock this tab                | Locks the current tab instantly                 |
| 🌐 Lock this domain             | Adds the site's domain to your domain lock list |
| 📂 Lock all tabs in this window | Bulk-locks every compatible tab in the window   |
| 👁️ Toggle Stealth Mode          | Flips stealth on/off without opening the popup  |

- All actions perform the same password and system-page safety checks as the popup
- Context menus re-register automatically after the browser restarts

### 🕵️ Stealth Mode

Hide every visible trace of Locksy from anyone looking over your shoulder:

1. **Enable via Popup**: Open popup → scroll to "🕵️ Stealth Mode" section → toggle on
2. **Enable via Shortcut**: Bind a custom key in `chrome://extensions/shortcuts` to toggle Stealth Mode at any time
3. **Enable via Right-Click**: Right-click → Locksy → 👁️ Toggle Stealth Mode

**What stealth hides:**

- 🔕 Badge counter on the extension icon (no locked-tab count visible)
- 🔕 All browser notifications from Locksy

**What stealth does NOT affect:**

- ✅ Lock protection still fully active — tabs remain locked
- ✅ Locked pages accessible to you: triple-click the error text or press `Alt+U`
- ✅ Disabling stealth shows a brief confirmation notification

### 📸 Intruder Detection

Capture evidence of repeated failed unlock attempts without sending anything off-device:

1. **Enable via Popup**: Open popup → scroll to "📸 Intruder Detection" → toggle on
2. **Allow Camera Permission**: On first use, the browser will ask for camera access before Locksy can capture photos
3. **Trigger Condition**: Photos are captured from the 3rd wrong password attempt and later failed attempts
4. **Review Locally**: Open the Intruder Log to view or delete captured photos

**Privacy note:** Photos stay in local browser storage only. Locksy does not upload, sync, or transmit them.

### 🎨 Switching Theme (Light / Dark)

1. Click the **☀️ / 🌙 button** in the popup header to toggle between Light and Dark mode
2. Your preference is saved and applied instantly across **all** extension pages
3. On first use, the theme seeds from your OS preference, then stays as you last set it

### 🛡️ Security Features

- **No Bypass Methods**: Only correct password unlocks tabs
- **Current Password Verification**: Password changes require current password
- **Visual Security Indicators**: Clear UI showing security requirements
- **Failed Attempt Logging**: Security events tracked in console
- **Incognito Protection**: Same security level in private browsing mode

### ⌨️ Keyboard Shortcuts

Locksy includes **pre-configured keyboard shortcuts** that work out-of-the-box. **Ready to use** - No setup required!

#### 🎯 Available Shortcuts

| Shortcut      | Command                 | Description                          |
| ------------- | ----------------------- | ------------------------------------ |
| `Alt+Shift+9` | **Lock Current Tab**         | Instantly locks the active tab              |
| `Alt+Shift+0` | **Open Domain Manager**      | Opens Domain Lock Manager window            |
| `Alt+Shift+8` | **Lock All Tabs**            | Locks all tabs in current window            |
| `Alt+Shift+6` | **Unlock All Tabs (Pro)**    | Opens Unlock All password/biometric prompt  |
| Unassigned    | **Toggle Stealth Mode**      | Hides/shows lock indicators silently        |
| Unassigned    | **Toggle Screen Share Shield** | Arms/disarms shield during presentations  |

#### ✨ Features

- 🔔 Smart notifications for every action
- 🛡️ Automatic safety checks (password, activation status)
- ⚡ Instant feedback with detailed messages
- 🎯 Bulk operations (lock all tabs at once)

#### ⚙️ Customize Shortcuts (Optional)

1. **Navigate to Shortcuts Page:**
   - Chrome: `chrome://extensions/shortcuts`
   - Edge: `edge://extensions/shortcuts`
   - Brave: `brave://extensions/shortcuts`

2. **Find Locksy** in the list

3. **Click the pencil icon** next to any command and press your desired key combination

4. **Best Practices:**
   - ✅ Use `Alt+Shift+[Key]` combinations for least conflicts
   - ✅ Try alternative keys if conflicts occur (e.g., `Alt+Shift+Q`, `Alt+Shift+Z`)
   - ❌ Avoid browser shortcuts (`Ctrl+T`, `Ctrl+W`, `Ctrl+D`, etc.)
   - ❌ Don't use keys already taken by other extensions

#### 🔧 Troubleshooting

- **"Not set" or grayed out?** → Another extension is using that combo
- **Not working?** → Check if browser shortcuts override it
- **Still conflicts?** → Try alternative combinations like `Alt+Shift+Q`, `Ctrl+Shift+Period`, or `Alt+Shift+[0-9]`

See [Keyboard Shortcuts Documentation](docs/KEYBOARD_SHORTCUTS.md) for detailed usage guide.

### 🕶️ Incognito Mode

1. **Enable Permission**: Go to `chrome://extensions/` → Locksy → Details → "Allow in Incognito"
2. **Unified Password**: Same master password works for both normal and incognito tabs
3. **Seamless Experience**: Lock and unlock tabs in private windows just like regular tabs
4. **Privacy First**: No separate configuration needed - it just works!

## 🎮 User Interface

### Main Popup

- **Header**: Animated lock icon, extension title, and **Light/Dark theme toggle**
- **Status Indicator**: Shows active/inactive state with color coding
- **Toggle Switch**: Large, modern switch for activation
- **Password Input**: Secure input with strength indicator and "Forgot Password?" recovery key trigger
- **Action Buttons**: Lock Current Tab, Lock All Tabs, Unlock All Tabs, Domain Lock
- **Biometric Section**: Collapsible panel for enabling/disabling WebAuthn unlock
- **Screen Share Shield Section**: One-click presentation cover with auto-detect and discreet modes
- **Device Manager (PRO)**: Manage 5 active device slots and free seats directly from the License view
- **Auto-Lock Section**: Collapsible timer settings with scope and duration controls
- **Scheduled Lock Section**: Collapsible schedule with time inputs, day selector, and presets
- **Stealth Mode Section**: Collapsible toggle with info panel showing keyboard shortcut
- **Intruder Detection Section**: Camera-permission aware toggle with local photo count and Intruder Log access
- **Smart Sessions (PRO)**: Configurable re-authentication intervals (1–60 mins) for sensitive security operations
- **Developer Info & Sponsor**: Footer buttons for support and developer links

### Lock Overlay

- **Full Screen**: Complete tab coverage with gradient background
- **Navigation Shell**: Theme toggle and branding bar at the top of the locked page
- **Biometric Prompt**: One-tap fingerprint/face unlock (when biometric is enabled)
- **Secure Input**: Password field with focus animations
- **Intruder Capture**: Repeated wrong passwords can trigger local-only photo capture when enabled
- **Error Handling**: Shake animations for incorrect passwords
- **Success Feedback**: Smooth unlock animation

### Right-Click Menu

- **Parent Menu**: "Locksy - Tab Locker 🔐" groups all actions
- **Four Actions**: Lock tab, Lock domain, Lock all, Toggle stealth
- **Context-Aware**: Works on page, link, image, selection, and editable areas

## 🔧 Permissions

- `storage`: For saving encrypted passwords, settings, and preferences
- `tabs`: For tab management and locking
- `activeTab`: For current tab access
- `notifications`: For user feedback (suppressed in Stealth Mode)
- `webNavigation`: For monitoring navigation events
- `alarms`: For scheduled locking
- `contextMenus`: For right-click context menu actions
- `incognito` (spanning): For optional incognito mode support

---

## 💡 Tips

- ✅ Use a strong password with letters, numbers, and symbols
- ✅ The extension only works when activated via the toggle
- ⚠️ System pages (`chrome://`, `edge://`, `about:`) and Firefox internal pages cannot be locked for security reasons
- ⚠️ Extension pages and new tab pages cannot be locked due to browser restrictions
- 💡 If you see an error when locking, check if the tab is a system or extension page
- 🔒 Your password is stored securely in Chrome's local storage
- 🕶️ Enable Stealth Mode (popup, context menu, or custom shortcut) to hide lock indicators from people around you
- 🖱️ Right-click any page for quick Locksy actions — no need to open the popup
- 🌐 Domain lock: entering `youtube.com` automatically matches `www.youtube.com` too
- 🎨 Use the ☀️/🌙 button in the popup header to switch between Light and Dark mode
- 🕶️ Enable incognito mode in extension settings to protect private browsing tabs
- 🔑 Same password works across both normal and incognito windows for convenience
- ✅ All regular websites (http://, https://) can be locked successfully

## 📚 Documentation

- **[PRIVACY.md](docs/PRIVACY.md)** - Comprehensive privacy policy (GDPR/CCPA compliant)
- **[SECURITY.md](docs/SECURITY.md)** - Security verification details and audits
- **[KEYBOARD_SHORTCUTS.md](docs/KEYBOARD_SHORTCUTS.md)** - Guide to customizing Locksy keyboard hotkeys
- **[CHANGELOG.md](docs/CHANGELOG.md)** - Detailed version history with all recent updates

---

## 💬 Help & Support

Have questions, doubts, feature requests, or encountered a bug? We are here to help!

- 🎥 **Video Demo & Tutorial**: [Watch Locksy Demo on YouTube](https://www.youtube.com/watch?v=mZxIBLo9ezY) — Full overview and walkthrough of tab locking, biometrics, domain rules, and presentation protection.
- 📧 **Support Email**: [`support@locksy.dev`](mailto:support@locksy.dev) — Reach out directly for any support questions, feature requests, bug reports, or general inquiries.
- 🐛 **Public Bug Tracker**: [GitHub Issues](https://github.com/vansh-121/Locksy/issues) — File bug reports or submit feature requests publicly.
- 📢 **Community & Updates**: [WhatsApp Channel](https://whatsapp.com/channel/0029VbCs1RyD8SE0bWBHjM3f) — Join our channel for updates and announcements.

---

<div align="center">

## 🌟 Support Locksy

If you find Locksy useful, please consider:

[![Star on GitHub](https://img.shields.io/github/stars/vansh-121/Locksy?style=social)](https://github.com/vansh-121/Locksy)
[![Follow](https://img.shields.io/github/followers/vansh-121?style=social&label=Follow)](https://github.com/vansh-121)
[![Issues](https://img.shields.io/github/issues/vansh-121/Locksy?style=flat-square)](https://github.com/vansh-121/Locksy/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/vansh-121/Locksy?style=flat-square)](https://github.com/vansh-121/Locksy/pulls)

---

### 📄 License

This software and its documentation are proprietary. All rights reserved - see the [LICENSE](LICENSE) file for details.

---

### 🔒 Security is not a feature, it's a necessity.

<img src="assets/images/icon.png" alt="Locksy Logo" width="80" height="80">

**Locksy** - Your Tabs, Your Password, Your Privacy.

[Report Bug](https://github.com/vansh-121/Locksy/issues) • [Request Feature](https://github.com/vansh-121/Locksy/issues) • [Video Demo](https://www.youtube.com/watch?v=mZxIBLo9ezY) • [Email Support](mailto:support@locksy.dev) • [WhatsApp Channel](https://whatsapp.com/channel/0029VbCs1RyD8SE0bWBHjM3f) • [Privacy Policy](docs/PRIVACY.md)

---

**Made with ❤️ for Privacy & Security** | © 2026 Locksy

</div>
