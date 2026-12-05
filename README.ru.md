# Negai — Аниме и кино 4K видеоплеер для Android

<p align="center">
  <img src="assets/ic_negai_launcher.png" alt="Логотип Negai" width="128" height="128" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong><a href="README.ru.md">Русский</a></strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/версия-5.0.1-FF80AB?style=flat-square" alt="Версия 5.0.1" />
  <img src="https://img.shields.io/badge/пакет-app.negai.player-00B8D4?style=flat-square" alt="Пакет приложения" />
  <img src="https://img.shields.io/badge/платформа-Android_8.0%2B_(API_26%2B)-3DDC84?style=flat-square&logo=android" alt="Платформа" />
  <img src="https://img.shields.io/badge/GPU-Vulkan_1.1_%E2%80%A2_GLES_3.1_FP16-7C4DFF?style=flat-square" alt="GPU Compute" />
  <img src="https://img.shields.io/badge/лицензия-Проприетарная_(Closed_Source)-FF4D8D?style=flat-square" alt="Проприетарная лицензия" />
</p>

<p align="center">
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Poison5820/Negai">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Скачать через Obtainium" height="64" />
  </a>
</p>

---

## О проекте

**Negai** — флагманский высокопроизводительный 4K-видеоплеер для Android, созданный для ценителей аниме, фильмов и сериалов. Плеер объединяет нативный графический видеоконвейер **Vulkan 1.1 (`SPIR-V`)** и **OpenGL ES 3.1 (`FP16`)**, апскейлеры **Anime4K** + **ArtCNN C4F16** + **AMD FSR 1.0** + **Qualcomm SGSR v1** и **16-битный Дебандинг**, **10-кадровый Lookahead MEMC** (**RIFE v4.22-lite** и **двунаправленный Optical Flow OpenCV DIS L5–L2**), мобильную **Адаптивную синхронизацию (`VRR / LFC`)**, естественный **4K HDR10 / Dolby Vision**, бинауральный звук **MIT KEMAR HRTF**, оптические темы **«Жидкое» и «Матовое стекло»**, поддержку **120+ языков мира** для автоподбора дорожек и прямой стриминг через **TorrServer** — полностью без рекламы и аналитических трекеров.

---

## Загрузка и установка

Устанавливайте и автоматически обновляйте Negai через **Obtainium** или скачайте APK для вашего устройства:

- **Раздельные ARM APK (`Community Edition`)**: [`negai-arm64-v8a.apk`](https://github.com/Poison5820/Negai/releases/latest/download/negai-arm64-v8a.apk) *(современные 64-битные устройства)* · [`negai-armeabi-v7a.apk`](https://github.com/Poison5820/Negai/releases/latest/download/negai-armeabi-v7a.apk) *(32-битный ARM)*
- **Поддерживаемые архитектуры**: `arm64-v8a`, `armeabi-v7a` (выравнивание страниц памяти 16 КБ)
- **Минимальная версия ОС**: Android 8.0+ (API 26+; для нативного zero-copy конвейера Vulkan 1.1 требуется Android 10+ API 29)
- **Автообновления через Obtainium**: Нажмите на бейдж выше или добавьте `https://github.com/Poison5820/Negai` в [Obtainium](https://github.com/ImranR98/Obtainium).
- **Описания релизов и приватность**: [GitHub Releases](https://github.com/Poison5820/Negai/releases) · [`PRIVACY.md`](PRIVACY.md) · [Политика конфиденциальности (веб)](https://miracle-production.github.io/negai/privacy/)

---

## Что нового в релизе 5.0.1

- **Избранные раздачи P2P, История и встроенный движок по умолчанию (`v5.0.1`)**: Встроенный P2P-движок теперь работает сразу из коробки (GitHub Edition), добавлено окно **«Избранное и потоки P2P»** с отдельным списком избранных раздач, исправлен запуск P2P из «Истории», а вкладка P2P и главный экран «Настройки» стали чище и удобнее.
- **Фейд при прокрутке и плавность на Mali (`v5.0.1`)**: Возвращено мягкое затухание списков у краёв на главных экранах во всех темах и улучшена стабильность нейросетевой плавности движений RIFE на устройствах с графикой Mali.
- **Глубокая полировка интерфейса и стекла (`v5.0.0`)**: Более плавная прокрутка на 60 и 120 Гц, оптимизированное размытие в темах «Матовое» и «Жидкое стекло» и сниженная нагрузка на память в плавающих окнах плеера.
- **Умный выбор графических режимов (`v5.0.0`)**: Более точные автоматические рекомендации для плавности движений и нейросетевого апскейла с учётом аппаратной поддержки FP16 на вашем GPU.
- **Встроенный P2P-движок (`v4.14.7`, GitHub Edition)**: Включите в настройках или прямо с вкладки P2P, чтобы смотреть торренты внутри Negai без отдельного приложения TorrServer — с выбором лимита кэша (`512 МБ / 1 ГБ / 2 ГБ / 4 ГБ`) и очисткой в 1 тап.
- **Офлайн-кеширование серий и менеджер кеша (`v4.14.6`)**: Скачивайте полные серии с сетевых серверов или торрентов в одно нажатие с поддержкой паузы, докачки, лимита места (`2 / 4 / 8 / 16 ГБ` или без лимита), менеджером на главном экране и автозапуском из кеша без интернета.
- **Синхронизация прогресса с Jellyfin / Emby / Plex (`v4.14.6`)**: Включите в настройках, чтобы автоматически отправлять текущую позицию просмотра и отметку «просмотрено» обратно на медиасервер.
- **Прогрессивная свайп-перемотка и звуковая волна (`v4.14.5`)**: Выбирайте между **Линейной** и **Прогрессивной** свайп-перемоткой (со сдвигом вниз для сверхточной доводки) в настройках жестов, а также включайте компактную **Звуковую волну** над полосой перемотки для локальных видео.
- **Видео-закладки с кадром (`v4.14.4`)**: Сохраняйте любимые моменты с превью кадра и заметкой прямо из плеера — сохранённые сцены отмечаются на полосе перемотки для мгновенного возврата.
- **Режим «Только звук» и прослушивание с выключенным экраном (`v4.14.3`)**: Нажмите на иконку наушников в плеере, чтобы отключить видео и продолжить слушать с погашенным экраном или в фоне через медиа-уведомление, с полным затемнением экрана (**Blackout OLED**) и возвратом к видео в одно касание.
- **Ночной режим в одно нажатие (`v4.14.2`)**: Включайте тёплую ночную картинку, ночной звук, приглушённые субтитры (`55% / 70% / 85%`) и отключение фоновой подсветки одним тапом с автоматическим возвратом прежних настроек при выключении.
- **Карточка следующей серии (`v4.14.1`)**: Компактное окно в углу экрана в конце серии (или на титрах) с превью, названием следующей серии и таймером автоперехода (`5 / 10 / 15 / 20 с`).
- **Профили для каждой папки и сериала (`v4.14.0`, `Negai Premium ★`)**: Автоматическое запоминание скорости, цвета, апскейла, плавности, звука, эквалайзера и задержек дорожек отдельно для каждой папки или сериала.
- **Сетевые библиотеки, медиасерверы и скробблинг (`v4.13.x`)**: Прямой доступ к **SMB v2/v3**, **WebDAV**, **FTP/FTPS**, **SFTP**, **Jellyfin**, **Emby** и **Plex** в разделе папок, авто-отметка серий в **Shikimori / AniList / MAL / Trakt**, а также пакеты **Audio DSP+** (`NovaSR`, `LUFS`, Усиление диалогов) и улучшения видео (`CAS`, зерно плёнки, подавление ореолов и умный авто-кроп).

---

## Ключевые технологии и возможности

### 1. Двухбэкендовый GPU Compute видеоконвейер (`Vulkan 1.1` и `OpenGL ES 3.1 FP16`)
- **Нативный Vulkan 1.1 (`NDK 27 / C++20 / SPIR-V`) и OpenGL ES 3.1 (`FP16`)**: Переключение между режимами `Авто`, `Vulkan 1.1` и `OpenGL ES 3.1` прямо во время просмотра с мгновенным безопасным резервированием при ограничениях драйвера. Кадры SDR, HDR10/HDR10+/HLG и 3D поступают в Vulkan напрямую из декодера без копирования в памяти (`AImageReader` / `AHardwareBuffer` + `VkSamplerYcbcrConversion`), выводятся в 10-битный PQ/HLG swapchain или через тонмаппинг `ITU-R BT.2390` в SDR и синхронизируются по `VK_GOOGLE_display_timing`, а Dolby Vision и чистый HDR без эффектов направляются напрямую в **Hardware Composer (`HWC`)**.
- **Многодвижковое пространственное масштабирование (`Авто / Anime4K v4 / ArtCNN C4F16 / AMD FSR 1.0 / Qualcomm SGSR v1`) и 16-битный Дебандинг**:
  - **16-битный Дебандинг**: Опциональное лёгкое сглаживание ступенчатых градиентов в FP16 строго после MEMC и до апскейла (0 мс при отключении).
  - **Anime4K (`Быстро / Качество / Ультра`)**: Сохраняет 100% естественную толщину авторского штриха благодаря симметричному S-образному укрупнению границ, касательному сглаживанию Catmull-Rom, защите светов и треугольному дизерингу.
  - **ArtCNN C4F16 (`MIT`)**: Компактная 2× нейросеть восстановления чётких контуров для аниме в FP16 на Vulkan 1.1 Compute с ленивым выделением тензоров GPU.
  - **AMD FidelityFX Super Resolution 1.0 (`EASU + RCAS`) и Qualcomm SGSR v1 (`BSD-3-Clause`)**: Выбор между двухпроходным эллиптическим Lanczos2 + RCAS и быстрым однопроходным 12-точечным направленным апскейлом для кино, сериалов и 3D-анимации.
  - **Асинхронный GPU-анализатор стиля (`Авто`)**: Без блокировки рендера распознаёт заливки 2D-аниме и полутона кино прямо на GPU (`Авто → Anime4K / AMD FSR`).
- **10-кадровый Lookahead MEMC (`RIFE v4.22-lite` и `двунаправленный Optical Flow OpenCV DIS L5–L2`)**: Опережающее FIFO-кольцо декодера с точным определением темпа `1s / 2s / 3s` в аниме, двойная буферизация нейропотока RIFE с 2-чанковым разбиением на `>= 85 Гц` и пирамидальный двунаправленный оптический поток OpenCV DIS (`L5 → L4 → L3 → L2`, `320×180`) по перекрывающимся патчам с денсификацией, вариационным уточнением по яркости, однопроходным SoftSplat, непрерывным билинейным синтезом и мгновенной отсечкой смены сцен (`×2 / 60 к/с / Макс. Гц`), интерактивная шторка сравнения **«До / После»** и **мгновенный отклик 0 мс** даже на паузе.

### 2. Адаптивная синхронизация экрана (`VRR / LFC`), 4K HDR/DV и форматы
- **Мобильная Адаптивная синхронизация (`VRR / LFC`) и трекинг `VFR`**: Определяет точный класс матрицы дисплея (`LTPO ARR`, `Multi-Hz Seamless VRR`, `Multi-Hz LFC` или `Fixed 60 Hz`), удерживает максимальный кратный контейнер обновления (например, `120 Гц` `5×` для `23.976 к/с`) без рывков `3:2 pulldown` и без мигания гаммы OLED при переключении режимов, а также в реальном времени отслеживает гибридный `VFR` (`23.976 ↔ 59.94 ↔ 29.97 к/с`).
- **Естественный 4K HDR и Dolby Vision как в YouTube**: Аппаратный вывод 10-битного `HDR10`, `HDR10+`, `HLG` и **Dolby Vision** (включая потоковую очистку слоя Profile 7 EL без лишних аллокаций) в нативном режиме `COLOR_MODE_HDR` без принудительного завышения системной яркости экрана.
- **Широкая поддержка кодеков, Blu-ray BDAV и 3D**: Аппаратное декодирование `H.264`, `HEVC Main10`, `VP9` и `AV1` (`Авто / HW+ / SW`), собственный 192-байтный демультиплексор дисков **Blu-ray BDAV (`.m2ts` / `.ts`)** с графическими субтитрами PGS и стереоскопические режимы **3D горизонтальной (`SBS`) / вертикальной (`TAB`)** стереопары.

### 3. 32-битный Float-звук, 10-полосный эквалайзер и пространственный DSP
- **32-Bit Float аудиоконвейер и 10-полосный Biquad-эквалайзер**: Низколатентный тракт `PCM_FLOAT` с единым финальным лимитером, 10-полосным эквалайзером ISO (`31 Гц – 16 кГц`), жанровыми пресетами, авто-компенсацией запаса громкости и мгновенным сессионным A/B-обходом.
- **3D-звук (`MIT KEMAR HRTF`, `Стерео 2.0` и `XTC`)**: Бинауральная свёртка многоканальных дорожек 5.1/7.1 для наушников (`MIT Media Lab KEMAR HRTF`), независимое расширение стереосцены 2.0 в наушниках и подавление перекрёстных помех стереодинамиков (**`XTC`**) с защитой баса `< 220 Гц` и умным режимом **«Авто»**.
- **Очистка озвучки, усиление до 300%, FFmpeg Surround и синхронизация Bluetooth**: 4 режима реставрации голоса без аллокаций (`Выкл`, `Мягкий`, `Стандарт`, `BWE-апскейл`), защищённое от клиппинга усиление громкости до **300%**, декодирование многоканального звука через **FFmpeg** (`DTS`, `DTS-HD Master Audio 7.1`, `Dolby TrueHD + Atmos`, `EAC3`, `FLAC`, `Opus`) и точная компенсация задержки Bluetooth (`от -5000 мс до +5000 мс`).

### 4. Стеклянные темы, умный просмотр, 120+ языков мира и P2P-стриминг
- **Три оптических движка интерфейса и цветовые палитры**: Темы **«Плоский»** (Material 3 Expressive), **«Матовое стекло»** (размытие с микрокристаллическим зерном) и **«Жидкое стекло»** (физическое преломление линзы и фаска `135°`) в **Светлом**, благородном графитовом **Тёмном (`#131417`)** и абсолютно чёрном **OLED (`#000000`)** режимах, 4 темы HUD плеера (`Classic OLED`, `Glass Capsule`, `Cyber Neon`, `Pure Icons`) и упругий жест обновления **Material 3 Expressive Pull-to-Refresh**.
- **Фоновая подсветка Ambient Glow, превью перемотки 120 Гц и умный пропуск**: Двумерная контурная подсветка **Ambient Video Glow** на полях кадра, мгновенное превью кадра над полосой прокрутки (`4:3`, `16:9`, `21:9`, `9:16`) и **трёхуровневый умный пропуск опенингов, повторов и титров** (встроенные главы + опциональный приватный текстовый поиск таймкодов + ручной шаг с кнопкой «Вернуть» на 4 секунды и защитой сцен после титров).
- **120+ мировых языков ISO 639 и автопривязка дорожек**: Автоматическое подключение внешних папок озвучки (`.mka`, `.flac`, `.aac`, `.ac3`, `.dts`) и субтитров (`.ass`, `.ssa`, `.srt`, `.vtt`) более чем на **120 языках мира** с разделением субтитров на `Надписи (Signs & Songs) / Полные / SDH` (`Выкл`, `Только надписи`, `Приоритет надписей`, `Полные`).
- **Прямой P2P-стриминг через TorrServer**: Мгновенный просмотр многосерийных magnet-ссылок и `.torrent`-файлов через локальный или домашний **TorrServer** с универсальной карточкой **«Продолжить просмотр»**, менеджером категорий источников, бейджами `ОЗВ` / `СУБ` и сохраняемыми фильтрами по наличию дорожек и выбранным в настройках языкам.

### 5. Живая телеметрия и встроенный 15-этапный бенчмарк
- **Монитор потока (`Stream HUD`)**: Отображение в реальном времени активного бэкенда `Vulkan 1.1` / `GLES 3.1`, частоты декодера и выходного FPS, реальной герцовки экрана (`Гц`) и множителя `VRR / LFC`, внутреннего разрешения шейдеров, времени прохода GPU (`мс`), а также скорости загрузки и запаса буфера.
- **15-этапный аппаратный бенчмарк видео и UI**: Непрерывное стресс-тестирование декодеров, `Anime4K`, `AMD FSR 1.0`, `FidelityFX MEMC`, `7.1 HRTF + BWE DSP` и стеклянных сцен интерфейса с диагностикой узких мест и экспортом отчёта в JSON/текст.

---

## Редакции приложения (GitHub Community и Google Play Store)

| Возможность | Community Edition (`app.negai.player`) | Store Edition (`com.negai.player`) |
| :--- | :--- | :--- |
| **Канал распространения** | GitHub Releases и Obtainium | Google Play Store |
| **Ядро 4K HDR / Vulkan 1.1 / GLES 3.1 / `HRTF` плеера** | Включено | Включено |
| **120+ языков мира и автоподбор внешних дорожек** | Включено | Включено |
| **Negai Premium (апскейл `HQ/Ultra`, `MEMC 60/Max Hz`, реставрация звука `BWE`, стеклянные темы и палитры)** | Разблокированы сразу | Разовая покупка **Negai Premium** через Google Play Billing |
| **Встроенный каталог P2P-индексаторов** | Включён (с настройкой и своими API) | Исключён по правилам Google Play (подключение только пользовательских адресов) |
| **Реклама и трекеры аналитики** | Отсутствуют | Отсутствуют |

---

## Дорожная карта (Android)

- **`v4.12.x` и `v4.13.x` (Выполнено — субтитры, цветокоррекция, Audio DSP+, сеть и скробблинг)**:
  - Нативный рендерер `libass` (`ASS/SSA`, встроенные шрифты MKV), двойные субтитры, Tap-on-Word, онлайн-поиск субтитров, авто-синхронизация по речи, перевод + словарь Anki и локальная озвучка субтитров (TTS);
  - Цветовой движок реального времени (`BT.2390` HDR→SDR, сравнение До/После), пакет качества видео (`CAS`, зерно плёнки, подавление ореолов, авто-кроп), `Audio DSP+` (`Усиление диалогов`, `LUFS`, `NovaSR`), **SMB/WebDAV/FTP/SFTP**, **Jellyfin/Emby/Plex** и скробблинг (**Shikimori/AniList/MAL/Trakt**).
- **`v4.14.x` (Текущий этап — UX, закладки, аудио-режим, офлайн-кеш и синхронизация)**:
  - **Выполнено (`v4.14.0`–`v4.14.7`)**: Профили на папку/сериал (`Negai Premium ★`), карточка «Следующая серия», ночной режим в 1 тап, режим «Только звук», видео-закладки с кадром, прогрессивная свайп-перемотка и звуковая волна, офлайн-кеширование серий с менеджером, синхронизация прогресса с Jellyfin/Emby/Plex и встроенный P2P-движок на Rust (GitHub Edition);
  - **Далее**: версия для **Android TV / Google TV** (`LEANBACK` + навигация пультом/D-Pad), встроенный файловый подборщик (для ТВ и устройств без системного SAF), адаптивный интерфейс для планшетов и складных экранов, управление с клавиатуры/геймпада, термозащита GPU и резервное копирование настроек в JSON.
- **`v5.0` (Релиз в Google Play и кросс-GPU верификация)**:
  - Полный предрелизный аудит версии для Google Play (`com.negai.player`), мастер быстрой настройки при первом запуске и матрица проверки на графических ускорителях `Adreno`, `Mali` и `Xclipse`.

---

<details>
<summary><b>Схема архитектуры</b></summary>

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        Слой UI (Jetpack Compose)                           │
│   Плоский Expressive • Матовое стекло • Жидкое стекло (120+ Гц Adaptive)   │
│   Библиотека • Папки серий • Панель P2P-фильтров • HUD и вкладки плеера    │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
┌─────────────────────────────────────▼──────────────────────────────────────┐
│                      NegaiViewModel и контроллеры                          │
│   PlaybackRuntimeState • PlayerSettings • TorrentsController • SmartSkip   │
└───────────────────┬───────────────────────────────────┬────────────────────┘
                    │                                   │
┌───────────────────▼────────────────────┐  ┌───────────▼────────────────────┐
│     Media3 / ExoPlayer + GPU/DSP       │  │    Хранилище и сетевой стек    │
│ • Vulkan 1.1 NDK / SPIR-V (Zero-Copy)  │  │ • DataStore + быстрый кэш      │
│ • OpenGL ES 3.1 FP16 / Direct HWC HDR  │  │ • Room история и продолжение   │
│ • ArtCNN • SGSR • Anime4K • FSR • MEMC │  │ • 120+ языков и парсер сабов   │
│ • BDAV .m2ts • FFmpeg • KEMAR HRTF DSP │  │ • TorrServer и DoH-клиент      │
└────────────────────────────────────────┘  └────────────────────────────────┘
```
</details>

---

## Лицензии, приватность и открытые компоненты

- **Negai Player**: Проприетарное программное обеспечение с закрытым исходным кодом. Copyright © 2026 Negai Player. Все права защищены. Публичный репозиторий используется исключительно для публикации официальных сборок, приёма обращений и уведомлений об открытых лицензиях. См. [`LICENSE`](LICENSE) и [`PRIVACY.md`](PRIVACY.md).
- **Anime4K (MIT License)**: Шейдеры реконструкции линий аниме на базе [bloc97/Anime4K](https://github.com/bloc97/Anime4K) (Copyright © 2019–2021 bloc97). См. [`licenses/LICENSE_ANIME4K.txt`](licenses/LICENSE_ANIME4K.txt).
- **ArtCNN C4F16 (MIT License)**: Компактная нейросеть 2× масштабирования аниме и веса модели, конвертированные из [Artoriuz/ArtCNN](https://github.com/Artoriuz/ArtCNN) (Copyright © 2024 Joao Chrisostomo, Kacper Michajłow). См. [`licenses/LICENSE_ARTCNN.txt`](licenses/LICENSE_ARTCNN.txt).
- **AMD FidelityFX Optical Flow & Super Resolution 1.0 (MIT License)**: Детектор статистики сцен и эллиптический пространственный апскейлер (`EASU + RCAS`) на базе [AMD FidelityFX SDK](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK) (Copyright © 2021–2026 Advanced Micro Devices, Inc.). См. [`licenses/LICENSE_AMD_FIDELITYFX.txt`](licenses/LICENSE_AMD_FIDELITYFX.txt).
- **OpenCV DIS Optical Flow (Apache License 2.0)**: Пирамидальный оптический поток Dense Inverse Search (`dis_flow.cpp`, Kroeger et al., ECCV 2016) с обратным композиционным поиском Лукаса — Канаде и вариационным сглаживанием на базе [opencv/opencv](https://github.com/opencv/opencv) (Copyright © 2000–2024 Intel Corporation, OpenCV Foundation, ETH Zurich). См. [`licenses/LICENSE_OPENCV_DIS.txt`](licenses/LICENSE_OPENCV_DIS.txt).
- **Qualcomm Snapdragon Game Super Resolution v1 (BSD-3-Clause License)**: Однопроходный мобильный направленный апскейлер на базе [SnapdragonStudios/snapdragon-gsr](https://github.com/SnapdragonStudios/snapdragon-gsr) (Copyright © 2023 Qualcomm Innovation Center, Inc.). См. [`licenses/LICENSE_QUALCOMM_SGSR.txt`](licenses/LICENSE_QUALCOMM_SGSR.txt).
- **RIFE / Practical-RIFE (MIT License)**: Архитектура нейросетевой интерполяции кадров на базе [megvii-research/ECCV2022-RIFE](https://github.com/megvii-research/ECCV2022-RIFE) и [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (Copyright © 2020–2024 Megvii Research & Zhewei Huang). Конвертированные веса модели (`negai_rife_v422_lite_fp16.bin` и legacy `negai_rife_v426_fp16.bin`) распространяются по лицензии MIT в репозитории [Poison5820/Negai](https://github.com/Poison5820/Negai). См. [`licenses/LICENSE_RIFE.txt`](licenses/LICENSE_RIFE.txt).
- **MIT KEMAR HRTF (MIT License)**: Бинауральные импульсные характеристики пространственного звука на базе набора [MIT Media Lab KEMAR HRTF](https://sound.media.mit.edu/resources/KEMAR.html) (Bill Gardner & Keith Martin). См. [`licenses/LICENSE_MIT_KEMAR_HRTF.txt`](licenses/LICENSE_MIT_KEMAR_HRTF.txt).
- **FFmpeg (GNU LGPL v2.1+)**: Многоканальное программное декодирование звука через расширение AndroidX Media3 без компонентов под лицензией GPL. См. [`licenses/LICENSE_FFMPEG.txt`](licenses/LICENSE_FFMPEG.txt).
- **libass (ISC License)**: Нативный рендерер разметки и тайпсеттинга субтитров ASS/SSA (`libass 0.17.5`) с системным провайдером шрифтов Android. См. [`licenses/LICENSE_LIBASS.txt`](licenses/LICENSE_LIBASS.txt).
- **Microsoft ONNX Runtime (MIT License)**: Единый 16 КБ-выровненный движок нейросетевого инференса (`onnxruntime-android 1.23.2`) для опциональных докачиваемых TTS-голосов и будущих нейро-модулей. См. [`licenses/LICENSE_ONNX_RUNTIME.txt`](licenses/LICENSE_ONNX_RUNTIME.txt).
- **FreeType (FreeType License / FTL)**: Движок растеризации глифов и метрик шрифтов (`freetype 2.14.3`). Portions of this software are copyright © 2026 The FreeType Project (www.freetype.org). All rights reserved. См. [`licenses/LICENSE_FREETYPE.txt`](licenses/LICENSE_FREETYPE.txt).
- **HarfBuzz (MIT License)**: Движок сложного шейпинга OpenType (`harfbuzz 15.2.0`). См. [`licenses/LICENSE_HARFBUZZ.txt`](licenses/LICENSE_HARFBUZZ.txt).
- **SheenBidi (Apache License 2.0) и Unicode BidiBrackets**: Реализация алгоритма Unicode Bidirectional Algorithm (`SheenBidi v2.9.0`) для собственного FriBidi-совместимого слоя с таблицей скобок из Unicode `BidiBrackets.txt` (Unicode License v3). См. [`licenses/LICENSE_SHEENBIDI.txt`](licenses/LICENSE_SHEENBIDI.txt).
- **AndroidX Media3 (Apache License 2.0)**: Мультимедийный стек воспроизведения от компании Google LLC.
- **AndroidLiquidGlass (Backdrop & Capsule, Apache License 2.0)**: Физическое преломление стеклянных поверхностей и непрерывная геометрия капсул на базе [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass).
- **Hierynomus SMBJ (Apache License 2.0)**: Клиент сетевых папок SMB2/SMB3 (`com.hierynomus:smbj`). См. [`licenses/LICENSE_SMBJ.txt`](licenses/LICENSE_SMBJ.txt).
- **Bouncy Castle Crypto (`bcprov-jdk18on`, лицензия типа MIT)**: Криптографические примитивы для SMB2/SMB3 NTLM/AES-GCM на Android. См. [`licenses/LICENSE_BOUNCY_CASTLE.txt`](licenses/LICENSE_BOUNCY_CASTLE.txt).
- **Apache Commons Net (Apache License 2.0)**: Клиент FTP/FTPS (`commons-net`). См. [`licenses/LICENSE_COMMONS_NET.txt`](licenses/LICENSE_COMMONS_NET.txt).
- **JSch (`mwiede/jsch`, BSD-3-Clause License)**: Клиент SSH2/SFTP (`com.github.mwiede:jsch`). См. [`licenses/LICENSE_JSCH.txt`](licenses/LICENSE_JSCH.txt).
- **librqbit (`ikatson/rqbit`, Apache License 2.0)**: Встроенный последовательный BitTorrent-движок на Rust (только в сборке GitHub). См. [`licenses/LICENSE_LIBRQBIT.txt`](licenses/LICENSE_LIBRQBIT.txt).
