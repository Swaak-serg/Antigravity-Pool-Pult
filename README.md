# Antigravity Pool & Pult — Google Antigravity в России (РФ) без VPN на весь ПК

> **Official Binary Releases, Signature Verifier & Issue Tracker.**
> В этом репозитории публикуются готовые сборки клиентских приложений **Antigravity Pool** для **Windows** и **Android** в разделе **[Releases](https://github.com/Swaak-serg/Antigravity-Pool-Pult/releases)** — исходный код здесь не хранится.

Готовые клиенты **Windows** (`ag-pool-setup.exe`) и **Android** (`agpool.apk`) для работы с **Google Antigravity** (IDE, CLI, модели **Gemini** и **Claude**) в **России (РФ / Russia)** без глобального системного VPN на всю ОС: локальный прокси, контроль квот `5ч` / `неделя`, автоматическая ротация аккаунтов при ошибке `429`, встроенный чат по проектам и удалённый Android-пульт.

### Быстрая загрузка (последняя версия)
- **Windows:** [Скачать `ag-pool-setup.exe`](https://github.com/Swaak-serg/Antigravity-Pool-Pult/releases/latest/download/ag-pool-setup.exe)
- **Android:** [Скачать `agpool.apk`](https://github.com/Swaak-serg/Antigravity-Pool-Pult/releases/latest/download/agpool.apk) (также поддерживается автообновление через **Obtainium** по URL этого репозитория)
- **Все версии и подписи:** **[Releases](https://github.com/Swaak-serg/Antigravity-Pool-Pult/releases)**

### Документация и подробные инструкции
- [Главная страница документации](https://swaak-serg.github.io/Antigravity-Pool-Pult/)
- [Google Antigravity не работает в России — как запустить в РФ](https://swaak-serg.github.io/Antigravity-Pool-Pult/ne-rabotaet-v-rossii/)
- [Ошибка «Your current account is not eligible for Antigravity» (RU)](https://swaak-serg.github.io/Antigravity-Pool-Pult/account-not-eligible/) · [English guide](https://swaak-serg.github.io/Antigravity-Pool-Pult/en/account-not-eligible/)
- [Квоты 5ч/неделя, ошибка 429, прокси и калькулятор расхода](https://swaak-serg.github.io/Antigravity-Pool-Pult/quotas-and-rotation/)
- [Android-пульт `agpool.apk`, QR-сопряжение, Obtainium и разрешения](https://swaak-serg.github.io/Antigravity-Pool-Pult/android/)
- [Безопасность, проверка `SHA-256`, подпись `Ed25519` и SmartScreen](https://swaak-serg.github.io/Antigravity-Pool-Pult/security/)

---

## Как запустить Google Antigravity в России (РФ)

Google Antigravity ограничивает доступ по IP-адресу и стране Google-аккаунта (`UNSUPPORTED_LOCATION` в `loadCodeAssist`), а при активной работе быстро упирается в 5-часовые и недельные лимиты. **Antigravity Pool** работает как локальный прокси-шлюз и менеджер квот — без модификации бинарных файлов клиента:

1. **Свои аккаунты Google + локальный прокси:** укажите прокси во вкладке **«Система»** (маршрутизируется только трафик Antigravity, без VPN на весь ПК) и добавьте аккаунты подходящего региона — при `429`/cooldown пул автоматически переключает аккаунты сверху вниз.
2. **Подключение через внешний ключ облачного пула:** внешний ключ подключается прямо внутри установленного приложения на Windows, без настройки системного VPN на ПК.

### Быстрый старт на Windows
1. Скачайте и установите **[`ag-pool-setup.exe`](https://github.com/Swaak-serg/Antigravity-Pool-Pult/releases/latest/download/ag-pool-setup.exe)**.
2. Запустите **Antigravity Pool** и выберите режим работы: добавьте свои аккаунты (с прокси во вкладке **«Система»**) либо подключите внешний ключ пула в интерфейсе приложения.
3. Работайте в **Google Antigravity** (IDE / CLI) или прямо во встроенной вкладке **«Чат»**.

---

## Windows — `ag-pool-setup.exe`

- **Обзор аккаунтов и квот:** режимы «Сетка» и «Список», раздельные лимиты **5 часов** и **неделя** для Gemini и Claude, таймеры сброса, статусы (`OK`, `COOLDOWN`, `AUTH_ERROR`, `VERIFY_REQUIRED`), график расхода и ручное/автоматическое обновление квот.
- **Маршрутизация и ротация:** порядок приоритета сверху вниз, раздельная блокировка cooldown по семейству модели, защита **AI-кредитов** от случайного списания, режимы **Базовый** и **Продвинутый**.
- **Встроенный чат:** организация чатов по проектам/папкам (переименование проектов, перенос чатов между проектами), поиск, вложения, выбор модели и глубины рассуждений, индикатор контекста и `/compact`, MCP-серверы.
- **Удалённое подключение, журнал и система:** сопряжение с Android по QR-коду, журнал запросов и переключений пула, диагностика, прокси, обратная связь и автообновление с проверкой `Ed25519`.

---

## Android — `agpool.apk`

Лёгкий (~5.5 МБ) мобильный пульт для удалённого управления десктопным приложением на Windows:

- **Пульт** — карточки аккаунтов, квоты `5ч` и `неделя`, список моделей, выбор главного аккаунта, порядок ротации и ручное обновление квот.
- **Чат** — просмотр и отправка сообщений в чатах ПК, вложения и голосовой ввод.
- **Логи** — график расхода квот и переключения пула.
- **Управление и Система** — QR-сопряжение, уведомления и автообновление с проверкой подписи `Ed25519`.
- **Архитектура подключения:** связь между ПК и Android работает через обратный туннель и доверенный облачный шлюз (оба внешних плеча защищены транспортным шифрованием SSH/TLS; сквозное E2E-шифрование не используется). Подробнее о 5 разрешениях манифеста и установке через **Obtainium** — в [инструкции для Android](https://swaak-serg.github.io/Antigravity-Pool-Pult/android/).

---

## Проверка целостности и подлинности

Каждый релиз содержит:
- **`ag-pool-setup.exe`** — установщик для Windows.
- **`agpool.apk`** — установочный пакет для Android (SHA-256 сертификата подписи: `44705219b4786ef522904d98b3ab3be8730b418eb7b883bcea8d9551c7aee175`).
- **`release-manifest.json`** — размеры и хэши `SHA-256` всех файлов.
- **`release-manifest.json.sig`** — подпись `Ed25519` (открытый ключ: `dd6a6deaf58b706f1a16ff8460c5ae2dfb44100c0c3a593155e42d0f949137db`), автоматически проверяемая клиентами.

Готовые команды проверки для PowerShell/Python и пояснение по предупреждению Windows SmartScreen приведены на странице **[Безопасность и верификация](https://swaak-serg.github.io/Antigravity-Pool-Pult/security/)**.

---

## Дисклеймер

- Проект **Antigravity Pool & Pult** является независимым сторонним инструментом и **не связан с Google LLC и Anthropic**; все товарные знаки принадлежат их правообладателям.
- Приложение **не модифицирует и не патчит** бинарные файлы Google Antigravity.
- Использование сервисов из неподдерживаемого региона или ротация аккаунтов может нарушать условия обслуживания (ToS) Google и приводить к ограничению отдельных аккаунтов.

---

## English Summary — Google Antigravity Proxy, Quota Manager & Android Remote

**Antigravity Pool & Pult** provides signed **Windows** (`ag-pool-setup.exe`) and **Android** (`agpool.apk`) builds for using **Google Antigravity** (IDE, CLI, Gemini, Claude) from restricted regions without system-wide VPN routing. Features include per-app proxy configuration, `5h`/`weekly` quota monitoring, automatic `429` account rotation, project chat, and an Android remote app. See the [English overview](https://swaak-serg.github.io/Antigravity-Pool-Pult/en/) and the [`Your current account is not eligible for Antigravity` guide](https://swaak-serg.github.io/Antigravity-Pool-Pult/en/account-not-eligible/).
