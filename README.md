<p align="center">
  <a href="https://xikosikclip.cv/">
    <img src="./assets/xikosik-clip-noir.svg" width="100%" alt="Xikosik Clip 1.0 — Noir Studio">
  </a>
</p>

<p align="center">
  <a href="https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/Xikosik-Clip-Launcher.exe"><img src="./assets/btn-windows.svg" height="54" alt="Скачать для Windows (.EXE)"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/Xikosik-Clip-Android-v1.0-code33.apk"><img src="./assets/btn-android.svg" height="54" alt="Скачать для Android (.APK)"></a>
  &nbsp;&nbsp;
  <a href="https://xikosikclip.cv/"><img src="./assets/btn-web.svg" height="54" alt="Открыть веб-студию"></a>
</p>

<p align="center">
  <sub>Нажмите на кнопку выше — загрузка начнётся сразу. Лаунчер Windows также доступен напрямую в корне этого репозитория: <a href="./Xikosik-Clip-Launcher.exe"><code>Xikosik-Clip-Launcher.exe</code></a>.</sub>
</p>

---

## Что изменилось в сборках 52 и 33

- В «ИИ-аналитике» доступны 268 авторских модулей версии 108.1 с поиском по разделам. В тексте правил и примеров 131 271 символ.
- В Web для импорта статистики нужен доступ к своему аккаунту через OAuth. TikTok и Instagram требуют дополнительной настройки на сервере и разрешений платформ.
- Чтобы перенести несколько сводок между Web, Windows и Android, откройте «Профиль · синхронизация и перенос» → «Синхронизация через общий документ». Сохраните JSON в личную облачную папку, на другом устройстве выберите последнюю копию и подтвердите объединение. Локальные редакторы не отправляют данные автоматически. В Web также доступно хранение сводок в аккаунте.
- Уточнены границы цветных реплик и объединение фрагментов одного голоса. При перебиваниях проверяйте текст и цвет вручную. Повторное распознавание в открытом проекте использует кэш.

## Речь и баннеры

- Для локальных субтитров доступен многоязычный Whisper Medium. При первой загрузке в браузере модели нужно около 539 МБ. На ПК и Android она входит в сборку. На слабом устройстве выберите более лёгкую модель.
- «Цвет по говорящим» помогает различать реплики. При перебиваниях перепроверьте слова, имена и границы фраз на слух.
- Для баннера Yoyo скачайте оригинал в [боте](https://t.me/yoyo_tiktok_bot) и выберите файл в разделе «Баннеры». Перед публикацией проверьте правила площадки и возрастные ограничения.

Windows поставляется без Authenticode. Лаунчер проверяет подпись манифеста. У APK проверены подписи v2 и v3. Испытания новой сборки на физическом телефоне ещё не проводились.

## Быстрая установка

| Платформа | Файл | Что делает |
| :--- | :--- | :--- |
| **Windows x64** | [**Xikosik-Clip-Launcher.exe**](https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/Xikosik-Clip-Launcher.exe) | Автоматически скачивает студию `1.0`, проверяет SHA-256, устанавливает FFmpeg по галочке и присылает уведомления о новых обновлениях прямо в лаунчер. |
| **Android** | [**Xikosik-Clip-Android-v1.0-code33.apk**](https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/Xikosik-Clip-Android-v1.0-code33.apk) | Полная мобильная студия `1.0` (Android 7.0+). Проверка и загрузка обновлений встроены внутри приложения. |
| **Браузер** | [**xikosikclip.cv**](https://xikosikclip.cv/) | Веб-версия без установки и без рекламы. |

---

## Что нового в версии 1.0 · Noir

**Windows 52 · Android 33** — [скачать установщик Windows](https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/Xikosik-Clip-Setup.exe) · [история выпусков](https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases)

- **[Баннеры в веб-студии](https://xikosikclip.cv/app)** — выберите один из десяти роликов и посмотрите условия выплаты рядом с видео. На телефоне условия открываются под плеером. Ставки справочные, актуальную сумму уточняйте у партнёра.

- **Монохромный стиль Noir** — единый тёмно-серый интерфейс без визуального шума на Windows, Android и в лаунчере.
- **Полноэкранный режим (`F11`) и единое окно** — залипалки, монтаж и настройки открываются внутри студии с общим боковым меню.
- **1080p · 60 FPS** — возвращена оригинальная физика сцен «Шарики с флагами» и `Orbit Arcs Spawn` с повышенным битрейтом и частотой кадров.
- **50 каналов YouTube** — ровная сетка с реальными аватарками каждого канала.
- **Режим «Полный ИИ»** — автоматический поиск хайлайтов, субтитры и восстановление прерванного рендера.
- **Сеть и прокси (Windows)** — распознавание `Happ`, `Zapret`, `Incy` и встроенные настройки прокси.
- **Проверка обновлений** — лаунчер сверяет подпись манифеста и контрольные суммы установщика. На Android проверку обновлений можно включить в настройках.

---

<details>
<summary><strong>FFmpeg и FFprobe (автоустановка в лаунчере)</strong></summary>

Для нарезки видео, рендера клипов и генерации субтитров на Windows требуются `FFmpeg` и `FFprobe`.  
Если их нет на вашем ПК, при установке в лаунчере появится предупреждение с галочкой **«Скачать и установить FFmpeg и FFprobe»** — оставьте её включённой, и лаунчер сам скачает и настроит всё автоматически. Установить FFmpeg можно и позже в 1 клик через **Настройки** лаунчера.

</details>

<details>
<summary><strong>Если Windows SmartScreen показал предупреждение</strong></summary>

Файлы Windows не подписаны Authenticode. SmartScreen может показать предупреждение. Перед запуском проверьте источник загрузки и [контрольные суммы SHA-256](https://github.com/artemkasosatel/Xikosik-Clip-Releases/releases/latest/download/SHA256SUMS.txt). Если суммы не совпадают, не запускайте файл.

</details>

<details>
<summary><strong>Если клип не сохранился или возникла ошибка</strong></summary>

Проверьте свободное место на диске и наличие FFmpeg в настройках лаунчера. Если ошибка повторяется, напишите в [поддержку](https://t.me/APTEM_APTEM) с текстом ошибки и моделью устройства (скройте личные данные на скриншоте).

</details>

---

<p align="center">
  <a href="https://xikosikclip.cv/">Студия</a> ·
  <a href="https://xikosikclip.cv/#examples">Примеры</a> ·
  <a href="https://t.me/by_autoclipper">Новости</a> ·
  <a href="https://t.me/AutoclipperFree_bot">Telegram-бот</a> ·
  <a href="https://t.me/APTEM_APTEM">Поддержка</a>
</p>

<p align="center">
  <a href="https://xikosikclip.cv/documents">Документы</a> ·
  <a href="https://xikosikclip.cv/terms">Условия</a> ·
  <a href="https://xikosikclip.cv/privacy">Конфиденциальность</a>
</p>
