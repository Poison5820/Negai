<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="Negai — аппаратный 4K видеоплеер для аниме и кино на Android" width="100%" />
  </picture>

  <br /><br />

  <p>
    <a href="README.md">English</a> &nbsp;·&nbsp; <strong><a href="README.ru.md">Русский</a></strong>
  </p>

  <p>
    <strong>Аппаратный 4K-видеоплеер для Android, созданный для ценителей аниме и кино — без рекламы и трекеров.</strong>
  </p>

  <p>
    <a href="#галерея-интерфейса">Галерея</a> &nbsp;·&nbsp;
    <a href="#основные-возможности">Возможности</a> &nbsp;·&nbsp;
    <a href="#загрузка-и-проверка-целостности">Загрузка</a> &nbsp;·&nbsp;
    <a href="#технический-справочник">Справочник</a>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/meta-badges-ru-dark.svg" />
        <source media="(prefers-color-scheme: light)" srcset="assets/meta-badges-ru-light.svg" />
        <img src="assets/meta-badges-ru-dark.svg" alt="Android 8.0+ · Vulkan 1.1 · GLES 3.1 · Страницы 16 КБ · Без рекламы и трекинга" height="34" />
      </picture>
    </a>
  </p>

  <p>
    <a href="https://github.com/Poison5820/Negai/releases/latest"><img src="https://img.shields.io/github/v/release/Poison5820/Negai?style=flat-square&amp;label=%D1%80%D0%B5%D0%BB%D0%B8%D0%B7&amp;color=e83e8c&amp;labelColor=181822" alt="Последний релиз на GitHub" height="20" /></a>&nbsp;
    <a href="https://github.com/Poison5820/Negai/releases"><img src="https://img.shields.io/github/downloads/Poison5820/Negai/total?style=flat-square&amp;label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&amp;color=38bdf8&amp;labelColor=181822" alt="Всего скачиваний на GitHub" height="20" /></a>
  </p>

  <p>
    <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai"><img src="assets/badge_obtainium.png" alt="Скачать через Obtainium" width="160" height="48" /></a>&#160;&#160;<a href="https://github.com/Poison5820/Negai/releases/latest"><img src="assets/badge_download_ru.svg" alt="Скачать APK из последнего релиза" width="160" height="48" /></a>
  </p>
</div>

---

## Галерея интерфейса

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/player-hud-ru-v2.png"><img src="assets/screenshots/player-hud-ru-v2.png" alt="Жидкое стекло в плеере Negai Precision Studio" width="100%" /></a><br />
      <sub><strong>HUD плеера Precision Studio</strong> — полноразмерное Жидкое стекло без задержек, единый лоток MEMC и <code>A4K · Чёткий</code>, Ambient Glow и минималистичная волна <code>10 dp</code></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/player-drawer-eq-ru-v2.png"><img src="assets/screenshots/player-drawer-eq-ru-v2.png" alt="Боковое меню плеера Negai с 10-полосным эквалайзером" width="100%" /></a><br />
      <sub><strong>10-полосный эквалайзер в стиле Poweramp</strong> — вертикальный Преамп, сброс в <code>0 дБ</code> по двойному тапу, свои пресеты, привязка к устройствам вывода и Авто-запас</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="assets/screenshots/themes-triptych-ru-v2.png"><img src="assets/screenshots/themes-triptych-ru-v2.png" alt="Сравнение материалов плеера Negai: Плоский, Минеральное матовое и Жидкое стекло" width="100%" /></a><br />
  <sub><strong>Три единых материала на одном живом кадре</strong> — непрозрачный <strong>Плоский</strong>, калиброванное <strong>Минеральное матовое</strong> и <strong>Жидкое стекло</strong> без задержек</sub>
</p>

<p align="center">
  <a href="assets/screenshots/split-compare-upscale-sol-v4.png"><img src="assets/screenshots/split-compare-upscale-sol-v4.png" alt="Шторка До / После в реальном времени: оригинал 540p против ArtCNN C4F16 (1080p) с 2x лупой" width="100%" /></a><br />
  <sub><strong>Живая шторка «До / После» (<code>540p → 1080p</code>)</strong> — сравнение встроенной нейросети <strong>ArtCNN C4F16</strong> (24 КБ, 2×) в compute-конвейере Vulkan 1.1 с честной <code>2×</code> попиксельной лупой (<em>Sol Levante</em>, CC-BY 4.0)</sub>
</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/library-amoled-ru.png"><img src="assets/screenshots/library-amoled-ru.png" alt="Библиотека Negai в режиме AMOLED" width="100%" /></a><br />
      <sub><strong>Библиотека AMOLED</strong> — архитектурные карточки со скосами, лаконичный нижний док и табличные счётчики</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/palettes-library-3t-eq-ru.png"><img src="assets/screenshots/palettes-library-3t-eq-ru.png" alt="Адаптивные цветовые палитры библиотеки Negai: Сакура, Янтарь, Океан" width="100%" /></a><br />
      <sub><strong>Адаптивные цветовые палитры</strong> — диагональное сравнение тем Сакура, Янтарь и Океан с тонировкой поверхностей</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="assets/screenshots/ai-hub-ru.png"><img src="assets/screenshots/ai-hub-ru.png" alt="Раздел Нейросети и модели в Negai" width="100%" /></a><br />
      <sub><strong>Нейросети и модели</strong> — учёт места по категориям, наборы в одно нажатие, проверка SHA-256 и встроенная ArtCNN (75 КБ, 3 варианта)</sub>
    </td>
  </tr>
</table>

---

## Основные возможности

Неиспользуемые эффекты полностью обходятся на CPU, GPU и в аудиоконвейере — батарея и отзывчивость интерфейса не страдают.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Апскейл и постобработка</h4>
      <ul>
        <li>Нативный zero-copy конвейер <strong>Vulkan 1.1 SPIR-V</strong> и <strong>GLES 3.1 FP16</strong></li>
        <li>Встроенная нейросеть <strong>ArtCNN C4F16 / DN / DS</strong> (2× Стандарт, Шумодав и Шумодав+), <strong>Anime4K v4</strong>, <strong>AMD FSR 1.0</strong> и <strong>Qualcomm SGSR v1</strong></li>
        <li><strong>16-битный дебандинг</strong>, резкость CAS, зерно плёнки, подавление ореолов, автокадрирование и детектор стиля</li>
        <li>Шторка <strong>«До / После»</strong>, точный шаг <strong><code>−1к / +1к</code></strong>, ручной выбор пропорций и зеркальное отражение видео</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Плавность движений (MEMC) и VRR</h4>
      <ul>
        <li>10-кадровое FIFO-опережение с определением темпа аниме <code>1s / 2s / 3s</code></li>
        <li>Скачиваемые нейросети <strong>RIFE v4.25-lite</strong> (по умолчанию) и <strong>RIFE v4.26</strong>, а также двунаправленный оптический поток <strong>OpenCV DIS</strong></li>
        <li>Профили контента <code>Авто / Аниме / Кино</code> и цели <code>×2 / 60 к/с / Макс. Гц</code></li>
        <li>Адаптивная синхронизация частоты экрана <strong>LTPO ARR / VRR / LFC</strong></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Цвет, HDR10 / Dolby Vision и 3D</h4>
      <ul>
        <li>Аппаратный 10-битный <strong>HDR10</strong>, <strong>HDR10+</strong>, <strong>HLG</strong> и <strong>Dolby Vision</strong> (включая Profile 7/8 <code>BT.2390</code>)</li>
        <li>Опциональное <strong>динамическое определение пика HDR на GPU</strong> (<code>BT.2390</code> + мягкое сжатие охвата)</li>
        <li>7 откалиброванных профилей цвета (включая <code>День</code>), 5 ползунков и режимы <strong>3D SBS / TAB / Full-SBS</strong></li>
        <li>Асинхронная фоновая подсветка <strong>Ambient Glow</strong> <code>64×36</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Интерфейс, оптика и Центр ИИ</h4>
      <ul>
        <li>Единооконное <strong>Жидкое стекло</strong> (AGSL), <strong>Минеральное матовое</strong> и непрозрачный <strong>Плоский</strong> для карточек и микро-бейджей</li>
        <li>Глобальная кнопка <strong>«Продолжить»</strong> в «Папках», Библиотека со скосами и плеер <strong>Precision Studio</strong> (<code>8/6 dp</code>)</li>
        <li>Меню плеера на 8 вкладок (открывается на «Видео»), <strong>«Панели HUD без фона»</strong> и раздел <strong>«Нейросети и модели»</strong></li>
        <li>Ускоренный холодный запуск за счёт <strong>Baseline Profiles</strong> и сжатых ресурсов (<code>isShrinkResources</code>)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Студийный Звук+ и Эквалайзер</h4>
      <ul>
        <li>32-битный <code>PCM_FLOAT</code>, <strong>10-полосный ISO EQ</strong>, вертикальный <strong>Преамп</strong>, сброс <code>0 дБ</code> по двойному тапу и привязка к устройствам вывода</li>
        <li>Выравнивание громкости <strong>ReplayGain / R128</strong> (Трек / Альбом + лимитер) и <strong>ITU-R LUFS</strong></li>
        <li>Бинауральный <strong>MIT KEMAR HRTF</strong> 5.1/7.1, <strong>BS2B</strong> для наушников, расширение стерео и <strong>XTC</strong> для динамиков</li>
        <li>Фазовый вокодер <strong>Signalsmith Stretch</strong> и <strong>WSOLA</strong>, реставрация ВЧ <strong>NovaSR</strong>, <strong>FFmpeg</strong> TrueHD/DTS-HD MA и буст до 300%</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Субтитры, перевод и ИИ-озвучка</h4>
      <ul>
        <li>Нативный <strong>libass 0.17.5</strong> (AArch64 NEON ASM + <strong>SheenBidi v3.1.0</strong> + шрифты MKV), PGS/VobSub/DVB и двойные субтитры</li>
        <li>Интерактивный <strong>транскрипт субтитров</strong> с переходом по нажатию и <strong>«Стиль реплик ASS»</strong></li>
        <li>Перевод по слову с экспортом в <strong>Anki</strong>, офлайн-перевод <strong>OPUS-MT EN↔RU и JA→EN</strong> и авто-синхронизация <strong>Silero VAD v6.3</strong></li>
        <li>Нейро-озвучка с подбором голоса (<strong>Utrobin VITS RU High</strong>, <strong>Kokoro-82M</strong> + <strong>Misaki</strong>, <strong>KittenTTS</strong>, системный TTS)</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Умный пропуск и комфорт просмотра</h4>
      <ul>
        <li>Пропуск опенингов, повторов и титров: главы, онлайн-таймкоды, Chroma FFT и <strong>MobileNetV4</strong></li>
        <li>Профили на папку/сериал, бэкап настроек в JSON, «Следующая серия» и видео-закладки</li>
        <li>Минималистичная логарифмическая <strong>звуковая волна <code>10 dp</code></strong> и режим «Только звук»</li>
        <li>Ночной режим, таймеры сна (<code>90 / 120 мин</code>) и управление с клавиатуры/мыши</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Сеть, медиасерверы и P2P</h4>
      <ul>
        <li>Прямой стриминг по <strong>SMB v2/v3</strong>, <strong>WebDAV</strong>, <strong>FTP/FTPS</strong> и <strong>SFTP</strong> (TOFU)</li>
        <li>Синхронизация прогресса с <strong>Jellyfin / Emby / Plex</strong> и офлайн-кэш серий</li>
        <li>OAuth-скробблинг для <strong>AniList / MAL / Shikimori / Trakt</strong></li>
        <li>16 КБ-выровненный <strong>Rust P2P</strong> (<code>librqbit</code>) + <strong>TorrServer</strong> в GitHub Community Edition</li>
      </ul>
    </td>
  </tr>
</table>

---

## Загрузка и проверка целостности

> [!TIP]
> Устанавливайте и обновляйте Negai автоматически через **[Obtainium](https://github.com/ImranR98/Obtainium)** (`https://github.com/Poison5820/Negai`). Все официальные сборки `app.negai.player` подписаны постоянным сертификатом Phosphene Software, указанным ниже.

- **Постоянный сертификат подписи APK (`SHA-256`)**: `25014c9151ce77586bb5fab69da3f13a0a13dfe65044fd138f93ec63a0128c16`
- **Постоянные ссылки на последний релиз**: [`negai-arm64-v8a.apk` (Рекомендуется · 64-бит)](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) &nbsp;·&nbsp; [`negai-armeabi-v7a.apk` (32-битный ARM)](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) &nbsp;·&nbsp; [Все релизы на GitHub](https://github.com/Poison5820/Negai/releases)
- **Google Play Store (`com.negai.player`)**: версия для маркета пока недоступна публично (проходит закрытое тестирование). Актуальные подписанные сборки доступны в GitHub Releases и через Obtainium.
- **Требования**: Android 8.0+ (`API 26+`); Android 10+ (`API 29+`) для нативного zero-copy конвейера Vulkan 1.1; Android 13+ (`API 33+`) для AGSL-преломления «Жидкого стекла». Все нативные библиотеки `.so` выровнены под **страницы памяти 16 КБ**.

<details>
<summary><strong>Проверка целостности APK (<code>SHA-256</code>)</strong></summary>

| Файл (`app.negai.player`) | Архитектура | Файл контрольной суммы |
| :--- | :--- | :--- |
| [**`negai-arm64-v8a.apk`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) | `arm64-v8a` · рекомендуется (64-бит) | [**`negai-arm64-v8a.apk.sha256`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk.sha256) |
| [**`negai-armeabi-v7a.apk`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) | `armeabi-v7a` · 32-битный ARM | [**`negai-armeabi-v7a.apk.sha256`**](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk.sha256) |

Точные размеры файлов и контрольные суммы каждого релиза публикуются на странице [**последнего релиза на GitHub**](https://github.com/Poison5820/Negai/releases/latest).

</details>

---

## Технический справочник

<details>
<summary><strong>Архитектура GPU Compute и конвейера воспроизведения</strong></summary>

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                        Слой UI (Jetpack Compose)                           │
│   Плоский · Минеральное матовое · Жидкое стекло (0-Lag в едином окне)      │
│   Библиотека · Папки · P2P и NAS · Центр ИИ · HUD плеера Precision Studio  │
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
│ · ArtCNN · SGSR · Anime4K · FSR · MEMC │  │ · Автовыбор дорожек и сабов    │
│ · BDAV .m2ts · FFmpeg · KEMAR HRTF DSP │  │ · Rust P2P / TorrServer / DoH  │
└────────────────────────────────────────┘  └────────────────────────────────┘
```

- **Нативный Zero-Copy Vulkan 1.1 (`NDK 30 / C++20 / SPIR-V`)**: кадры SDR, HDR10/HDR10+/HLG и 3D поступают в Vulkan напрямую через `AImageReader` / `AHardwareBuffer` (`VkSamplerYcbcrConversion`). Стеклянные темы работают в едином окне `TextureView` с истинной нулевой задержкой преломления в полном разрешении, а Плоская тема, нативный 10-битный PQ/HLG HDR и Dolby Vision выводятся напрямую на `SurfaceView` с синхронизацией `VK_GOOGLE_display_timing`.
- **Диагностика**: живой монитор `Инфо потока` (тип поверхности и compute-бэкенд, декодируемый и выходной FPS, герцовка и VRR, разрешение шейдеров, время GPU в `мс`, активные модули Audio DSP, скорость сети и буфер) и **15-этапный аппаратный бенчмарк видео и UI** с экспортом в JSON/Markdown.

</details>

<details>
<summary><strong>Форматы, HDR-стандарты и 10-полосный эквалайзер</strong></summary>

- **Кодеки и контейнеры**: аппаратный приоритет для `H.264`, `HEVC Main10`, `VP9`, `AV1` (`Авто / HW+ / SW`), защита `Hi10P`, собственный 192-байтный демультиплексор **Blu-ray BDAV (`.m2ts` / `.ts`)** с PGS-субтитрами, `.mkv`, `.mp4`, `.mov`, `.webm`, `.avi`, HLS `.m3u8`, DASH `.mpd` и **3D SBS / TAB / Full-SBS**.
- **HDR и цвет**: нативные `HDR10`, `HDR10+` (`KEY_HDR10_PLUS_INFO`), `HLG` (`arib-std-b67`) и `Dolby Vision` (Profile 5 / Profile 7 и 8 `BT.2390` / Profile 10 AV1) в режиме `COLOR_MODE_HDR` без принудительного задирания системной яркости.
- **Аудио и многоканал**: 32-битный тракт с `FFmpeg` (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`, `Vorbis`), автоподключение внешних дорожек (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) с автовыбором языка дорожек по ISO-кодам (130+ кодов), **ReplayGain / R128**, **BS2B** для наушников и ускорение через **Signalsmith Stretch** / **WSOLA**.
- **10-полосный эквалайзер ISO в стиле Poweramp (`31 Гц – 16 кГц`)**: 9 акустически откалиброванных пресетов (`Ровный`, `Динамики`, `Диалоги`, `Кино`, `Аниме`, `Глубокий бас`, `Мягкий`, `Чёткость`, `Пользовательский`), отдельный вертикальный **Преамп** (`-12..+12 дБ`), сброс любой полосы в `0.0 дБ` по двойному нажатию, сохранение своих пресетов, автопривязка к устройствам вывода (Динамик, Проводные, Bluetooth, USB DAC), Авто-запас громкости и мгновенный A/B-обход. Дополнительно: **параметрический эквалайзер** с интерактивной кривой и 300 встроенными офлайн-профилями наушников **AutoEQ** (импорт/экспорт EqualizerAPO `.txt`) и **True-Peak лимитер** с упреждением (`-0.3` / `-1.0 dBTP` / выкл.).

</details>

<details>
<summary><strong>Каталог докачиваемых ИИ-моделей (проверка SHA-256 · Negai-Models)</strong></summary>

Тяжёлые веса не раздувают APK (`0 Б` до установки) и загружаются по желанию с проверкой SHA-256. Все файлы лежат в [релизах Negai-Models](https://github.com/Poison5820/Negai-Models/releases); полный список с точными размерами и хешами — в [README Negai-Models](https://github.com/Poison5820/Negai-Models#readme). Встроенными остаются только сверхкомпактные веса `ArtCNN C4F16 / DN / DS` (`75 КБ`, 3 варианта).

| Пакет модели | Категория | Размер | Поставка | Лицензия |
| :--- | :--- | :--- | :--- | :--- |
| **ArtCNN C4F16 / DN / DS** (`artcnn_c4f16{,_dn,_ds}_fp16.bin`) | Апскейл видео (Стандарт / Шумодав / Шумодав+) | `75 КБ (3 варианта)` | Встроен | MIT |
| **RIFE v4.25-lite** (`negai_rife_v425_lite_fp16.bin`) | Плавность (MEMC) · по умолчанию | `10.73 МиБ` | По запросу / импорт `.bin` | MIT |
| **RIFE v4.26** (`negai_rife_v426_fp16.bin`) | Плавность (MEMC) · макс. чистота | `10.81 МиБ` | По запросу / импорт `.bin` | MIT |
| **NovaSR** (`novasr.onnx`) | Реставрация ВЧ звука | `0.22 МиБ` | По запросу | Apache-2.0 |
| **Silero VAD v6.3** (`silero_vad_16k_op15.onnx`) | Авто-синхронизация речи | `1.19 МиБ` | По запросу | MIT |
| **MobileNetV4-Conv-Small** (`mobilenetv4_conv_small_int8.onnx`) | Визуальный Smart Skip и превью | `3.75 МиБ` | По запросу | Apache-2.0 |
| **OPUS-MT EN→RU INT8** (`opus_en_ru_encoder_int8.onnx` + `opus_en_ru_decoder_merged_int8.onnx` + `opus_en_ru_vocab.json` + `opus_en_ru_sp_pieces.json`) | Офлайн-перевод | `108.67 МиБ` | По запросу | Apache-2.0 |
| **OPUS-MT RU→EN INT8** (`opus_ru_en_encoder_int8.onnx` + `opus_ru_en_decoder_merged_int8.onnx` + `opus_ru_en_vocab.json` + `opus_ru_en_sp_pieces.json`) | Офлайн-перевод | `108.93 МиБ` | По запросу | CC-BY-4.0 |
| **OPUS-MT JA→EN INT8** (`opus_ja_en_encoder_int8.onnx` + `opus_ja_en_decoder_merged_int8.onnx` + `opus_ja_en_vocab.json` + `opus_ja_en_sp_pieces.json`) | Офлайн-перевод | `135.07 МиБ` | По запросу | Apache-2.0 |
| **Utrobin VITS RU High** (`utrobin_ru_vits_high.onnx` + `utrobin_ru_vits_vocab.json`) | Русская нейро-озвучка | `120.93 МиБ` | По запросу | Apache-2.0 |
| **KittenTTS v0.8 Nano** (`kitten_tts_nano_v0_8.onnx` + `kitten_tts_v0_8_voices.npz`) | Английская озвучка (8 голосов) | `57.26 МиБ` | По запросу | Apache-2.0 |
| **Kokoro-82M v1.0 INT8** (`kokoro_v1_model_quantized.onnx` + 5 голосов `kokoro_v1_{af_heart,af_bella,am_adam,bf_emma,bm_george}.bin`) | Студийная английская озвучка (5 голосов) | `90.57 МиБ` | По запросу | Apache-2.0 |

</details>

<details>
<summary><strong>Сравнение редакций — GitHub Community и Google Play Store (пока недоступна)</strong></summary>

> **Примечание:** версия для Google Play Store (`com.negai.player`) сейчас проходит закрытое тестирование и пока недоступна публично. Пока используйте GitHub Community Edition (`app.negai.player`) из GitHub Releases или Obtainium.

| Возможность | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`, пока недоступна) |
| :--- | :--- | :--- |
| **Канал распространения** | GitHub Releases и Obtainium | Google Play Store *(пока недоступна публично — закрытое тестирование)* |
| **Ядро 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` плеера** | Включено | Включено |
| **Автовыбор языка дорожек (ISO) и внешние аудио/субтитры** | Включено | Включено |
| **Negai Premium (`HQ/Ultra` апскейл, `60/Макс Гц` MEMC, `BWE` звук, стеклянные темы, палитры и профили папок)** | Разблокированы сразу | Разовая покупка **Negai Premium** через Google Play Billing |
| **Встроенный Rust P2P-движок и каталог индексаторов** | Включён (с настройкой и своими API) | Исключён по правилам Google Play (только пользовательские адреса) |
| **Реклама и трекеры аналитики** | Отсутствуют | Отсутствуют |

</details>

<details>
<summary><strong>Приватность, лицензия и открытые компоненты</strong></summary>

- **Negai Player (Phosphene Software)**: Проприетарное программное обеспечение с закрытым исходным кодом. Copyright © 2026 Phosphene Software / Negai Player. Все права защищены. Публичный репозиторий используется для публикации официальных сборок, приёма обращений и уведомлений об открытых лицензиях. См. [`LICENSE`](LICENSE), [`PRIVACY.md`](PRIVACY.md) и [Политику конфиденциальности (веб)](https://phosphene-software.github.io/negai/privacy/).
- **Anime4K (MIT License)**: Шейдеры реконструкции линий аниме на базе [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). См. [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 / DN / DS (MIT License)**: Компактные нейросети 2× масштабирования, шумоподавления и резкости аниме из [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). См. [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **Signalsmith Stretch 1.4.0 и Signalsmith Linear 0.6.6 (MIT License)**: Заголовочные C++11-библиотеки фазового вокодера и БПФ/STFT из [Signalsmith-Audio/signalsmith-stretch](https://github.com/Signalsmith-Audio/signalsmith-stretch) и [Signalsmith-Audio/linear](https://github.com/Signalsmith-Audio/linear) (Copyright © 2022–2025 Geraint Luff / Signalsmith Audio Ltd.). См. [`licenses/LICENSE_SIGNALSMITH_STRETCH.txt`](licenses/LICENSE_SIGNALSMITH_STRETCH.txt).
- **AMD FidelityFX Optical Flow и Super Resolution 1.0 (MIT License)**: Статистика сцен и эллиптический пространственный апскейлер (`EASU + RCAS`) на базе [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). См. [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Пирамидальный оптический поток Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) из [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). См. [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Однопроходный мобильный направленный апскейлер на базе [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). См. [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Архитектура нейросетевой интерполяции кадров на базе [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) и [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research &amp; Zhewei Huang). Конвертированные веса (`negai_rife_v425_lite_fp16.bin` и `negai_rife_v426_fp16.bin`) распространяются по лицензии MIT через [Poison5820/Negai](https://github.com/Poison5820/Negai) / [Negai-Models](https://github.com/Poison5820/Negai-Models). См. [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **DRBA / VS-DRBA (MIT License)**: 3-кадровый адаптер фазы по отношению дистанций движения для аниме на базе [routineLife1/DRBA](https://github.com/routineLife1/DRBA) и [routineLife1/VS-DRBA](https://github.com/routineLife1/VS-DRBA) (Copyright © 2025 routineLife1). См. [`licenses/LICENSE_DRBA.txt`](licenses/LICENSE_DRBA.txt).
- **MIT KEMAR HRTF (MIT License)**: Бинауральные импульсные характеристики на базе [MIT Media Lab KEMAR HRTF](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner &amp; Keith Martin). См. [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Многоканальное программное декодирование звука через расширение AndroidX Media3 без GPL-модулей. См. [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Нативный рендерер разметки и тайпсеттинга субтитров ASS/SSA (`libass 0.17.5`). См. [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Единый 16 КБ-выровненный движок нейросетевого инференса (`onnxruntime-android 1.32.0`). См. [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Движок растеризации глифов (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. См. [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: Движок сложного шейпинга OpenType (`harfbuzz 15.2.0`). См. [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) и Unicode BidiBrackets**: Реализация Unicode Bidirectional Algorithm (`SheenBidi v3.1.0`) с таблицей скобок из Unicode `BidiBrackets.txt` (Unicode License v3). См. [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Мультимедийный стек воспроизведения от Google LLC.
- **AndroidLiquidGlass (Backdrop и Capsule, Apache License 2.0)**: Физическое преломление стеклянных поверхностей и непрерывная геометрия капсул от [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Клиент сетевых папок SMB2/SMB3 (`com.hierynomus:smbj`). См. [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, лицензия типа MIT)**: Криптографические примитивы для SMB2/SMB3 NTLM/AES-GCM. См. [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Клиент FTP/FTPS (`commons-net`). См. [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: Клиент SSH2/SFTP (`com.github.mwiede:jsch`). См. [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Встроенный последовательный BitTorrent-движок на Rust (только в сборке GitHub). См. [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
- **rust-glass (MIT OR Apache-2.0)**: Референс оптической шейдерной модели жидкого стекла для Android 13+. См. [`licenses/LICENSE_RUST_GLASS.txt`](licenses/LICENSE_RUST_GLASS.txt).
- **Silero VAD v6.3 (MIT License)**: Опциональная модель определения речи для авто-синхронизации субтитров. См. [`licenses/LICENSE_SILERO_VAD.txt`](licenses/LICENSE_SILERO_VAD.txt).
- **KittenTTS v0.8 Nano (Apache License 2.0)**: Опциональная компактная англоязычная нейро-озвучка на 8 голосов. См. [`licenses/LICENSE_KITTENTTS.txt`](licenses/LICENSE_KITTENTTS.txt).
- **OPUS-MT EN↔RU и JA→EN (Apache-2.0 / CC-BY-4.0)**: Опциональные локальные пакеты офлайн-перевода субтитров. См. [`licenses/LICENSE_OPUS_MT.txt`](licenses/LICENSE_OPUS_MT.txt).
- **MobileNetV4-Conv-Small (Apache License 2.0)**: Опциональная модель визуальных признаков для Smart Skip и оценки превью. См. [`licenses/LICENSE_MOBILENETV4.txt`](licenses/LICENSE_MOBILENETV4.txt).
- **Kokoro-82M v1.0 INT8 и Misaki (Apache License 2.0)**: Опциональная студийная англоязычная нейро-озвучка на 5 голосов и компактный словарь английских фонем [hexgrad/misaki](https://github.com/hexgrad/misaki). См. [`licenses/LICENSE_KOKORO.txt`](licenses/LICENSE_KOKORO.txt).
- **Utrobin VITS RU High (Apache License 2.0)**: Опциональная русская нейро-озвучка субтитров (версия High). См. [`licenses/LICENSE_UTROBIN_VITS.txt`](licenses/LICENSE_UTROBIN_VITS.txt).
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
