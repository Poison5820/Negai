<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Negai — Android Video &amp; Anime Player" width="100%" />
  </picture>

  <br /><br />

  <p>
    <strong><a href="README.md">English</a></strong> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest"><img src="https://img.shields.io/badge/version-v6.0.0-C2185B?style=flat-square&amp;labelColor=16141D" alt="Version v6.0.0" /></a>
    <img src="https://img.shields.io/badge/Android-8.0%2B_(API_26%2B)-1B873F?style=flat-square&amp;labelColor=16141D" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/GPU-Vulkan_1.1_%E2%80%A2_GLES_3.1-007B8F?style=flat-square&amp;labelColor=16141D" alt="Vulkan 1.1 and GLES 3.1" />
    <img src="https://img.shields.io/badge/ELF-16_KB_Page_Size-5E35B1?style=flat-square&amp;labelColor=16141D" alt="16 KB Page Size" />
    <img src="https://img.shields.io/badge/Privacy-Zero_Ads_%E2%80%A2_Zero_Tracking-0E7A4E?style=flat-square&amp;labelColor=16141D" alt="Zero Ads and Zero Tracking" />
  </p>

  <p>
    <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai"><img src="assets/badge_obtainium.png" alt="Get it on Obtainium" width="160" height="48" /></a>&#160;&#160;<a href="https://github.com/Poison5820/Negai/releases/latest"><img src="assets/badge_download_en.svg" alt="Download APK from GitHub Releases" width="160" height="48" /></a>
  </p>

  <p>
    <strong>Negai</strong> by <strong>Phosphene Software</strong> is a hardware-accelerated 4K Android video player built for anime enthusiasts and cinema purists — uniting native <strong>Vulkan 1.1 SPIR-V</strong> &amp; <strong>OpenGL ES 3.1 FP16</strong> compute upscaling, lookahead <strong>MEMC</strong>, natural <strong>4K HDR10 / Dolby Vision</strong>, acoustically calibrated <strong>32-bit float Audio+</strong>, on-device <strong>AI packs</strong>, and <strong>Direct P2P / NAS</strong> streaming with zero ads and zero tracking.
  </p>
</div>

---

## Visual Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/player-hud-en.png" alt="Negai Liquid Glass Player HUD with MEMC and Subtitles" width="100%" /><br />
      <sub><strong>Liquid Glass Player HUD</strong> — Live MEMC (<code>A · ×2</code>), <code>18 dp</code> perceptual audio waveform, grouped glass islands &amp; crisp bright-scene contrast</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/player-drawer-eq-en.png" alt="Negai Landscape Player Drawer with 10-Band Equalizer" width="100%" /><br />
      <sub><strong>Right-Edge Landscape Drawer</strong> — Acoustically calibrated 10-band EQ &amp; playback controls while live video stays unobstructed</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="assets/screenshots/library-amoled-en.png" alt="Negai Library in AMOLED Mode" width="100%" /><br />
      <sub><strong>AMOLED Library</strong> — Unified squircles, <code>3 dp</code> progress bars &amp; tabular numerals</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/screenshots/library-frosted-en.png" alt="Negai Library in Frosted Acrylic Glass Mode" width="100%" /><br />
      <sub><strong>Frosted Acrylic Glass</strong> — Refined acrylic grain &amp; soft luminance adaptation</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="assets/screenshots/ai-hub-en.png" alt="Negai On-Device AI and Models Hub" width="100%" /><br />
      <sub><strong>AI &amp; Models Hub</strong> — Category storage telemetry, starter packs &amp; SHA-256 verification</sub>
    </td>
  </tr>
</table>

---

## Core Capabilities

Negai keeps disabled features completely bypassed across CPU, GPU, and audio pipelines for crisp battery life and responsive playback.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Upscaling &amp; Post-FX</h4>
      Native <strong>Vulkan 1.1 SPIR-V</strong> &amp; <strong>GLES 3.1 FP16</strong> compute pipeline with <strong>ArtCNN C4F16</strong> (24 KB built-in neural 2×), <strong>Anime4K v4</strong>, <strong>AMD FSR 1.0</strong> (EASU + halo-damped RCAS), <strong>Qualcomm SGSR v1</strong>, <strong>16-bit Debanding</strong>, CAS sharpening, film grain, de-halo, smart auto-crop, and GPU Auto style probing.
    </td>
    <td width="50%" valign="top">
      <h4>Motion Smoothing (MEMC) &amp; VRR</h4>
      10-frame lookahead decoder FIFO with <code>1s / 2s / 3s</code> anime cadence detection, on-demand <strong>RIFE v4.22-lite</strong> neural interpolation &amp; <strong>OpenCV DIS L5–L2</strong> bidirectional optical flow (<code>×2 / 60 FPS / Max Hz</code>), live <strong>Split Compare</strong>, and mobile <strong>LTPO ARR / VRR / LFC</strong> refresh pacing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Color, HDR10 / Dolby Vision &amp; 3D</h4>
      Hardware-accelerated 10-bit <strong>HDR10</strong>, <strong>HDR10+</strong>, <strong>HLG</strong>, and <strong>Dolby Vision</strong> (including Profile 7 / 8 <code>BT.2390</code> routing), 7 color presets (including <code>Daylight</code>) + 5 fine sliders, <strong>3D SBS / TAB / Full-SBS</strong>, and asynchronous <code>64×36</code> <strong>Ambient Glow</strong>.
    </td>
    <td width="50%" valign="top">
      <h4>Optics, Themes &amp; AI Hub</h4>
      Three unified UI engines — <strong>Liquid Glass</strong> (AGSL refraction on Android 13+), luminance-adaptive <strong>Acrylic Frosted Glass</strong>, and borderless matte <strong>Flat</strong> — across Light, Dark, and pure AMOLED with hue-separated accent palettes and an on-demand <strong>AI &amp; Models Hub</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Studio Audio+ &amp; 10-Band EQ</h4>
      32-bit <code>PCM_FLOAT</code> DSP with an acoustically calibrated <strong>10-band ISO EQ</strong> (9 presets), <strong>MIT KEMAR HRTF</strong> 5.1/7.1 binaural spatial audio, stereo widening, speaker <strong>XTC</strong>, <strong>NovaSR</strong> high-frequency restoration, <strong>LUFS</strong> loudness, smooth <strong>WSOLA</strong> 2× speed, <strong>FFmpeg</strong> TrueHD/DTS-HD MA, Bluetooth LE Audio sync &amp; 300% guarded boost.
    </td>
    <td width="50%" valign="top">
      <h4>Subtitles, Translation &amp; AI Dubbing</h4>
      Native <strong>libass 0.17.5</strong> (ASS/SSA + embedded MKV fonts), PGS/VobSub/DVB graphical subtitles, Cyrillic-safe <code>Bold Cinema</code> font, dual tracks, Tap-on-Word + Anki export, offline <strong>OPUS-MT EN↔RU</strong> translation, <strong>Silero VAD v5</strong> speech sync, and pitch-matched neural voiceover (<strong>Utrobin VITS RU</strong>, <strong>Kokoro-82M</strong>, <strong>KittenTTS</strong>, Android TTS).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Smart Skip &amp; Everyday Comfort</h4>
      Intro, recap &amp; credits skip (chapters, optional online timestamps, audio Chroma FFT &amp; <strong>MobileNetV4</strong> visual fallback), per-folder profiles, JSON settings backup &amp; restore, Up Next card, Night Mode, Audio-Only Screen-Off, Video Bookmarks, <code>18 dp</code> Audio Waveform, extended sleep timers (<code>90</code>/<code>120</code> min), and keyboard/mouse shortcuts.
    </td>
    <td width="50%" valign="top">
      <h4>Network, Media Servers &amp; Direct P2P</h4>
      Direct streaming over <strong>SMB v2/v3</strong>, <strong>WebDAV</strong>, <strong>FTP/FTPS</strong>, and <strong>SFTP</strong> (TOFU), <strong>Jellyfin / Emby / Plex</strong> watch-progress sync, <strong>AniList / MAL / Shikimori / Trakt</strong> OAuth scrobbling, Offline Episode Caching, and built-in 16 KB ELF <strong>Rust P2P</strong> (<code>librqbit</code>) + <strong>TorrServer</strong> in the GitHub Community Edition.
    </td>
  </tr>
</table>

---

## Downloads & Integrity Verification

Install and keep Negai automatically updated via **[Obtainium](https://github.com/ImranR98/Obtainium)** (tap the badge above or add `https://github.com/Poison5820/Negai`), or download the verified signed APK for your CPU architecture:

| Artifact (`app.negai.player`) | Exact Size | SHA-256 Checksum |
| :--- | :--- | :--- |
| [**`negai-arm64-v8a.apk`**](https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-arm64-v8a.apk)<br /><sub><code>arm64-v8a</code> · recommended</sub> | `21,954,943 B`<br /><sub><code>20.9 MiB</code> / <code>22.0 MB</code></sub> | <sub><code>a29850aa1e7a5a840c3f480236dd7cc7d458743f585493adc29c0646df64f3fb</code></sub><br /><sub>Verify: <a href="https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-arm64-v8a.apk.sha256"><code>.sha256</code></a></sub> |
| [**`negai-armeabi-v7a.apk`**](https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-armeabi-v7a.apk)<br /><sub><code>armeabi-v7a</code> · legacy 32-bit</sub> | `20,393,651 B`<br /><sub><code>19.5 MiB</code> / <code>20.4 MB</code></sub> | <sub><code>b8a698f68a0d5a111a1892d6b4f89de2e5e6dfc405bc3df5df5509d69531d8a0</code></sub><br /><sub>Verify: <a href="https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-armeabi-v7a.apk.sha256"><code>.sha256</code></a></sub> |

- **Latest Release Shortcuts**: [`negai-arm64-v8a.apk` (Latest)](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) · [`negai-armeabi-v7a.apk` (Latest)](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) · [All GitHub Releases](https://github.com/Poison5820/Negai/releases)
- **Requirements**: Android 8.0+ (`API 26+`); Android 10+ (`API 29+`) for native Vulkan 1.1 zero-copy playback; Android 13+ (`API 33+`) for AGSL Liquid Glass refraction. All native `.so` libraries are **16 KB page-size aligned**.

---

## Technical Reference

<details>
<summary><strong>GPU Compute Pipeline &amp; Architecture</strong></summary>

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                         Jetpack Compose UI Layer                           │
│    Flat (Borderless) · Frosted Acrylic · Liquid Glass (120+ Hz Adaptive)   │
│    Library · Folder Detail · P2P & NAS · AI Hub · Player HUD & Drawer      │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
┌─────────────────────────────────────▼──────────────────────────────────────┐
│                       NegaiViewModel & Controllers                         │
│   PlaybackRuntimeState · PlayerSettings · TorrentsController · SmartSkip   │
└───────────────────┬───────────────────────────────────┬────────────────────┘
                    │                                   │
┌───────────────────▼────────────────────┐  ┌───────────▼────────────────────┐
│     Media3 / ExoPlayer + GPU/DSP       │  │   Persistence & Network Layer  │
│ · Vulkan 1.1 NDK / SPIR-V (Zero-Copy)  │  │ · DataStore + JSON Backup      │
│ · OpenGL ES 3.1 FP16 / Direct HWC HDR  │  │ · Room History & Resume Guard  │
│ · ArtCNN · SGSR · Anime4K · FSR · MEMC │  │ · 120+ Languages & Subtitles   │
│ · BDAV .m2ts · FFmpeg · KEMAR HRTF DSP │  │ · Rust P2P / TorrServer / DoH  │
└────────────────────────────────────────┘  └────────────────────────────────┘
```

- **Zero-Copy Vulkan 1.1 (`NDK 27 / C++20 / SPIR-V`)**: Hardware-decoded SDR, HDR10/HDR10+/HLG, and 3D frames enter Vulkan via `AImageReader` / `AHardwareBuffer` (`VkSamplerYcbcrConversion`), output to native 10-bit PQ/HLG swapchains or `ITU-R BT.2390` SDR tone mapping, and pace presentation via `VK_GOOGLE_display_timing`. Live switching between `Auto`, `Vulkan 1.1`, and `OpenGL ES 3.1` falls back automatically without crashes.
- **Built-In Diagnostics**: Live `Stream HUD` overlay (active compute backend, decoded vs presented FPS, real display Hz & VRR multiplier, shader resolution, GPU pass `ms`, live download speed & buffer) plus a **15-Stage Hardware Video & UI Benchmark** with JSON/Markdown export.

</details>

<details>
<summary><strong>Supported Formats, HDR Standards &amp; 10-Band EQ Presets</strong></summary>

- **Video Codecs & Containers**: Hardware-first `H.264`, `HEVC Main10`, `VP9`, `AV1` (`Auto / HW+ / SW`), `Hi10P` guard, dedicated 192-byte **Blu-ray BDAV (`.m2ts` / `.ts`)** demuxer with PGS subtitles, `.mkv`, `.mp4`, `.mov`, `.webm`, `.avi`, HLS `.m3u8`, DASH `.mpd`, and **3D SBS / TAB / Full-SBS**.
- **HDR & Color**: Native `HDR10`, `HDR10+` (`KEY_HDR10_PLUS_INFO`), `HLG` (`arib-std-b67`), and `Dolby Vision` (Profile 5 / Profile 7 & 8 `BT.2390` / Profile 10 AV1) via native `COLOR_MODE_HDR` without forced system brightness overrides.
- **Audio & Multichannel**: 32-bit float chain with `FFmpeg` (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`, `Vorbis`), external track pairing (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) across 120+ languages, and smooth `WSOLA` speed stretching.
- **10-Band ISO EQ (`31 Hz – 16 kHz`)**: 9 acoustically calibrated presets — `Flat`, `Speakers`, `Dialogue`, `Cinema`, `Anime`, `Deep Bass`, `Warm`, `Clarity`, and `Custom` — with instant session A/B bypass.

</details>

<details>
<summary><strong>On-Demand AI Models Catalog (SHA-256 Verified · Hosted on Negai-Models)</strong></summary>

Heavy neural weights stay out of the APK (`0 B` overhead until installed) and download on demand with SHA-256 verification and mirror fallback. Only the tiny 24 KB `ArtCNN C4F16` weights are built in.

| Model Pack | Category | Size | Delivery | License |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCNN C4F16** (`artcnn_c4f16_fp16.bin`) | Video Upscale | `24 KB` | Built-in | MIT |
| **RIFE v4.22-lite** (`negai_rife_v422_lite_fp16.bin`) | Motion (MEMC) | `9.28 MB` | On-Demand / `.bin` import | MIT |
| **NovaSR** (`novasr.onnx`) | Audio HF Restore | `0.22 MB` | On-Demand | Apache-2.0 |
| **Silero VAD v5** (`silero_vad_16k_op15.onnx`) | Speech Auto-Sync | `1.19 MB` | On-Demand | MIT |
| **MobileNetV4-Conv-Small** (`mobilenetv4_conv_small_int8`) | Visual Smart Skip & Thumbs | `3.75 MB` | On-Demand | Apache-2.0 |
| **OPUS-MT EN→RU INT8** (`opus_mt_en_ru_int8`) | Offline Translate | `108.67 MB` | On-Demand | Apache-2.0 / CC-BY-4.0 |
| **OPUS-MT RU→EN INT8** (`opus_mt_ru_en_int8`) | Offline Translate | `108.93 MB` | On-Demand | Apache-2.0 / CC-BY-4.0 |
| **Utrobin VITS RU** (`utrobin_ru_vits_low.onnx`) | Russian Neural Voiceover | `48.49 MB` | On-Demand | Apache-2.0 |
| **KittenTTS v0.8 Nano** (`kitten_tts_v08_nano_en`) | English Voiceover (8 voices) | `57.26 MB` | On-Demand | Apache-2.0 |
| **Kokoro-82M v1.0 INT8** (`kokoro_v1_int8_en`) | Studio English Voiceover (5 voices) | `90.57 MB` | On-Demand | Apache-2.0 |

</details>

<details>
<summary><strong>Editions Comparison — GitHub Community vs Google Play Store</strong></summary>

| Feature | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`) |
| :--- | :--- | :--- |
| **Distribution** | GitHub Releases &amp; Obtainium | Google Play Store |
| **Core 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` Player** | Included | Included |
| **120+ World Languages &amp; External Track Pairing** | Included | Included |
| **Negai Premium (`HQ/Ultra` Upscale, `60/Max Hz` MEMC, `BWE` Audio, Glass Themes, Dual Palettes &amp; Folder Profiles)** | Unlocked out of the box | Optional one-time **Negai Premium** unlock via Google Play Billing |
| **Built-in Rust P2P Engine &amp; Indexer Catalog** | Included (configurable + custom APIs) | Omitted for Play Store policy compliance (user-configured endpoints only) |
| **Ads &amp; User Tracking** | None | None |

</details>

<details>
<summary><strong>Privacy Policy, Licensing &amp; Third-Party Attributions</strong></summary>

- **Negai Player (Phosphene Software)**: Proprietary, closed-source software. Copyright © 2026 Phosphene Software / Negai Player. All Rights Reserved. This public repository serves as the official release distribution hub, issue tracker, and open-source attribution notice. See [`LICENSE`](LICENSE), [`PRIVACY.md`](PRIVACY.md), and the [Web Privacy Policy](https://phosphene-software.github.io/negai/privacy/).
- **Anime4K (MIT License)**: Real-time anime line reconstruction shaders based on [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). See [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 (MIT License)**: Compact neural 2× anime upscaling architecture and weights converted from [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). See [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **AMD FidelityFX Optical Flow &amp; Super Resolution 1.0 (MIT License)**: Scene-statistics concepts and edge-adaptive elliptical spatial upsampling (`EASU + RCAS`) adapted from the [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). See [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Coarse-to-fine Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) adapted from [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). See [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Single-pass mobile directional spatial upscaler adapted from [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). See [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Neural frame interpolation architecture based on [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) and [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research &amp; Zhewei Huang). Converted weights (`negai_rife_v422_lite_fp16.bin`) are distributed under the MIT License via [Poison5820/Negai](https://github.com/Poison5820/Negai) / [Negai-Models](https://github.com/Poison5820/Negai-Models). See [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **MIT KEMAR HRTF (MIT License)**: Binaural spatial audio impulse responses derived from the [MIT Media Lab KEMAR HRTF Dataset](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner &amp; Keith Martin). See [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Multichannel software audio decoding via AndroidX Media3 extension compiled strictly without GPL modules. See [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Native ASS/SSA subtitle layout and typesetting renderer (`libass 0.17.5`). See [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Unified 16 KB page-aligned neural inference runtime (`onnxruntime-android 1.23.2`). See [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Glyph rasterizer (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. See [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: OpenType complex-script text shaping engine (`harfbuzz 15.2.0`). See [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) &amp; Unicode BidiBrackets**: Unicode Bidirectional Algorithm (`SheenBidi v2.9.0`) with bracket pairing table derived from Unicode `BidiBrackets.txt` (Unicode License v3). See [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Core media playback framework by Google LLC.
- **AndroidLiquidGlass (Backdrop &amp; Capsule, Apache License 2.0)**: Real-time lens refraction and continuous superellipse geometry by [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Pure-Java SMB2/SMB3 client (`com.hierynomus:smbj`). See [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, MIT-style Bouncy Castle License)**: Cryptographic primitives for SMBv2/v3 NTLM/AES-GCM. See [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Pure-Java FTP/FTPS client (`commons-net`). See [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: SSH2/SFTP client (`com.github.mwiede:jsch`). See [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Built-in sequential BitTorrent streaming engine in Rust (GitHub Edition only). See [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
- **rust-glass (MIT OR Apache-2.0)**: Reference optical glass shader model adapted for Android 13+. See [`licenses/LICENSE_RUST_GLASS.txt`](licenses/LICENSE_RUST_GLASS.txt).
- **Silero VAD v5 (MIT License)**: Optional on-demand speech activity detection model for subtitle auto-sync. See [`licenses/LICENSE_SILERO_VAD.txt`](licenses/LICENSE_SILERO_VAD.txt).
- **KittenTTS v0.8 Nano (Apache License 2.0)**: Optional compact 8-voice English neural subtitle voiceover pack. See [`licenses/LICENSE_KITTENTTS.txt`](licenses/LICENSE_KITTENTTS.txt).
- **OPUS-MT EN↔RU (Apache-2.0 / CC-BY-4.0)**: Optional on-demand local subtitle translation packs. See [`licenses/LICENSE_OPUS_MT.txt`](licenses/LICENSE_OPUS_MT.txt).
- **MobileNetV4-Conv-Small (Apache License 2.0)**: Optional visual feature model for Smart Skip fallback and thumbnail selection. See [`licenses/LICENSE_MOBILENETV4.txt`](licenses/LICENSE_MOBILENETV4.txt).
- **Kokoro-82M v1.0 INT8 (Apache License 2.0)**: Optional studio-grade 5-voice English neural subtitle voiceover pack. See [`licenses/LICENSE_KOKORO.txt`](licenses/LICENSE_KOKORO.txt).
- **Utrobin VITS RU (Apache License 2.0)**: Optional Russian neural subtitle voiceover pack. See [`licenses/LICENSE_UTROBIN_VITS.txt`](licenses/LICENSE_UTROBIN_VITS.txt).
- **NovaSR (Apache License 2.0)**: Optional lightweight neural high-frequency audio restoration model. See [`licenses/LICENSE_NOVASR.txt`](licenses/LICENSE_NOVASR.txt).

</details>

---

<div align="center">
  <sub>
    Crafted by <strong>Phosphene Software</strong> &nbsp;·&nbsp;
    <a href="https://github.com/Poison5820/Negai/releases">Releases</a> &nbsp;·&nbsp;
    <a href="https://github.com/Poison5820/Negai/issues">Issues</a> &nbsp;·&nbsp;
    <a href="PRIVACY.md">PRIVACY.md</a> &nbsp;·&nbsp;
    <a href="https://phosphene-software.github.io/negai/privacy/">Web Privacy Policy</a> &nbsp;·&nbsp;
    <a href="LICENSE">License</a>
  </sub>
</div>
