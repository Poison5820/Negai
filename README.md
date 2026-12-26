# Negai — Anime & Cinema 4K Video Player for Android

<p align="center">
  <img src="assets/ic_negai_launcher.png" alt="Negai Logo" width="128" height="128" />
</p>

<p align="center">
  <strong><a href="README.md">English</a></strong> · <a href="README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-5.1.2-FF80AB?style=flat-square" alt="Version 5.1.2" />
  <img src="https://img.shields.io/badge/package-app.negai.player-00B8D4?style=flat-square" alt="Package ID" />
  <img src="https://img.shields.io/badge/platform-Android_8.0%2B_(API_26%2B)-3DDC84?style=flat-square&logo=android" alt="Platform" />
  <img src="https://img.shields.io/badge/GPU-Vulkan_1.1_%E2%80%A2_GLES_3.1_FP16-7C4DFF?style=flat-square" alt="GPU Compute" />
  <img src="https://img.shields.io/badge/license-Proprietary_(Closed_Source)-FF4D8D?style=flat-square" alt="Proprietary License" />
</p>

<p align="center">
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="64" />
  </a>
</p>

---

## Overview

**Negai** is a modern, flagship-grade Android 4K video player engineered for anime enthusiasts and cinema purists. It combines a native **Vulkan 1.1 (`SPIR-V`)** and **OpenGL ES 3.1 (`FP16`)** compute video pipeline, **Anime4K** + **ArtCNN C4F16** + **AMD FSR 1.0** + **Qualcomm SGSR v1** + **16-bit Debanding**, **10-frame Lookahead MEMC** (**RIFE v4.22-lite** & **OpenCV DIS L5–L2 Bidirectional Optical Flow**), mobile **Adaptive Sync (`VRR / LFC`)**, natural **4K HDR10 / Dolby Vision**, zero-allocation **MIT KEMAR HRTF** spatial audio, refractive **Liquid & Frosted Glass** interfaces, **120+ world languages** for automatic track pairing, and direct **TorrServer P2P** streaming — with zero ads and zero tracking.

---

## Downloads & Installation

Install and update Negai automatically via **Obtainium** or download the APK for your device:

- **Split ARM APKs (`Community Edition`)**: [`negai-arm64-v8a.apk`](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) *(modern 64-bit devices)* · [`negai-armeabi-v7a.apk`](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) *(32-bit ARM)*
- **Supported CPU ABIs**: `arm64-v8a`, `armeabi-v7a` (16 KB memory-page aligned)
- **Minimum OS**: Android 8.0+ (API 26+; Android 10+ API 29 required for native Vulkan 1.1 zero-copy playback)
- **Automatic Updates via Obtainium**: Tap the badge above or add `https://github.com/Poison5820/Negai` in [Obtainium](https://github.com/ImranR98/Obtainium).
- **Release Notes & Privacy**: [GitHub Releases](https://github.com/Poison5820/Negai/releases) · [`PRIVACY.md`](PRIVACY.md) · [Web Privacy Policy](https://phosphene-software.github.io/negai/privacy/)

---

## What's New in Release 5.1.2

- **AI & Models Hub, Clearer Subtitles/TTS & Streamlined Player (`v5.1.2`)**: Added a dedicated «AI & Models» section with category storage bar, 1-tap starter packs, and on-demand motion smoothing weights (−8.5 MB APK, tiny ArtCNN kept built in); streamlined the landscape subtitles panel into 3 tabs (Tracks, Translate, Voiceover) with a 1-line pipeline bar, explicit voiceover language picker, 1-tap Translate & Voiceover, honest online/offline translators, and restored ±60 s delay range; grouped player controls into clean icon-only glass islands with resolution/HDR under the title, one unified Stream button for quality switching & offline downloads, dead-center outward-expanding Motion Smoothing & Upscale buttons, preserved hold menus (plus new Scale & Tools hold), a 4-tab Player Menu, crisp Light Liquid Glass contrast, and destructive action confirmations.

- **Reliability, Audio Accuracy & Faster Startup (`v5.1.1`)**: Resolved rare crashes in offline subtitle translation, voiceover, and scene analysis; hardened download cancellation, backup rules, and built-in P2P local access; restored crisp contrast in Light-theme player controls; improved mono/surround playback and speed stretching while removing overhead when effects are off; kept offline translation strictly offline; moved neural upscaler warm-up into the background; and aligned settings search across Basic and Advanced modes.

- **Upgraded Glass Optics, Richer Gradients, Mobile HUD Polish & On-Demand AI Packs (`v5.1.0`)**: Upgraded liquid-glass refraction and luminance-adaptive frosted micro-grain on Android 13+, smoother perceptual color gradients with optional cover palette cohesion, right-edge landscape glass panel, Quiet HUD mode, soft waveform edges, inline subtitle track switcher and delay bar, Basic / Advanced settings modes, and new downloadable AI packs for offline EN↔RU subtitle translation, neural speech auto-sync, compact 8-voice English TTS, and visual intro/ending fallback plus smarter thumbnails.

- **Consistent Accent Tinting, Flat Header Controls & Desktop Input (`v5.0.8`)**: Turning off accent tinting now cleanly neutralizes inactive panels while preserving active buttons and selected controls, restores Flat top-bar button backdrops, adds player keyboard shortcuts and mouse-wheel volume/seek, adds battery-temperature thermal fallback, and fixes 180° OpenGL ES video rotation.

- **Cleaner Motion Smoothing & Halo-Free Upscaling (`v5.0.7`)**: Rebuilt optical flow and neural frame interpolation for sharper silhouettes and accurate intermediate pacing, eliminated vertical/horizontal stairstepping in Qualcomm SGSR, reduced bright edge halos in AMD FSR, fixed 120 Hz Liquid Glass backdrop updates during motion smoothing and paused-resume black screens, and refined Velvet Bordeaux & Mint palette accents.

- **Refreshed Vivid-Balanced v2 Palettes & Two New Themes (`v5.0.6`)**: Brighter, sharper-contrast accents across Dark, AMOLED, and Light modes, plus **Deep Amber & Cobalt** (Free) and **Velvet Bordeaux** (Negai Premium ★), pure borderless Flat AMOLED cards, and harmonized tertiary colors.

- **Dedicated AI Model Hosting & New Russian Voice (`v5.0.5`)**: Motion smoothing, audio enhancement, and offline subtitle voiceover packs now download from dedicated hosting with SHA-256 integrity checks, mirror fallback, and a new Russian neural voice.
- **Language-Grouped P2P Tracker Packs & Cleaner Smart Skip (`v5.0.5`)**: Added selectable P2P tracker language packs (`EN / RU / JA / ZH`) with unified import right from the P2P tab, and automatic deduplication of overlapping online opening/ending markers.

- **Smoother Subtitle Voiceover & Smart Skip (`v5.0.4`)**: Subtitle voiceover now works seamlessly with auto-translated and dual subtitles, end-of-episode rewind loops are fixed, and opening/ending detection works reliably across local folders, Jellyfin/Emby/Plex, playlists, and online streams.
- **Fluid Glass, Refined HUD & Multichannel Audio (`v5.0.4`)**: Smoother frosted and liquid glass updates during motion smoothing, updated player quick-bar presets keeping motion smoothing and upscaling centered, P2P favorites marked with a heart icon, and improved multichannel audio balance.

- **Smarter Anime Scrobbling & Ready-to-Use Sign-In (`v5.0.3`)**: Browser sign-in now works out of the box for **AniList**, **MyAnimeList**, **Shikimori**, and **Trakt**, with cleaner title and season matching for anime folders and multi-part episodes.
- **Smooth P2P Bookmarks Window & Unified Modal Polish (`v5.0.3`)**: Switching between **Bookmarks** and **Streams / Cache** tabs no longer redraws the entire sheet or resets scroll position, and all modal loaders, menus, and headers share a consistent design across **Flat**, **Frosted Glass**, and **Liquid Glass** themes.
- **P2P Bookmarks, Managed Seeding & Clearer Network Settings (`v5.0.2`)**: Replaced P2P favorite stars with bookmark icons, moved the **Magnet / .torrent** button into the compact top bar, added optional P2P seeding with Wi-Fi-only guard and upload speed limit (off by default), added per-torrent cache size and status in **Streams / Cache**, and reorganized **Network & P2P** into three clear sections.
- **Browser Sign-In for Scrobbling (`v5.0.2`)**: Sign in to **AniList**, **MyAnimeList**, **Shikimori**, and **Trakt** directly from the website with automatic token setup and refresh.
- **P2P Favorites, History Resume & Built-in Engine by Default (`v5.0.1`)**: Built-in Rust P2P is now enabled out of the box (GitHub Edition), a dedicated **Favorites** list joins **Streams / Cache** in the redesigned P2P library window, P2P streams resume reliably from History, and the P2P tab and Settings Hub have been decluttered.
- **Scroll Edge Fade & Mali Motion Smoothing Fix (`v5.0.1`)**: Restored smooth edge fading on main screens across all themes and significantly improved RIFE neural motion-smoothing stability on Mali GPUs.
- **Full UI & Glass Optics Polish (`v5.0.0`)**: Smoother 60 Hz / 120 Hz list scrolling, refined Frosted & Liquid Glass blur and animations, and lower memory allocation in floating player menus.
- **Smarter GPU Auto-Recommendations (`v5.0.0`)**: More accurate automatic engine recommendations for motion smoothing and neural upscaling tailored to your GPU's FP16 hardware capabilities.
- **Built-in P2P Engine (`v4.14.7`, GitHub Edition)**: Enable in Settings or directly from the P2P tab to stream torrents inside Negai without installing an external TorrServer app, with configurable cache limits (`512 MB / 1 GB / 2 GB / 4 GB`) and one-tap clearing.
- **Offline Episode Caching & Cache Manager (`v4.14.6`)**: Download full episodes from network servers or torrents in one tap with pause/resume, configurable storage limits (`2 / 4 / 8 / 16 GB` or unlimited), a home-screen cache manager, and automatic offline playback.
- **Jellyfin, Emby & Plex Watch Sync (`v4.14.6`)**: Enable in Settings to automatically send your playback position and watched status back to your media server.
- **Progressive Swipe-Seek & Audio Waveform (`v4.14.5`)**: Choose between **Linear** and **Progressive** horizontal swipe-seek (with slide-down fine precision) in Gesture Settings, and optionally display a compact **Audio Waveform** above the seek bar for local videos.
- **Video Bookmarks with Frame Preview (`v4.14.4`)**: Save favorite scenes with a thumbnail and optional note directly from the player—saved moments appear as gold pins on the seek bar for instant jump-back.
- **Audio-Only & Screen-Off Listening (`v4.14.3`)**: Tap the headphones icon in the player to switch off video and keep listening with your screen off or while using other apps via media notification controls, with **Blackout OLED** and one-tap **Return to Video**.
- **One-Tap Night Mode Macro (`v4.14.2`)**: Toggle warm night colors, dialogue-friendly night sound, gentler subtitle brightness (`55% / 70% / 85%`), and ambient backlight off in a single tap, restoring your previous settings automatically when toggled off.
- **Up Next Preview Card (`v4.14.1`)**: Compact corner card near the end of an episode (or during ending credits) showing the next episode's thumbnail, title, and auto-play countdown (`5s / 10s / 15s / 20s`).
- **Per-Folder & Series Profiles (`v4.14.0`, `Negai Premium ★`)**: Automatically remember playback speed, color preset, upscaling, motion smoothing, audio settings, equalizer, and track delays per folder or anime series.
- **Network Libraries, Media Servers & Scrobbling (`v4.13.x`)**: Stream from **SMB v2/v3**, **WebDAV**, **FTP/FTPS**, **SFTP**, **Jellyfin**, **Emby**, and **Plex** directly in Folders, scrobble watched episodes to **Shikimori / AniList / MAL / Trakt**, and enhance audio/video with **Audio DSP+** (`NovaSR`, `LUFS`, Dialogue Clarity) and **Video Quality Suite** (`CAS`, Film Grain, De-Halo, Smart Auto-Crop).

---

## Core Engineering Pillars

### 1. Dual-Backend GPU Compute Video Engine (`Vulkan 1.1` & `OpenGL ES 3.1 FP16`)
- **Native Vulkan 1.1 (`NDK 27 / C++20 / SPIR-V`) & OpenGL ES 3.1 (`FP16`)**: Select `Auto`, `Vulkan 1.1`, or `OpenGL ES 3.1` live during playback with automatic zero-crash driver fallback. Hardware-decoded SDR, HDR10/HDR10+/HLG, and 3D frames enter Vulkan directly via zero-copy `AImageReader` / `AHardwareBuffer` (`VkSamplerYcbcrConversion`), output natively to 10-bit PQ/HLG swapchains or `ITU-R BT.2390` SDR tone mapping, and pace presentation via `VK_GOOGLE_display_timing`, while Dolby Vision and unenhanced HDR route directly to **Hardware Composer (`HWC`)**.
- **Multi-Engine Spatial Upscaling (`Auto / Anime4K v4 / ArtCNN C4F16 / AMD FSR 1.0 / Qualcomm SGSR v1`) & 16-bit Debanding**:
  - **16-bit Debanding**: Optional lightweight FP16 gradient smoother strictly after MEMC and before spatial upscaling (0 ms bypass when disabled).
  - **Anime4K (`Fast / HQ / Ultra`)**: Preserves 100% natural ink-line thickness via symmetric S-curve edge steepening, 4-tap Catmull-Rom tangent anti-aliasing, highlight clamping, and triangular dithering.
  - **ArtCNN C4F16 (`MIT`)**: Compact 2× neural anime upscaler running in FP16 on Vulkan 1.1 Compute with lazy GPU tensor allocation for crisp contour restoration.
  - **AMD FidelityFX Super Resolution 1.0 (`EASU + RCAS`) & Qualcomm SGSR v1 (`BSD-3-Clause`)**: Choose between 2-pass elliptical Lanczos2 + RCAS or ultra-fast single-pass 12-tap directional mobile upscaling for cinema, series, and 3D CGI.
  - **Asynchronous GPU Style Probe (`Auto`)**: Classifies cel-shaded animation vs live-action gradients on the GPU with zero pipeline stalls (`Auto → Anime4K / AMD FSR`).
- **10-Frame Lookahead MEMC (`RIFE v4.22-lite` & `OpenCV DIS L5–L2 Bidirectional Optical Flow`)**: Ahead-of-time decoder FIFO with exact `1s / 2s / 3s` anime cadence detection, double-buffered RIFE neural flow with 2-chunk scheduling at `>= 85 Hz`, and coarse-to-fine OpenCV DIS (`L5 → L4 → L3 → L2`, `320×180`) bidirectional strided-patch optical flow with overlap densification, brightness-guided Charbonnier variational refinement, single-pass SoftSplat, continuous bilinear synthesis, and crisp scene-cut snapping (`×2 / 60 FPS / Max Hz`), plus interactive **Split Compare** slider and **0ms instant live & paused redraws**.

### 2. Adaptive Display Sync (`VRR / LFC`), 4K HDR/DV & Transport Formats
- **Mobile Adaptive Sync (`VRR / LFC`) & Hybrid `VFR` Tracking**: Classifies your screen panel (`LTPO ARR`, `Multi-Hz Seamless VRR`, `Multi-Hz LFC`, or `Fixed 60 Hz`), locks onto peak harmonic refresh containers (such as `120 Hz` `5×` for `23.976 fps`) to eliminate `3:2 pulldown` judder and OLED mode-switch gamma flicker, and tracks hybrid anime `VFR` transitions (`23.976 ↔ 59.94 ↔ 29.97 fps`) in real time.
- **Natural YouTube-Style 4K HDR & Dolby Vision**: Hardware-accelerated 10-bit `HDR10`, `HDR10+`, `HLG`, and **Dolby Vision** (including zero-allocation Profile 7 Enhancement Layer NAL sanitization) using native `COLOR_MODE_HDR` without blinding system brightness overrides.
- **Broad Codec, Blu-ray BDAV & 3D Support**: Hardware-first `H.264`, `HEVC Main10`, `VP9`, and `AV1` (`Auto / HW+ / SW`), dedicated 192-byte **Blu-ray BDAV (`.m2ts` / `.ts`)** transport demuxer with PGS bitmap subtitles, and **3D Side-by-Side (`SBS`) / Top-and-Bottom (`TAB`)** playback.

### 3. Zero-Allocation 32-Bit Float Audio, 10-Band EQ & Spatial DSP
- **32-Bit Float Audio Pipeline & 10-Band Biquad Equalizer**: Low-latency `PCM_FLOAT` internal signal path with a single final soft-clip limiter, paired with a 10-band ISO equalizer (`31 Hz – 16 kHz`), genre presets, automatic headroom compensation, and instant session A/B bypass.
- **3D Spatial Audio (`MIT KEMAR HRTF`, `2.0 Stereo Virtualizer` & `XTC`)**: Real-time 5.1/7.1 binaural headphone convolution (`MIT Media Lab KEMAR HRTF`), dedicated 2.0 stereo headphone stage widening, and `< 220 Hz` bass-protected stereo speaker **Crosstalk Cancellation (`XTC`)** with smart **Auto** output routing.
- **Voice De-Artifact, 300% Volume Boost, Lossless Surround & Bluetooth Sync**: 4-mode zero-allocation voice restoration (`Off`, `Soft`, `Standard`, `BWE Upscale`), clipping-guarded volume amplification up to **300%**, **FFmpeg** multichannel decoding (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`), and **Bluetooth Audio Delay** compensation (`-5000 ms` to `+5000 ms`).

### 4. Multi-Engine Glass UI, Smart Playback, 120+ Languages & P2P Streaming
- **Three Optical UI Engines & Palettes**: Choose **Flat** (Material 3 Expressive), **Frosted Glass** (matte blur + micro-crystal grain), or **Liquid Glass** (physical lens refraction + `135°` specular bevel) across **Light**, warm charcoal **Dark (`#131417`)**, and true **OLED (`#000000`)** modes, paired with 4 player HUD themes (`Classic OLED`, `Glass Capsule`, `Cyber Neon`, `Pure Icons`) and elastic **Material 3 Expressive Pull-to-Refresh**.
- **Ambient Video Glow, 120 Hz Seek Preview & 3-Tier Smart Skip**: Outer-rim **2D Spatial Ambient Video Glow** on letterbox/pillarbox bars, instant touch-down **Timeline Seek Preview** (`4:3`, `16:9`, `21:9`, `9:16`), and **Smart Intro / Recap / Credits Skip** (embedded chapters + optional privacy-first text-only online timestamps + manual fallback with 4-second Undo and post-credits protection).
- **120+ ISO 639 World Languages & Smart Track Pairing**: Automatic pairing of external voiceovers (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) and styled subtitles (`.ass`, `.ssa`, `.srt`, `.vtt`) across **120+ world and regional languages**, with intelligent `Signs & Songs / Forced / Full / SDH` subtitle selection (`Off`, `Signs Only`, `Prefer Signs`, `Full`).
- **Integrated TorrServer P2P Streaming**: Stream multi-episode magnet and `.torrent` releases directly via local or LAN **TorrServer** with universal **Continue Watching**, interactive source categories, recognized `DUB` / `SUB` badges, and persistent **Track Presence & Follow-Settings Language Filters**.

### 5. Live Telemetry & Built-In 15-Stage Benchmark
- **Live `Stream HUD` Overlay**: Real-time inspection of active `Vulkan 1.1` / `GLES 3.1` compute mode, decoded vs presented output FPS, live display refresh rate (`Hz`) and `VRR / LFC` multiplier, internal shader resolution, hardware GPU pass timing (`ms`), and live network download speed + buffer duration.
- **15-Stage Hardware Video & UI Benchmark**: Continuous-motion pipeline stress testing across decoders, `Anime4K`, `AMD FSR 1.0`, `FidelityFX MEMC`, `7.1 HRTF + BWE DSP`, and `Liquid / Frosted Glass` UI arenas with bottleneck verdicts and JSON/Markdown report export.

---

## Editions (GitHub Community vs Google Play Store)

| Feature | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`) |
| :--- | :--- | :--- |
| **Distribution** | GitHub Releases & Obtainium | Google Play Store |
| **Core 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` Player** | Included | Included |
| **120+ World Languages & External Track Pairing** | Included | Included |
| **Negai Premium (`HQ/Ultra` Upscale, `60/Max Hz` MEMC, `BWE` Audio, Glass Themes & Dual Palettes)** | Unlocked out of the box | Optional one-time **Negai Premium** unlock via Google Play Billing |
| **Built-in P2P Indexer Search Catalog** | Included (configurable + custom APIs) | Omitted for Play Store policy compliance (user-configured endpoints only) |
| **Ads & User Tracking** | None | None |

---

## Roadmap (Android)

- **`v4.12.x` & `v4.13.x` (Completed — Subtitles, Color Engine, Audio DSP+, Network & Scrobbling)**:
  - Native NDK `libass` subtitle renderer (`ASS/SSA`, MKV font attachments), dual subtitles, Tap-on-Word lookup, online subtitle search, VAD auto-sync, translation + Anki vocabulary, and local ONNX TTS voiceover;
  - Real-time Color Engine (`BT.2390` HDR→SDR, Before/After Split), Video Quality Suite (`CAS`, Film Grain, De-Halo, Smart Auto-Crop), Audio DSP+ (`Dialogue Clarity`, `LUFS`, `NovaSR`), **SMB/WebDAV/FTP/SFTP**, **Jellyfin/Emby/Plex**, and **Shikimori/AniList/MAL/Trakt** scrobbling.
- **`v4.14.x` (Current — UX, Bookmarks, Audio Mode, Offline Cache & Media Sync)**:
  - **Completed (`v4.14.0`–`v4.14.7`)**: Per-Folder & Series Profiles (`Negai Premium ★`), Up Next Preview Card, One-Tap Night Mode Macro, Audio-Only Screen-Off Mode, Video Bookmarks with Frame Preview, Progressive Swipe-Seek & Audio Waveform, Offline Episode Caching & Cache Manager, Jellyfin/Emby/Plex Watch-Progress Sync, and Built-in Rust P2P Engine (GitHub Edition);
  - **Upcoming**: Android TV / Google TV edition (`LEANBACK` + D-Pad navigation), In-App File & Folder Picker (for TV and devices without system SAF picker), adaptive Tablet & Foldable layouts, keyboard/mouse/gamepad navigation, GPU thermal step-down guard, and JSON backup/restore.
- **`v5.0` (Google Play Release & Cross-GPU Polish)**:
  - Full Google Play (`com.negai.player`) release audit (Play Billing edge cases, 16 KB page alignment, Android 15/16 compliance, clean license verification);
  - First-run onboarding wizard and cross-vendor GPU verification matrix (`Adreno`, `Mali`, `Xclipse`).

---

<details>
<summary><b>Architecture Overview</b></summary>

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         Jetpack Compose UI Layer                           │
│    Flat Expressive • Frosted Glass • Liquid Glass (120+ Hz Adaptive UI)    │
│    Library • Folder Detail • P2P Filter Bar • Player HUD & Tabbed Sheets   │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
┌─────────────────────────────────────▼──────────────────────────────────────┐
│                         NegaiViewModel & Controllers                       │
│   PlaybackRuntimeState • PlayerSettings • TorrentsController • SmartSkip   │
└───────────────────┬───────────────────────────────────┬────────────────────┘
                    │                                   │
┌───────────────────▼────────────────────┐  ┌───────────▼────────────────────┐
│     Media3 / ExoPlayer + GPU/DSP       │  │   Persistence & Network Layer  │
│ • Vulkan 1.1 NDK / SPIR-V (Zero-Copy)  │  │ • DataStore + Fast Boot Cache  │
│ • OpenGL ES 3.1 FP16 / Direct HWC HDR  │  │ • Room History & Resume Store  │
│ • ArtCNN • SGSR • Anime4K • FSR • MEMC │  │ • 120+ Lang Matcher & Subtitles│
│ • BDAV .m2ts • FFmpeg • KEMAR HRTF DSP │  │ • TorrServer & DoH Client      │
└────────────────────────────────────────┘  └────────────────────────────────┘
```
</details>

---

## Licensing, Privacy & Open-Source Attributions

- **Negai Player**: Proprietary, closed-source software. Copyright © 2026 Negai Player. All Rights Reserved. This public repository serves as the official release distribution hub, issue tracker, and open-source attribution notice. See [`LICENSE`](LICENSE) and [`PRIVACY.md`](PRIVACY.md).
- **Anime4K (MIT License)**: Real-time anime line reconstruction shaders based on [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). See [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 (MIT License)**: Compact neural 2× anime upscaling architecture and weights converted from [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). See [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **AMD FidelityFX Optical Flow & Super Resolution 1.0 (MIT License)**: Scene-statistics concepts and edge-adaptive elliptical spatial upsampling (`EASU + RCAS`) adapted from the [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). See [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Coarse-to-fine Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) inverse compositional Lucas-Kanade and variational refinement adapted from [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). See [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Single-pass mobile directional spatial upscaler adapted from [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). See [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Neural frame interpolation architecture based on [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) and [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research & Zhewei Huang). Converted model weights (`negai_rife_v422_lite_fp16.bin` and legacy `negai_rife_v426_fp16.bin`) are distributed under the MIT License in [Poison5820/Negai](https://github.com/Poison5820/Negai). See [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **MIT KEMAR HRTF (MIT License)**: Binaural spatial audio impulse responses derived from the [MIT Media Lab KEMAR HRTF Dataset](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner & Keith Martin). See [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Multichannel software audio decoding via AndroidX Media3 extension compiled strictly without GPL modules. See [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Native ASS/SSA subtitle layout and typesetting renderer (`libass 0.17.5`) using an Android system font provider. See [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Unified 16 KB page-aligned neural inference runtime (`onnxruntime-android 1.23.2`) for optional downloadable TTS & future neural translation/audio packs. See [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Glyph rasterizer and outline/metric engine (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. See [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: OpenType complex-script text shaping engine (`harfbuzz 15.2.0`). See [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) & Unicode BidiBrackets**: Unicode Bidirectional Algorithm (`SheenBidi v2.9.0`) backing our in-house FriBidi-API shim, with bracket pairing table derived from Unicode `BidiBrackets.txt` (Unicode License v3). See [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Core media playback framework by Google LLC.
- **AndroidLiquidGlass (Backdrop & Capsule, Apache License 2.0)**: Real-time lens refraction and continuous superellipse geometry by [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Pure-Java SMB2/SMB3 network share client (`com.hierynomus:smbj`). See [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, MIT-style Bouncy Castle License)**: Cryptographic primitives for SMBv2/v3 NTLM/AES-GCM on Android. See [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Pure-Java FTP/FTPS client (`commons-net`). See [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: SSH2/SFTP client (`com.github.mwiede:jsch`). See [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Built-in sequential BitTorrent streaming engine in Rust (GitHub Edition only). See [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
- **rust-glass (MIT OR Apache-2.0)**: Reference optical glass shader model adapted for Android 13+. See [`licenses/LICENSE_RUST_GLASS.txt`](licenses/LICENSE_RUST_GLASS.txt).
- **Silero VAD v5 (MIT License)**: Optional on-demand speech activity detection model for sharper auto-sync. See [`licenses/LICENSE_SILERO_VAD.txt`](licenses/LICENSE_SILERO_VAD.txt).
- **KittenTTS v0.8 Nano (Apache License 2.0)**: Optional compact 8-voice English neural subtitle voiceover pack. See [`licenses/LICENSE_KITTENTTS.txt`](licenses/LICENSE_KITTENTTS.txt).
- **OPUS-MT EN↔RU (Apache-2.0 / CC-BY-4.0)**: Optional on-demand local subtitle translation packs. See [`licenses/LICENSE_OPUS_MT.txt`](licenses/LICENSE_OPUS_MT.txt).
- **MobileNetV4-Conv-Small (Apache License 2.0)**: Optional visual feature model for Smart Skip fallback and thumbnail selection. See [`licenses/LICENSE_MOBILENETV4.txt`](licenses/LICENSE_MOBILENETV4.txt).
- **Kokoro-82M v1.0 INT8 (Apache License 2.0)**: Optional studio-grade 5-voice English neural subtitle voiceover pack. See [`licenses/LICENSE_KOKORO.txt`](licenses/LICENSE_KOKORO.txt).
- **Utrobin VITS RU (Apache License 2.0)**: Optional Russian neural subtitle voiceover pack. See [`licenses/LICENSE_UTROBIN_VITS.txt`](licenses/LICENSE_UTROBIN_VITS.txt).
- **NovaSR (Apache License 2.0)**: Optional lightweight neural high-frequency audio restoration model. See [`licenses/LICENSE_NOVASR.txt`](licenses/LICENSE_NOVASR.txt).
