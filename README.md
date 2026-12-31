<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Negai — Hardware-Accelerated 4K Android Video &amp; Anime Player" width="100%" />
  </picture>

  <br /><br />

  <p>
    <strong><a href="README.md">English</a></strong> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a>
  </p>

  <p>
    <strong>Hardware-accelerated 4K Android video player built for anime enthusiasts and cinema purists — zero ads, zero tracking.</strong>
  </p>

  <p>
    <a href="#visual-showcase">Showcase</a> &nbsp;·&nbsp;
    <a href="#core-capabilities">Features</a> &nbsp;·&nbsp;
    <a href="#downloads--integrity-verification">Downloads</a> &nbsp;·&nbsp;
    <a href="#technical-reference">Technical Reference</a>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/meta-badges-en-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/meta-badges-en-light.svg" />
        <img src="assets/meta-badges-en-dark.svg" alt="Android 8.0+ · Vulkan 1.1 · GLES 3.1 · 16 KB Page Size · Zero Ads &amp; Tracking" height="34" />
      </picture>
    </a>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest"><img src="https://img.shields.io/github/v/release/Poison5820/Negai?style=flat-square&amp;label=release&amp;color=e83e8c&amp;labelColor=181822" alt="Latest GitHub Release" height="20" /></a>&nbsp;
    <a href="https://github.com/Poison5820/Negai/releases"><img src="https://img.shields.io/github/downloads/Poison5820/Negai/total?style=flat-square&amp;label=downloads&amp;color=38bdf8&amp;labelColor=181822" alt="Total GitHub Downloads" height="20" /></a>
  </p>

  <p>
    <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai"><img src="assets/badge_obtainium.png" alt="Get it on Obtainium" width="160" height="48" /></a>&#160;&#160;<a href="https://github.com/Poison5820/Negai/releases/latest"><img src="assets/badge_download_en.svg" alt="Download APK from GitHub Releases" width="160" height="48" /></a>
  </p>
</div>

---

## Visual Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/player-hud-en-v2.png"><img src="assets/screenshots/player-hud-en-v2.png" alt="Negai Precision Studio Liquid Glass Player HUD" width="100%" /></a><br />
      <sub><strong>Precision Studio Player HUD</strong> — 0-lag full-res AGSL Liquid Glass, unified MEMC &amp; <code>A4K · HQ</code> tray, Ambient Glow, and minimalist <code>10 dp</code> logarithmic waveform</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/player-drawer-eq-en-v2.png"><img src="assets/screenshots/player-drawer-eq-en-v2.png" alt="Negai Right-Edge Drawer with Poweramp-Style 10-Band Equalizer" width="100%" /></a><br />
      <sub><strong>Poweramp-Style 10-Band EQ Drawer</strong> — Dedicated vertical Preamp, double-tap <code>0 dB</code> reset, custom presets, per-output-device binding &amp; Auto Headroom</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="assets/screenshots/themes-triptych-en-v2.png"><img src="assets/screenshots/themes-triptych-en-v2.png" alt="Negai Player Material Comparison: Flat vs Mineral Frosted vs Liquid Glass" width="100%" /></a><br />
  <sub><strong>Three Unified Materials on the Same Live Frame</strong> — Opaque matte <strong>Flat</strong>, calibrated <strong>Mineral Frosted</strong> grain, and real-time 0-lag <strong>Liquid Glass</strong> refraction</sub>
</p>

<p align="center">
  <a href="assets/screenshots/split-compare-upscale-sol-v4.png"><img src="assets/screenshots/split-compare-upscale-sol-v4.png" alt="Negai Real-Time Split Compare: 540p Original vs ArtCNN C4F16 (1080p) with 2x Pixel Loupe" width="100%" /></a><br />
  <sub><strong>Real-Time GPU Split Compare (<code>540p → 1080p</code>)</strong> — Interactive <code>Before / After</code> curtain running built-in <strong>ArtCNN C4F16</strong> (24 KB 2× neural) in Vulkan 1.1 with an unedited <code>2×</code> nearest-neighbor pixel loupe (<em>Sol Levante</em>, CC-BY 4.0)</sub>
</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/library-amoled-en.png"><img src="assets/screenshots/library-amoled-en.png" alt="Negai Library in AMOLED Mode" width="100%" /></a><br />
      <sub><strong>AMOLED Library</strong> — Chamfered architectural cards, clean top-line dock &amp; tabular counters</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/palettes-library-3t-eq-en.png"><img src="assets/screenshots/palettes-library-3t-eq-en.png" alt="Negai Library Adaptive Color Palettes: Sakura, Amber, Ocean" width="100%" /></a><br />
      <sub><strong>Adaptive Color Palettes</strong> — Diagonal split of Sakura, Amber &amp; Ocean with live surface tinting across Dark, AMOLED &amp; Light</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/ai-hub-en.png"><img src="assets/screenshots/ai-hub-en.png" alt="Negai On-Device AI and Models Hub" width="100%" /></a><br />
      <sub><strong>AI &amp; Models Hub</strong> — On-demand SHA-256 verified packs, storage breakdown &amp; 75 KB built-in ArtCNN (3 variants)</sub>
    </td>
  </tr>
</table>

---

## Core Capabilities

Disabled features stay completely bypassed across CPU, GPU, and audio pipelines for minimal battery draw and instant startup.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Upscaling &amp; Post-FX</h4>
      <ul>
        <li>Native <strong>Vulkan 1.1 SPIR-V</strong> &amp; <strong>GLES 3.1 FP16</strong> zero-copy compute pipeline</li>
        <li>Built-in <strong>ArtCNN C4F16 / DN / DS</strong> (neural 2× Standard, Denoise &amp; Denoise+), <strong>Anime4K v4</strong>, <strong>AMD FSR 1.0</strong> &amp; <strong>Qualcomm SGSR v1</strong></li>
        <li><strong>16-bit Debanding</strong>, CAS sharpening, film grain, de-halo, smart auto-crop &amp; GPU style probe</li>
        <li>Live <strong>Split Compare</strong> curtain, exact <strong><code>-1f / +1f</code></strong> frame step, session aspect override &amp; horizontal <strong>Mirror</strong></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Motion Smoothing (MEMC) &amp; VRR</h4>
      <ul>
        <li>10-frame lookahead FIFO with <code>1s / 2s / 3s</code> anime cadence detection</li>
        <li>On-demand <strong>RIFE v4.25-lite</strong> (default) &amp; <strong>RIFE v4.26</strong> neural interpolation &amp; <strong>OpenCV DIS</strong> bidirectional optical flow</li>
        <li><code>Auto / Anime / Cinema</code> content profiles &amp; <code>×2 / 60 FPS / Max Hz</code> targets</li>
        <li>Adaptive <strong>LTPO ARR / VRR / LFC</strong> refresh-rate pacing</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Color, HDR10 / Dolby Vision &amp; 3D</h4>
      <ul>
        <li>Hardware 10-bit <strong>HDR10</strong>, <strong>HDR10+</strong>, <strong>HLG</strong> &amp; <strong>Dolby Vision</strong> (incl. Profile 7/8 <code>BT.2390</code>)</li>
        <li>Optional <strong>GPU Dynamic HDR Peak Detection</strong> (<code>BT.2390</code> + soft gamut compression)</li>
        <li>7 calibrated color presets (including <code>Daylight</code>), 5 fine-tuning sliders &amp; full <strong>3D SBS / TAB / Full-SBS</strong></li>
        <li>Asynchronous <code>64×36</code> <strong>Ambient Glow</strong> synchronized with playback</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Precision UI, Optics &amp; AI Hub</h4>
      <ul>
        <li>Single-window <strong>AGSL Liquid Glass</strong> refraction, matte <strong>Mineral Frosted</strong> &amp; opaque <strong>Flat</strong> across cards &amp; micro-badges</li>
        <li>Global <strong>Continue</strong> button on Folders, unified chamfered Library/AI Hub &amp; clean <code>8/6 dp</code> <strong>Precision Studio</strong> Player HUD</li>
        <li>8-tab scrollable Player Menu starting on Video, orthogonal <strong>Frameless HUD</strong> toggle &amp; on-demand <strong>AI &amp; Models Hub</strong></li>
        <li>Faster cold launch via Android <strong>Baseline Profiles</strong> &amp; shrunk app resources (<code>isShrinkResources</code>)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Studio Audio+ &amp; Poweramp-Style EQ</h4>
      <ul>
        <li>32-bit <code>PCM_FLOAT</code> DSP with <strong>10-band ISO EQ</strong>, vertical <strong>Preamp</strong>, double-tap <code>0 dB</code> reset &amp; per-device binding</li>
        <li><strong>ReplayGain / R128</strong> loudness normalization (Track / Album + peak limiter) &amp; <strong>ITU-R LUFS</strong></li>
        <li><strong>MIT KEMAR HRTF</strong> 5.1/7.1 binaural audio, <strong>BS2B</strong> headphone crossfeed, stereo widening &amp; speaker <strong>XTC</strong></li>
        <li><strong>Signalsmith Stretch</strong> phase vocoder &amp; <strong>WSOLA</strong> speed stretch, <strong>NovaSR</strong> HF restore, <strong>FFmpeg</strong> TrueHD/DTS-HD MA &amp; 300% boost</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Subtitles, Translation &amp; AI Dubbing</h4>
      <ul>
        <li>Native <strong>libass 0.17.5</strong> (AArch64 NEON ASM + <strong>SheenBidi v3.1.0</strong> + MKV fonts), PGS/VobSub/DVB &amp; dual subtitles</li>
        <li>Interactive <strong>Subtitle Transcript</strong> drawer with tap-to-seek &amp; <strong>ASS Selective Style Override</strong></li>
        <li>Tap-on-word lookup with <strong>Anki</strong> export, offline <strong>OPUS-MT EN↔RU &amp; JA→EN</strong> &amp; <strong>Silero VAD v6.3</strong> auto-sync</li>
        <li>Pitch-matched neural voiceover (<strong>Utrobin VITS RU High</strong>, <strong>Kokoro-82M</strong> + <strong>Misaki</strong>, <strong>KittenTTS</strong>, Android TTS)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Smart Skip &amp; Everyday Comfort</h4>
      <ul>
        <li>Intro, recap &amp; credits skip via chapters, online timestamps, Chroma FFT &amp; <strong>MobileNetV4</strong></li>
        <li>Per-folder profiles, JSON settings backup/restore, Up Next card &amp; Video Bookmarks</li>
        <li>Minimalist <code>10 dp</code> logarithmic <strong>Audio Waveform</strong> &amp; Audio-Only Screen-Off playback</li>
        <li>Night Mode, extended sleep timers (<code>90 / 120 min</code>) &amp; keyboard/mouse shortcuts</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Network, Media Servers &amp; Direct P2P</h4>
      <ul>
        <li>Direct streaming over <strong>SMB v2/v3</strong>, <strong>WebDAV</strong>, <strong>FTP/FTPS</strong> &amp; <strong>SFTP</strong> (TOFU)</li>
        <li>Watch-progress sync for <strong>Jellyfin / Emby / Plex</strong> &amp; Offline Episode Caching</li>
        <li>OAuth scrobbling for <strong>AniList / MAL / Shikimori / Trakt</strong></li>
        <li>16 KB-aligned <strong>Rust P2P</strong> (<code>librqbit</code>) + <strong>TorrServer</strong> in the GitHub Community Edition</li>
      </ul>
    </td>
  </tr>
</table>

---

## Downloads & Integrity Verification

> [!TIP]
> Install via **[Obtainium](https://github.com/ImranR98/Obtainium)** (`https://github.com/Poison5820/Negai`) for automatic signed updates directly from GitHub Releases. Every official `app.negai.player` APK is signed with the permanent Phosphene Software certificate below.

- **Permanent APK Signing Certificate (`SHA-256`)**: `25014c9151ce77586bb5fab69da3f13a0a13dfe65044fd138f93ec63a0128c16`
- **Direct Latest Downloads**: [`negai-arm64-v8a.apk` (Recommended · 64-bit)](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) &nbsp;·&nbsp; [`negai-armeabi-v7a.apk` (Legacy 32-bit)](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) &nbsp;·&nbsp; [All Releases](https://github.com/Poison5820/Negai/releases)
- **Google Play Store (`com.negai.player`)**: Not yet publicly available (currently in closed testing). Use GitHub Releases or Obtainium for the latest signed builds.
- **System Requirements**: Android 8.0+ (`API 26+`); Android 10+ (`API 29+`) for native Vulkan 1.1 zero-copy playback; Android 13+ (`API 33+`) for AGSL Liquid Glass refraction. All native `.so` libraries are **16 KB page-size aligned**.

<details>
<summary><strong>APK Integrity Verification (<code>SHA-256</code>)</strong></summary>

| Artifact (`app.negai.player`) | Architecture | Checksum File |
| :--- | :--- | :--- |
| [**`negai-arm64-v8a.apk`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) | `arm64-v8a` · recommended (64-bit) | [**`negai-arm64-v8a.apk.sha256`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk.sha256) |
| [**`negai-armeabi-v7a.apk`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) | `armeabi-v7a` · legacy 32-bit | [**`negai-armeabi-v7a.apk.sha256`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk.sha256) |

Exact file sizes and per-release checksums are always published in the [**Latest GitHub Release**](https://github.com/Poison5820/Negai/releases/latest).

</details>

---

## Technical Reference

<details>
<summary><strong>GPU Compute Pipeline &amp; Architecture</strong></summary>

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                         Jetpack Compose UI Layer                           │
│    Flat (Opaque) · Mineral Frosted · Liquid Glass (0-Lag Single-Window)    │
│    Library · Folder Detail · P2P & NAS · AI Hub · Precision Studio HUD     │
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
│ · ArtCNN · SGSR · Anime4K · FSR · MEMC │  │ · ISO Track Auto-Select & Subs │
│ · BDAV .m2ts · FFmpeg · KEMAR HRTF DSP │  │ · Rust P2P / TorrServer / DoH  │
└────────────────────────────────────────┘  └────────────────────────────────┘
```

- **Zero-Copy Vulkan 1.1 (`NDK 30 / C++20 / SPIR-V`)**: Hardware-decoded SDR, HDR10/HDR10+/HLG, and 3D frames enter Vulkan via `AImageReader` / `AHardwareBuffer` (`VkSamplerYcbcrConversion`). Glass themes render into a unified single-window `TextureView` for true `0-frame` refraction sync at full resolution, while Flat, native 10-bit PQ/HLG HDR, and Dolby Vision route directly to `SurfaceView` with `VK_GOOGLE_display_timing`.
- **Built-In Diagnostics**: Live `Stream Info` overlay (active render surface & compute backend, decoded vs presented FPS, real display Hz & VRR multiplier, shader resolution, GPU pass `ms`, active Audio DSP modules, live download speed & buffer) plus a **15-Stage Hardware Video & UI Benchmark** with JSON/Markdown export.

</details>

<details>
<summary><strong>Supported Formats, HDR Standards &amp; 10-Band EQ</strong></summary>

- **Video Codecs &amp; Containers**: Hardware-first `H.264`, `HEVC Main10`, `VP9`, `AV1` (`Auto / HW+ / SW`), `Hi10P` guard, dedicated 192-byte **Blu-ray BDAV (`.m2ts` / `.ts`)** demuxer with PGS subtitles, `.mkv`, `.mp4`, `.mov`, `.webm`, `.avi`, HLS `.m3u8`, DASH `.mpd`, and **3D SBS / TAB / Full-SBS**.
- **HDR &amp; Color**: Native `HDR10`, `HDR10+` (`KEY_HDR10_PLUS_INFO`), `HLG` (`arib-std-b67`), and `Dolby Vision` (Profile 5 / Profile 7 &amp; 8 `BT.2390` / Profile 10 AV1) via native `COLOR_MODE_HDR` without forced system brightness overrides.
- **Audio &amp; Multichannel**: 32-bit float chain with `FFmpeg` (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`, `Vorbis`), external track pairing (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) with ISO track language auto-selection (130+ language codes), **ReplayGain / R128**, **BS2B** crossfeed, and **Signalsmith Stretch** / **WSOLA** speed stretching.
- **Poweramp-Style 10-Band ISO EQ (`31 Hz – 16 kHz`)**: 9 acoustically calibrated built-in presets (`Flat`, `Speakers`, `Dialogue`, `Cinema`, `Anime`, `Deep Bass`, `Warm`, `Clarity`, `Custom`), dedicated vertical **Preamp** (`-12..+12 dB`), double-tap `0.0 dB` fader reset, unlimited custom named presets, automatic per-output-device assignment (Speaker, Wired, Bluetooth, USB DAC), Auto Headroom, and instant A/B bypass. Also available: a **Parametric EQ** with an interactive curve and 300 built-in offline **AutoEQ** headphone profiles (plus EqualizerAPO `.txt` import/export), and a lookahead **True-Peak limiter** (`-0.3` / `-1.0 dBTP` / Off).

</details>

<details>
<summary><strong>On-Demand AI Models Catalog (SHA-256 Verified · Hosted on Negai-Models)</strong></summary>

Heavy neural weights stay out of the APK (`0 B` overhead until installed) and download on demand with SHA-256 verification. All files are hosted in [Negai-Models Releases](https://github.com/Poison5820/Negai-Models/releases); the full list with exact sizes and hashes is in the [Negai-Models README](https://github.com/Poison5820/Negai-Models#readme). Only the tiny 75 KB `ArtCNN C4F16 / DN / DS` weights (3 variants) are built in.

| Model Pack | Category | Size | Delivery | License |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCNN C4F16 / DN / DS** (`artcnn_c4f16{,_dn,_ds}_fp16.bin`) | Video Upscale (Standard / Denoise / Denoise+) | `75 KB (3 variants)` | Built-in | MIT |
| **RIFE v4.25-lite** (`negai_rife_v425_lite_fp16.bin`) | Motion (MEMC) · default | `10.73 MiB` | On-Demand / `.bin` import | MIT |
| **RIFE v4.26** (`negai_rife_v426_fp16.bin`) | Motion (MEMC) · max cleanliness | `10.81 MiB` | On-Demand / `.bin` import | MIT |
| **NovaSR** (`novasr.onnx`) | Audio HF Restore | `0.22 MiB` | On-Demand | Apache-2.0 |
| **Silero VAD v6.3** (`silero_vad_16k_op15.onnx`) | Speech Auto-Sync | `1.19 MiB` | On-Demand | MIT |
| **MobileNetV4-Conv-Small** (`mobilenetv4_conv_small_int8.onnx`) | Visual Smart Skip &amp; Thumbs | `3.75 MiB` | On-Demand | Apache-2.0 |
| **OPUS-MT EN→RU INT8** (`opus_en_ru_encoder_int8.onnx` + `opus_en_ru_decoder_merged_int8.onnx` + `opus_en_ru_vocab.json` + `opus_en_ru_sp_pieces.json`) | Offline Translate | `108.67 MiB` | On-Demand | Apache-2.0 |
| **OPUS-MT RU→EN INT8** (`opus_ru_en_encoder_int8.onnx` + `opus_ru_en_decoder_merged_int8.onnx` + `opus_ru_en_vocab.json` + `opus_ru_en_sp_pieces.json`) | Offline Translate | `108.93 MiB` | On-Demand | CC-BY-4.0 |
| **OPUS-MT JA→EN INT8** (`opus_ja_en_encoder_int8.onnx` + `opus_ja_en_decoder_merged_int8.onnx` + `opus_ja_en_vocab.json` + `opus_ja_en_sp_pieces.json`) | Offline Translate | `135.07 MiB` | On-Demand | Apache-2.0 |
| **Utrobin VITS RU High** (`utrobin_ru_vits_high.onnx` + `utrobin_ru_vits_vocab.json`) | Russian Neural Voiceover | `120.93 MiB` | On-Demand | Apache-2.0 |
| **KittenTTS v0.8 Nano** (`kitten_tts_nano_v0_8.onnx` + `kitten_tts_v0_8_voices.npz`) | English Voiceover (8 voices) | `57.26 MiB` | On-Demand | Apache-2.0 |
| **Kokoro-82M v1.0 INT8** (`kokoro_v1_model_quantized.onnx` + 5 voices `kokoro_v1_{af_heart,af_bella,am_adam,bf_emma,bm_george}.bin`) | Studio English Voiceover (5 voices) | `90.57 MiB` | On-Demand | Apache-2.0 |

</details>

<details>
<summary><strong>Editions Comparison — GitHub Community vs Google Play Store (not yet publicly available)</strong></summary>

> **Note:** The Google Play Store edition (`com.negai.player`) is currently in closed testing and is not yet publicly available. Use the GitHub Community Edition (`app.negai.player`) from GitHub Releases or Obtainium in the meantime.

| Feature | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`, unavailable yet) |
| :--- | :--- | :--- |
| **Distribution** | GitHub Releases &amp; Obtainium | Google Play Store *(not yet publicly available — closed testing)* |
| **Core 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` Player** | Included | Included |
| **ISO Track Language Auto-Select &amp; External Audio/Sub Pairing** | Included | Included |
| **Negai Premium (`HQ/Ultra` Upscale, `60/Max Hz` MEMC, `BWE` Audio, Glass Themes, Dual Palettes &amp; Folder Profiles)** | Unlocked out of the box | Optional one-time **Negai Premium** unlock via Google Play Billing |
| **Built-in Rust P2P Engine &amp; Indexer Catalog** | Included (configurable + custom APIs) | Omitted for Play Store policy compliance (user-configured endpoints only) |
| **Ads &amp; User Tracking** | None | None |

</details>

<details>
<summary><strong>Privacy Policy, Licensing &amp; Third-Party Attributions</strong></summary>

- **Negai Player (Phosphene Software)**: Proprietary, closed-source software. Copyright © 2026 Phosphene Software / Negai Player. All Rights Reserved. This public repository serves as the official release distribution hub, issue tracker, and open-source attribution notice. See [`LICENSE`](LICENSE), [`PRIVACY.md`](PRIVACY.md), and the [Web Privacy Policy](https://phosphene-software.github.io/negai/privacy/).
- **Anime4K (MIT License)**: Real-time anime line reconstruction shaders based on [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). See [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 / DN / DS (MIT License)**: Compact neural 2× anime upscaling, denoising, and sharpening weights converted from [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). See [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **Signalsmith Stretch 1.4.0 &amp; Signalsmith Linear 0.6.6 (MIT License)**: Header-only C++11 phase-vocoder time stretching and FFT/STFT DSP libraries from [Signalsmith-Audio/signalsmith-stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch) and [Signalsmith-Audio/linear](https://github.com/Signalsmith-Audio/linear) (Copyright © 2022–2025 Geraint Luff / Signalsmith Audio Ltd.). See [`licenses/LICENSE_SIGNALSMITH_STRETCH.txt`](licenses/LICENSE_SIGNALSMITH_STRETCH.txt).
- **AMD FidelityFX Optical Flow &amp; Super Resolution 1.0 (MIT License)**: Scene-statistics concepts and edge-adaptive elliptical spatial upsampling (`EASU + RCAS`) adapted from the [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). See [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Coarse-to-fine Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) adapted from [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). See [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Single-pass mobile directional spatial upscaler adapted from [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). See [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Neural frame interpolation architecture based on [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) and [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research &amp; Zhewei Huang). Converted weights (`negai_rife_v425_lite_fp16.bin` and `negai_rife_v426_fp16.bin`) are distributed under the MIT License via [Poison5820/Negai](https://github.com/Poison5820/Negai) / [Negai-Models](https://github.com/Poison5820/Negai-Models). See [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **DRBA / VS-DRBA (MIT License)**: 3-frame distance-ratio anime cadence phase adjuster adapted from [routineLife1/DRBA](https://github.com/routineLife1/DRBA) and [routineLife1/VS-DRBA](https://github.com/routineLife1/VS-DRBA) (Copyright © 2025 routineLife1). See [`licenses/LICENSE_DRBA.txt`](licenses/LICENSE_DRBA.txt).
- **MIT KEMAR HRTF (MIT License)**: Binaural spatial audio impulse responses derived from the [MIT Media Lab KEMAR HRTF Dataset](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner &amp; Keith Martin). See [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Multichannel software audio decoding via AndroidX Media3 extension compiled strictly without GPL modules. See [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Native ASS/SSA subtitle layout and typesetting renderer (`libass 0.17.5`). See [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Unified 16 KB page-aligned neural inference runtime (`onnxruntime-android 1.32.0`). See [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Glyph rasterizer (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. See [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: OpenType complex-script text shaping engine (`harfbuzz 15.2.0`). See [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) &amp; Unicode BidiBrackets**: Unicode Bidirectional Algorithm (`SheenBidi v3.1.0`) with bracket pairing table derived from Unicode `BidiBrackets.txt` (Unicode License v3). See [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Core media playback framework by Google LLC.
- **AndroidLiquidGlass (Backdrop &amp; Capsule, Apache License 2.0)**: Real-time lens refraction and continuous superellipse geometry by [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Pure-Java SMB2/SMB3 client (`com.hierynomus:smbj`). See [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, MIT-style Bouncy Castle License)**: Cryptographic primitives for SMBv2/v3 NTLM/AES-GCM. See [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Pure-Java FTP/FTPS client (`commons-net`). See [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: SSH2/SFTP client (`com.github.mwiede:jsch`). See [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Built-in sequential BitTorrent streaming engine in Rust (GitHub Edition only). See [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
- **rust-glass (MIT OR Apache-2.0)**: Reference optical glass shader model adapted for Android 13+. See [`licenses/LICENSE_RUST_GLASS.txt`](licenses/LICENSE_RUST_GLASS.txt).
- **Silero VAD v6.3 (MIT License)**: Optional on-demand speech activity detection model for subtitle auto-sync. See [`licenses/LICENSE_SILERO_VAD.txt`](licenses/LICENSE_SILERO_VAD.txt).
- **KittenTTS v0.8 Nano (Apache License 2.0)**: Optional compact 8-voice English neural subtitle voiceover pack. See [`licenses/LICENSE_KITTENTTS.txt`](licenses/LICENSE_KITTENTTS.txt).
- **OPUS-MT EN↔RU &amp; JA→EN (Apache-2.0 / CC-BY-4.0)**: Optional on-demand local subtitle translation packs. See [`licenses/LICENSE_OPUS_MT.txt`](licenses/LICENSE_OPUS_MT.txt).
- **MobileNetV4-Conv-Small (Apache License 2.0)**: Optional visual feature model for Smart Skip fallback and thumbnail selection. See [`licenses/LICENSE_MOBILENETV4.txt`](licenses/LICENSE_MOBILENETV4.txt).
- **Kokoro-82M v1.0 INT8 &amp; Misaki (Apache License 2.0)**: Optional studio-grade 5-voice English neural subtitle voiceover pack and compact [hexgrad/misaki](https://github.com/hexgrad/misaki) English IPA lexicon. See [`licenses/LICENSE_KOKORO.txt`](licenses/LICENSE_KOKORO.txt).
- **Utrobin VITS RU High (Apache License 2.0)**: Optional Russian neural subtitle voiceover High pack. See [`licenses/LICENSE_UTROBIN_VITS.txt`](licenses/LICENSE_UTROBIN_VITS.txt).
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
