<p align="center">
  <img src="assets/idroid-logo.svg" alt="iHyper" width="88" height="88">
</p>

<h1 align="center">iHyper</h1>

<p align="center">
  Run unmodified iOS natively on HyperOS &amp; Android — inside an ordinary app.<br>
  <strong>GPU-optimized for Adreno 825 · Native Dual-SIM (read-only) · Dynamic Island · Liquid Glass</strong>
</p>

<p align="center">
  <a href="https://github.com/duykhang020806/iHyper/releases/latest"><strong>Download Latest Release</strong></a> ·
  <a href="https://github.com/duykhang020806/iHyper/releases/tag/v0.11.0-p46.2">v0.11.0-p46.2</a> ·
  <a href="https://github.com/tiann/iDroid/pull/4115">Dual-SIM PR (#4115)</a> ·
  <a href="KNOWN-ISSUES.md">Known Issues</a>
</p>

---

**iHyper** is an experimental performance and integration fork of [tiann/iDroid](https://github.com/tiann/iDroid). It runs unmodified iOS natively on your phone's arm64 CPU with no flashing, no root, and no CPU emulation — replacing only the kernel (`ikernel`) and translating Metal to Vulkan on your GPU.

> **No Apple software is bundled.** The app downloads the required iOS firmware directly from Apple's servers onto your device during setup. Complying with Apple's license terms is your responsibility.

## Dynamic Island

<p align="center">
  <img src="assets/ihyper-dynamic-island.png" alt="iHyper Dynamic Island — Idle, Two activities, Three activities on Android" width="840">
</p>

<p align="center">
  <strong>Idle:</strong> collapsed Dynamic Island &nbsp;·&nbsp;
  <strong>Two activities:</strong> two simultaneous live tasks &nbsp;·&nbsp;
  <strong>Three activities:</strong> three simultaneous live tasks on Android
</p>

## Screenshots (`v0.11.0-p46.2`)

| Home Screen (Dual-SIM &amp; Dynamic Island) | Control Center (Dual-SIM, Liquid Glass &amp; Live Activities) |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/duykhang020806/iHyper/pr-evidence-stock/p46-2-home.jpg" alt="iHyper P46.2 Home Screen" width="320"> | <img src="https://raw.githubusercontent.com/duykhang020806/iHyper/pr-evidence-stock/p46-2-control-center.jpg" alt="iHyper P46.2 Control Center" width="320"> |

## What iHyper Adds

### 1. Native Read-Only Dual-SIM Cellular Signal Display
- Mirrors real Android SIM subscriptions, carrier names, signal strength (bars), and network technology into iOS over the existing multiplexed battery link (`'IDCL'`).
- Verified with two active physical SIMs (**Viettel** + **MobiFone**, LTE 4/4) in both the **Home Screen** and **Control Center** (Main, Music, Connectivity).
- Preserves stock iOS Control Center layout, scrolling, and animations.
- Verified first-run Android permission dialog flow (`Location` → `Phone` / `READ_PHONE_STATE`) without wiping guest data.
- Includes the XPC reconnect-storm fix (explicit typed `ENOTSUP` handler for `setAssertionForConnectionType:enable:completion:`): `idroid-cellular` CPU **166.0% → 0.0%**, `SpringBoard` CPU **215.0% → 8.7%–12.9%**, `kswapd0` **100.0% → 0.0%**, system idle **176% → 683%–723%** (of 800%).
- Tracked upstream in [tiann/iDroid#4115](https://github.com/tiann/iDroid/pull/4115) (`codex-review:pass`).

### 2. P46 GPU Architecture Optimizations (Adreno 825 / SM8735)
- Reduced shadow copies, shadow copy bandwidth, and redundant in-pass barriers.
- Improved pipeline creation times, memory pool reuse, and frame pacing under Liquid Glass workloads.
- Preserves full graphics quality and safe fallback paths.

### 3. Side-by-Side Experimental Install
- Uses package ID **`dev.idroid.panel.p39`**, so you can install and update iHyper alongside official `dev.idroid.panel` without overwriting it or losing your iOS data, apps, firmware, or 406 DPI configuration.

## Core Capabilities

- **Native arm64 execution** — no hypervisor, no instruction translation, fast boots after initial setup.
- **Metal on Vulkan** — hardware-accelerated rendering via [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and `metal2vulkan` with CPU fallback.
- **Full device integration** — edge-to-edge display, touch &amp; iOS gestures, volume keys, speaker audio, motion sensors, camera, location, Wi-Fi, Bluetooth, and battery reporting.
- **`.ipa` sideloading** — share an unencrypted `.ipa` to install directly onto the Home Screen.
- **Shared Android networking** — outbound Internet access through your Android connection.

## Reference Test Device

| Component | Details |
| --- | --- |
| **Device** | Redmi Turbo 4 Pro (`25053RT47C` / `onyx`) |
| **SoC / GPU** | Snapdragon 8s Gen 4 (`SM8735`) · Adreno 825 |
| **Memory** | 12 GB RAM |
| **Host OS** | Android 17 (HyperOS) |
| **Guest OS** | iOS 27.2.1 (`1218x2640@3`, 406 DPI, Dynamic Island `always`) |

## Requirements

| Requirement | Minimum |
| --- | --- |
| **CPU** | arm64 with LSE atomics |
| **Kernel** | Linux 5.13+ (5.10 on some devices) |
| **RAM** | 8 GB (12 GB recommended) |
| **Free storage** | 50 GB (less with a local IPSW) |
| **GPU** | Optional Vulkan support (Qualcomm Adreno); falls back to CPU rendering |

## Quick Start

1. Download the latest `iHyper-*.apk` and matching `.sha256` from [Releases](https://github.com/duykhang020806/iHyper/releases/latest).
2. Verify the checksum and install (side-by-side with official iDroid, or in-place over an earlier `v0.11.0-p46.x` build).
3. Complete the in-app setup guide:
   - Check device compatibility.
   - Lift Android's phantom-process limit and allow background execution.
   - Download the required iOS firmware (or select a local IPSW).
   - Prepare the firmware and boot into iOS.
4. On first launch on a phone, grant **Location** and **Phone** (`READ_PHONE_STATE`) when prompted to enable live Dual-SIM signal bars.

## Known Limitations

- **Read-only cellular:** No voice calling, emergency calling, SMS, Personal Hotspot, or mobile-data toggling. No sensitive identifiers (IMSI, ICCID, IMEI, phone numbers, or cell IDs) are read or transmitted.
- **`Settings → Cellular` excluded:** `Preferences.app` and `MobileGestalt` are intentionally untouched.
- **Not locked 120 FPS:** GPU optimizations reduce overhead and improve smoothness, but do not guarantee locked 120 FPS across every workload.
- **AHardwareBuffer zero-copy:** Remains experimental/opt-in and off by default; end-to-end IOSurface zero-copy is not claimed as complete.

## Documentation

- [Architecture overview](docs/architecture.md)
- [Dual-SIM cellular architecture](docs/cellular-architecture.md)
- [GPU rendering stack](gpu/README.md)
- [Known issues](KNOWN-ISSUES.md)

## Credits &amp; License

iHyper is built on top of [tiann/iDroid](https://github.com/tiann/iDroid) and depends on [reims-vgpu](https://github.com/steelbrain/reims-vgpu) and `metal2vulkan`. All upstream credits, copyright notices, and original author attributions belong to their respective maintainers and contributors.

Licensed under the **GNU General Public License v3.0 or later** ([LICENSE](LICENSE)).
