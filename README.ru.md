<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Negai — 4K видеоплеер для аниме и кино на Android" width="100%" />
  </picture>

  <br /><br />

  <p>
    <a href="README.md">English</a> &nbsp;·&nbsp; <strong><a href="README.ru.md">Русский</a></strong>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest"><img src="https://img.shields.io/badge/%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F-v6.0.0-C2185B?style=flat-square&amp;labelColor=16141D" alt="Версия v6.0.0" /></a>
    <img src="https://img.shields.io/badge/Android-8.0%2B_(API_26%2B)-1B873F?style=flat-square&amp;labelColor=16141D" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/GPU-Vulkan_1.1_%E2%80%A2_GLES_3.1-007B8F?style=flat-square&amp;labelColor=16141D" alt="Vulkan 1.1 и GLES 3.1" />
    <img src="https://img.shields.io/badge/ELF-%D0%A1%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D1%8B_16_%D0%9A%D0%91-5E35B1?style=flat-square&amp;labelColor=16141D" alt="Выравнивание 16 КБ" />
    <img src="https://img.shields.io/badge/%D0%9F%D1%80%D0%B8%D0%B2%D0%B0%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%91%D0%B5%D0%B7_%D1%80%D0%B5%D0%BA%D0%BB%D0%B0%D0%BC%D1%8B_%E2%80%A2_%D0%91%D0%B5%D0%B7_%D1%82%D1%80%D0%B5%D0%BA%D0%B8%D0%BD%D0%B3%D0%B0-0E7A4E?style=flat-square&amp;labelColor=16141D" alt="Без рекламы и трекинга" />
  </p>

  <p>
    <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai"><img src="assets/badge_obtainium.png" alt="Скачать через Obtainium" width="160" height="48" /></a>&#160;&#160;<a href="https://github.com/Poison5820/Negai/releases/latest"><img src="assets/badge_download_ru.svg" alt="Скачать APK из последнего релиза" width="160" height="48" /></a>
  </p>

  <p>
    <strong>Negai</strong> от студии <strong>Phosphene Software</strong> — аппаратный 4K-видеоплеер для Android, созданный для ценителей аниме и кино: нативный конвейер <strong>Vulkan 1.1 SPIR-V</strong> и <strong>OpenGL ES 3.1 FP16</strong>, упреждающий <strong>MEMC</strong>, естественный <strong>4K HDR10 / Dolby Vision</strong>, акустически откалиброванный <strong>32-битный звук+</strong>, локальные <strong>ИИ-модели</strong> и прямой стриминг <strong>P2P / NAS</strong> — полностью без рекламы и трекеров.
  </p>
</div>

---

## Галерея интерфейса

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/player-hud-ru.png" alt="Жидкое стекло в плеере Negai с MEMC и звуковой волной" width="100%" /><br />
      <sub><strong>Жидкое стекло в плеере</strong> — активный MEMC (<code>A · ×2</code>), звуковая волна <code>18 dp</code> и высокий контраст поверх светлых сцен</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/player-drawer-eq-ru.png" alt="Боковое меню плеера Negai с 10-полосным эквалайзером" width="100%" /><br />
      <sub><strong>Боковое меню в ландшафте</strong> — откалиброванный 10-полосный эквалайзер и настройки прямо поверх живого видео</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/library-amoled-ru.png" alt="Библиотека Negai в режиме AMOLED" width="276" /><br />
      <sub><strong>Библиотека AMOLED</strong> — единые сквирклы, индикаторы прогресса <code>3 dp</code> и табличные цифры счётчиков</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="assets/screenshots/ai-hub-ru.png" alt="Раздел Нейросети и модели в Negai" width="276" /><br />
      <sub><strong>Нейросети и модели</strong> — учёт места по категориям, готовые наборы, проверка SHA-256 и встроенная ArtCNN (24 КБ)</sub>
    </td>
  </tr>
</table>

---

## Основные возможности

Неиспользуемые эффекты полностью обходятся на CPU, GPU и в аудиоконвейере — заряд батареи и плавность интерфейса не страдают.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Апскейл и постобработка</h4>
      Нативный GPU Compute на <strong>Vulkan 1.1 SPIR-V</strong> и <strong>GLES 3.1 FP16</strong>: встроенная нейросеть <strong>ArtCNN C4F16</strong> (24 КБ, 2×), <strong>Anime4K v4</strong>, <strong>AMD FSR 1.0</strong> (EASU + RCAS без ореолов), <strong>Qualcomm SGSR v1</strong>, <strong>16-битный дебандинг</strong>, резкость CAS, зерно плёнки, подавление ореолов, умное автокадрирование и GPU-детектор стиля.
    </td>
    <td width="50%" valign="top">
      <h4>Плавность движений (MEMC) и VRR</h4>
      10-кадровое FIFO-опережение с определением темпа аниме <code>1s / 2s / 3s</code>, скачиваемая нейросеть <strong>RIFE v4.22-lite</strong> и двунаправленный оптический поток <strong>OpenCV DIS L5–L2</strong> (<code>×2 / 60 к/с / Макс. Гц</code>), шторка <strong>«До / После»</strong> и адаптивная синхронизация <strong>LTPO ARR / VRR / LFC</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Цвет, HDR10 / Dolby Vision и 3D</h4>
      Аппаратный 10-битный <strong>HDR10</strong>, <strong>HDR10+</strong>, <strong>HLG</strong> и <strong>Dolby Vision</strong> (включая тонмаппинг Profile 7 / 8 <code>BT.2390</code>), 7 профилей цвета (включая <code>День</code>) + 5 слайдеров, <strong>3D SBS / TAB / Full-SBS</strong> и асинхронная подсветка <strong>Ambient Glow</strong> <code>64×36</code>.
    </td>
    <td width="50%" valign="top">
      <h4>Оптика, темы и Центр ИИ</h4>
      Три единых графических стиля — <strong>Жидкое стекло</strong> (AGSL на Android 13+), адаптивное <strong>матовое акриловое стекло</strong> и безобводочный матовый <strong>Плоский (Flat)</strong> — в Светлом, Тёмном и AMOLED режимах с выразительными палитрами и разделом <strong>«Нейросети и модели»</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Студийный Звук+ и 10-полосный EQ</h4>
      32-битный <code>PCM_FLOAT</code>, откалиброванный <strong>10-полосный эквалайзер ISO</strong> (9 пресетов), бинауральный <strong>MIT KEMAR HRTF</strong> 5.1/7.1, расширение стерео, <strong>XTC</strong> для динамиков, реставрация ВЧ <strong>NovaSR</strong>, автогромкость <strong>LUFS</strong>, плавный <strong>WSOLA</strong> 2×, <strong>FFmpeg</strong> TrueHD/DTS-HD MA, синхронизация Bluetooth LE Audio и усиление до 300%.
    </td>
    <td width="50%" valign="top">
      <h4>Субтитры, перевод и ИИ-озвучка</h4>
      Нативный <strong>libass 0.17.5</strong> (ASS/SSA + шрифты из MKV), графические PGS/VobSub/DVB, кириллический шрифт <code>Жирный кино</code>, двойные субтитры, перевод по нажатию и экспорт в Anki, офлайновый перевод <strong>OPUS-MT EN↔RU</strong>, авто-синхронизация <strong>Silero VAD v5</strong> и озвучка с автоподбором пола по голосу оригинала (<strong>Utrobin VITS RU</strong>, <strong>Kokoro-82M</strong>, <strong>KittenTTS</strong>, системный TTS).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Умный пропуск и комфорт просмотра</h4>
      Пропуск опенингов, повторов и титров (главы, опциональные онлайн-таймкоды, аудио Chroma FFT и визуальный <strong>MobileNetV4</strong>), профили на папку/сериал, бэкап и восстановление настроек в JSON, карточка «Следующая серия», Ночной режим, режим «Только звук», видео-закладки, звуковая волна <code>18 dp</code>, таймеры сна <code>90</code>/<code>120</code> мин и горячие клавиши.
    </td>
    <td width="50%" valign="top">
      <h4>Сеть, медиасерверы и P2P</h4>
      Прямой стриминг по <strong>SMB v2/v3</strong>, <strong>WebDAV</strong>, <strong>FTP/FTPS</strong> и <strong>SFTP</strong> (TOFU), синхронизация прогресса с <strong>Jellyfin / Emby / Plex</strong>, OAuth-скробблинг <strong>AniList / MAL / Shikimori / Trakt</strong>, офлайн-кэш серий и встроенный 16 КБ ELF движок <strong>Rust P2P</strong> (<code>librqbit</code>) + <strong>TorrServer</strong> в GitHub Community Edition.
    </td>
  </tr>
</table>

---

## Загрузка и проверка целостности

Устанавливайте и автоматически обновляйте Negai через **[Obtainium](https://github.com/ImranR98/Obtainium)** (нажмите бейдж выше или добавьте `https://github.com/Poison5820/Negai`) либо скачайте подписанный APK под архитектуру вашего процессора:

| Файл (`app.negai.player`) | Точный размер | Контрольная сумма SHA-256 |
| :--- | :--- | :--- |
| [**`negai-arm64-v8a.apk`**](https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-arm64-v8a.apk)<br /><sub><code>arm64-v8a</code> · рекомендуется</sub> | `21 954 943 Б`<br /><sub><code>20.9 MiB</code> / <code>22.0 МБ</code></sub> | <sub><code>a29850aa1e7a5a840c3f480236dd7cc7d458743f585493adc29c0646df64f3fb</code></sub><br /><sub>Проверка: <a href="https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-arm64-v8a.apk.sha256"><code>.sha256</code></a></sub> |
| [**`negai-armeabi-v7a.apk`**](https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-armeabi-v7a.apk)<br /><sub><code>armeabi-v7a</code> · 32-битный ARM</sub> | `20 393 651 Б`<br /><sub><code>19.5 MiB</code> / <code>20.4 МБ</code></sub> | <sub><code>b8a698f68a0d5a111a1892d6b4f89de2e5e6dfc405bc3df5df5509d69531d8a0</code></sub><br /><sub>Проверка: <a href="https://github.com/Poison5820/Negai/releases/download/v6.0.0/negai-armeabi-v7a.apk.sha256"><code>.sha256</code></a></sub> |

- **Постоянные ссылки на последний релиз**: [`negai-arm64-v8a.apk` (Latest)](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) · [`negai-armeabi-v7a.apk` (Latest)](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) · [Все релизы на GitHub](https://github.com/Poison5820/Negai/releases)
- **Требования**: Android 8.0+ (`API 26+`); Android 10+ (`API 29+`) для нативного zero-copy конвейера Vulkan 1.1; Android 13+ (`API 33+`) для AGSL-преломления «Жидкого стекла». Все нативные библиотеки `.so` выровнены под **страницы памяти 16 КБ**.

---

## Технический справочник

<details>
<summary><strong>Архитектура GPU Compute и конвейера воспроизведения</strong></summary>

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                        Слой UI (Jetpack Compose)                           │
│   Плоский (Flat) · Матовое стекло · Жидкое стекло (120+ Гц Adaptive)       │
│   Библиотека · Папки серий · P2P и NAS · Центр ИИ · HUD и меню плеера      │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
┌─────────────────────────────────────▼──────────────────────────────────────┐
│                      NegaiViewModel и контроллеры                          │
│   PlaybackRuntimeState · PlayerSettings · TorrentsController · SmartSkip   │
└───────────────────┬───────────────────────────────────┬────────────────────┘
                    │                                   │
┌───────────────────▼────────────────────┐  ┌───────────▼────────────────────┐
│     Media3 / ExoPlayer + GPU/DSP       │  │    Хранилище и сетевой стек    │
│ · Vulkan 1.1 NDK / SPIR-V (Zero-Copy)  │  │ · DataStore + бэкап JSON       │
│ · OpenGL ES 3.1 FP16 / Direct HWC HDR  │  │ · Room история и защита смен   │
│ · ArtCNN · SGSR · Anime4K · FSR · MEMC │  │ · 120+ языков и парсер сабов   │
│ · BDAV .m2ts · FFmpeg · KEMAR HRTF DSP │  │ · Rust P2P / TorrServer / DoH  │
└────────────────────────────────────────┘  └────────────────────────────────┘
```

- **Нативный Zero-Copy Vulkan 1.1 (`NDK 27 / C++20 / SPIR-V`)**: кадры SDR, HDR10/HDR10+/HLG и 3D поступают в Vulkan напрямую через `AImageReader` / `AHardwareBuffer` (`VkSamplerYcbcrConversion`), выводятся в 10-битный PQ/HLG swapchain или через тонмаппинг `ITU-R BT.2390` в SDR и синхронизируются по `VK_GOOGLE_display_timing`. Переключение `Авто / Vulkan 1.1 / OpenGL ES 3.1` работает на лету с безопасным резервированием.
- **Диагностика**: живой монитор `Stream HUD` (бэкенд compute, декодируемый и выходной FPS, герцовка экрана и множитель VRR, внутреннее разрешение, время GPU в `мс`, скорость сети и буфер) и **15-этапный аппаратный бенчмарк видео и UI** с экспортом отчёта в JSON/Markdown.

</details>

<details>
<summary><strong>Форматы, HDR-стандарты и пресеты 10-полосного эквалайзера</strong></summary>

- **Кодеки и контейнеры**: аппаратный приоритет для `H.264`, `HEVC Main10`, `VP9`, `AV1` (`Авто / HW+ / SW`), защита `Hi10P`, собственный 192-байтный демультиплексор **Blu-ray BDAV (`.m2ts` / `.ts`)** с PGS-субтитрами, `.mkv`, `.mp4`, `.mov`, `.webm`, `.avi`, HLS `.m3u8`, DASH `.mpd` и **3D SBS / TAB / Full-SBS**.
- **HDR и цвет**: нативные `HDR10`, `HDR10+` (`KEY_HDR10_PLUS_INFO`), `HLG` (`arib-std-b67`) и `Dolby Vision` (Profile 5 / Profile 7 и 8 `BT.2390` / Profile 10 AV1) в режиме `COLOR_MODE_HDR` без принудительного задирания системной яркости.
- **Аудио и многоканал**: 32-битный тракт с `FFmpeg` (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`, `Vorbis`), автоподключение внешних дорожек (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) на 120+ языках и плавный `WSOLA` для ускорения.
- **10-полосный эквалайзер ISO (`31 Гц – 16 кГц`)**: 9 акустически откалиброванных пресетов — `Ровный`, `Динамики`, `Диалоги`, `Кино`, `Аниме`, `Глубокий бас`, `Мягкий`, `Чёткость` и `Пользовательский` — с мгновенным A/B-обходом.

</details>

<details>
<summary><strong>Каталог докачиваемых ИИ-моделей (проверка SHA-256 · Negai-Models)</strong></summary>

Тяжёлые веса не раздувают APK (`0 Б` до установки) и загружаются по желанию с проверкой SHA-256 и резервным зеркалом. Встроенной остаётся только сверхкомпактная нейросеть `ArtCNN C4F16` (24 КБ).

| Пакет модели | Категория | Размер | Поставка | Лицензия |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCNN C4F16** (`artcnn_c4f16_fp16.bin`) | Апскейл видео | `24 КБ` | Встроен | MIT |
| **RIFE v4.22-lite** (`negai_rife_v422_lite_fp16.bin`) | Плавность (MEMC) | `9.28 МБ` | По запросу / импорт `.bin` | MIT |
| **NovaSR** (`novasr.onnx`) | Реставрация ВЧ звука | `0.22 МБ` | По запросу | Apache-2.0 |
| **Silero VAD v5** (`silero_vad_16k_op15.onnx`) | Авто-синхронизация речи | `1.19 МБ` | По запросу | MIT |
| **MobileNetV4-Conv-Small** (`mobilenetv4_conv_small_int8`) | Визуальный Smart Skip и превью | `3.75 МБ` | По запросу | Apache-2.0 |
| **OPUS-MT EN→RU INT8** (`opus_mt_en_ru_int8`) | Офлайн-перевод | `108.67 МБ` | По запросу | Apache-2.0 / CC-BY-4.0 |
| **OPUS-MT RU→EN INT8** (`opus_mt_ru_en_int8`) | Офлайн-перевод | `108.93 МБ` | По запросу | Apache-2.0 / CC-BY-4.0 |
| **Utrobin VITS RU** (`utrobin_ru_vits_low.onnx`) | Русская нейро-озвучка | `48.49 МБ` | По запросу | Apache-2.0 |
| **KittenTTS v0.8 Nano** (`kitten_tts_v08_nano_en`) | Английская озвучка (8 голосов) | `57.26 МБ` | По запросу | Apache-2.0 |
| **Kokoro-82M v1.0 INT8** (`kokoro_v1_int8_en`) | Студийная английская озвучка (5 голосов) | `90.57 МБ` | По запросу | Apache-2.0 |

</details>

<details>
<summary><strong>Сравнение редакций — GitHub Community и Google Play Store</strong></summary>

| Возможность | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`) |
| :--- | :--- | :--- |
| **Канал распространения** | GitHub Releases и Obtainium | Google Play Store |
| **Ядро 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` плеера** | Включено | Включено |
| **120+ языков мира и автоподбор внешних дорожек** | Включено | Включено |
| **Negai Premium (`HQ/Ultra` апскейл, `60/Макс Гц` MEMC, `BWE` звук, стеклянные темы, палитры и профили папок)** | Разблокированы сразу | Разовая покупка **Negai Premium** через Google Play Billing |
| **Встроенный Rust P2P-движок и каталог индексаторов** | Включён (с настройкой и своими API) | Исключён по правилам Google Play (только пользовательские адреса) |
| **Реклама и трекеры аналитики** | Отсутствуют | Отсутствуют |

</details>

<details>
<summary><strong>Приватность, лицензия и открытые компоненты</strong></summary>

- **Negai Player (Phosphene Software)**: Проприетарное программное обеспечение с закрытым исходным кодом. Copyright © 2026 Phosphene Software / Negai Player. Все права защищены. Публичный репозиторий используется для публикации официальных сборок, приёма обращений и уведомлений об открытых лицензиях. См. [`LICENSE`](LICENSE), [`PRIVACY.md`](PRIVACY.md) и [Политику конфиденциальности (веб)](https://phosphene-software.github.io/negai/privacy/).
- **Anime4K (MIT License)**: Шейдеры реконструкции линий аниме на базе [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). См. [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 (MIT License)**: Компактная нейросеть 2× масштабирования аниме из [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). См. [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **AMD FidelityFX Optical Flow и Super Resolution 1.0 (MIT License)**: Статистика сцен и эллиптический пространственный апскейлер (`EASU + RCAS`) на базе [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). См. [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Пирамидальный оптический поток Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) из [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). См. [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Однопроходный мобильный направленный апскейлер на базе [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). См. [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Архитектура нейросетевой интерполяции кадров на базе [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) и [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research &amp; Zhewei Huang). Конвертированные веса (`negai_rife_v422_lite_fp16.bin`) распространяются по лицензии MIT через [Poison5820/Negai](https://github.com/Poison5820/Negai) / [Negai-Models](https://github.com/Poison5820/Negai-Models). См. [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **MIT KEMAR HRTF (MIT License)**: Бинауральные импульсные характеристики на базе [MIT Media Lab KEMAR HRTF](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner &amp; Keith Martin). См. [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Многоканальное программное декодирование звука через расширение AndroidX Media3 без GPL-модулей. См. [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Нативный рендерер разметки и тайпсеттинга субтитров ASS/SSA (`libass 0.17.5`). См. [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Единый 16 КБ-выровненный движок нейросетевого инференса (`onnxruntime-android 1.23.2`). См. [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Движок растеризации глифов (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. См. [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: Движок сложного шейпинга OpenType (`harfbuzz 15.2.0`). См. [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) и Unicode BidiBrackets**: Реализация Unicode Bidirectional Algorithm (`SheenBidi v2.9.0`) с таблицей скобок из Unicode `BidiBrackets.txt` (Unicode License v3). См. [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Мультимедийный стек воспроизведения от Google LLC.
- **AndroidLiquidGlass (Backdrop и Capsule, Apache License 2.0)**: Физическое преломление стеклянных поверхностей и непрерывная геометрия капсул от [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Клиент сетевых папок SMB2/SMB3 (`com.hierynomus:smbj`). См. [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, лицензия типа MIT)**: Криптографические примитивы для SMB2/SMB3 NTLM/AES-GCM. См. [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Клиент FTP/FTPS (`commons-net`). См. [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: Клиент SSH2/SFTP (`com.github.mwiede:jsch`). См. [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Встроенный последовательный BitTorrent-движок на Rust (только в сборке GitHub). См. [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
- **rust-glass (MIT OR Apache-2.0)**: Референс оптической шейдерной модели жидкого стекла для Android 13+. См. [`licenses/LICENSE_RUST_GLASS.txt`](licenses/LICENSE_RUST_GLASS.txt).
- **Silero VAD v5 (MIT License)**: Опциональная модель определения речи для авто-синхронизации субтитров. См. [`licenses/LICENSE_SILERO_VAD.txt`](licenses/LICENSE_SILERO_VAD.txt).
- **KittenTTS v0.8 Nano (Apache License 2.0)**: Опциональная компактная англоязычная нейро-озвучка на 8 голосов. См. [`licenses/LICENSE_KITTENTTS.txt`](licenses/LICENSE_KITTENTTS.txt).
- **OPUS-MT EN↔RU (Apache-2.0 / CC-BY-4.0)**: Опциональные локальные пакеты офлайн-перевода субтитров. См. [`licenses/LICENSE_OPUS_MT.txt`](licenses/LICENSE_OPUS_MT.txt).
- **MobileNetV4-Conv-Small (Apache License 2.0)**: Опциональная модель визуальных признаков для Smart Skip и оценки превью. См. [`licenses/LICENSE_MOBILENETV4.txt`](licenses/LICENSE_MOBILENETV4.txt).
- **Kokoro-82M v1.0 INT8 (Apache License 2.0)**: Опциональная студийная англоязычная нейро-озвучка на 5 голосов. См. [`licenses/LICENSE_KOKORO.txt`](licenses/LICENSE_KOKORO.txt).
- **Utrobin VITS RU (Apache License 2.0)**: Опциональная русская нейро-озвучка субтитров. См. [`licenses/LICENSE_UTROBIN_VITS.txt`](licenses/LICENSE_UTROBIN_VITS.txt).
- **NovaSR (Apache License 2.0)**: Опциональная лёгкая нейросеть реставрации высоких частот звука. См. [`licenses/LICENSE_NOVASR.txt`](licenses/LICENSE_NOVASR.txt).

</details>

---

<div align="center">
  <sub>
    Разработано студией <strong>Phosphene Software</strong> &nbsp;·&nbsp;
    <a href="https://github.com/Poison5820/Negai/releases">Релизы</a> &nbsp;·&nbsp;
    <a href="https://github.com/Poison5820/Negai/issues">Сообщить о проблеме</a> &nbsp;·&nbsp;
    <a href="PRIVACY.md">PRIVACY.md</a> &nbsp;·&nbsp;
    <a href="https://phosphene-software.github.io/negai/privacy/">Политика конфиденциальности</a> &nbsp;·&nbsp;
    <a href="LICENSE">Лицензия</a>
  </sub>
</div>
