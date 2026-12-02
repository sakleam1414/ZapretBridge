<div align="center">

# ⚡ ZapretBridge

**Единая панель для Windows: Flowseal Zapret + AmneziaWG / WARP + VLESS + Steer + Hosts (60+) / DoH**

[![Release](https://img.shields.io/badge/Release-v1.0.42-2563EB?style=for-the-badge)](https://github.com/sakleam1414/ZapretBridge/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sakleam1414/ZapretBridge/releases/latest)
[![Flowseal](https://img.shields.io/badge/Zapret%20Flowseal-v1.10.4-10B981?style=for-the-badge)](https://github.com/Flowseal/zapret-discord-youtube)
[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![UI](https://img.shields.io/badge/UI-Edge%20WebView2-0EA5E9?style=for-the-badge)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

<br/>

[![Скачать ZapretBridge_Setup.exe](https://img.shields.io/badge/⬇_Скачать_Установщик_(ZapretBridge__Setup.exe)-10B981?style=for-the-badge)](https://github.com/sakleam1414/ZapretBridge/releases/latest)
[![Скачать Portable ZapretBridge.exe](https://img.shields.io/badge/📦_Portable_(ZapretBridge.exe)-334155?style=for-the-badge)](https://github.com/sakleam1414/ZapretBridge/releases/latest)

*Современный центр управления сетью для Windows: DPI-обход, бесплатный WARP, VLESS-подписки, раздельная маршрутизация `sing-box`, системный `hosts`, шифрованный DNS (DoH / Adblock), Telegram WS Proxy и ETW-монитор трафика.*

</div>

---

## 🔥 Что нового в v1.0.42

- **👤 Аккаунт (Email + пароль + «Забыли пароль?») и облачная синхронизация настроек:** добавлен полностью опциональный личный кабинет в шапке панели и в разделе **Система** — вход и регистрация по Email и паролю, восстановление забытого пароля по коду/ссылке из письма, смена пароля, профиль и сохранение/восстановление резервных копий `.zmb` в облаке.
- **🛠️ Фикс GUI-установщика (`v1.0.41`):** `ZapretBridge_Setup.exe` собирается со всеми ресурсами `customtkinter` и `Pillow`, а `build/ZapretBridge_Setup.spec` защищён от сборки без GUI-зависимостей.
- **🎬 Интеграция и витрина партнёра [SakleaW2](https://github.com/sakleam1414) (`v1.1.21`):**
  - В каталог **Steer** и список программ добавлен пресет **SakleaW2 (`SakleaW2.exe`)** — кино- и аниме-браузер направляется через **WARP** или **VLESS** в 1 клик (а также через быструю кнопку `+ SakleaW2.exe`).
  - На **Дашборде** сразу под блоком *«Активные независимые модули и сеть»* добавлена компактная карточка партнёра с живыми превью интерфейса и интерактивной модалкой подробностей.
- **🔀 Поднятая маршрутизация WARP / VLESS и сворачиваемые категории (`⌄`):**
  - На странице **WARP · Амнезия** карточка `Куда управляет: маршрутизация WARP` поднята выше настроек автоматики; на странице **VLESS** при наличии узлов блок маршрутизации идёт сразу после `Серверы`.
  - Категории сервисов, включённых правил, отдельных программ `.exe` и VLESS-фильтров теперь сворачиваются и раскрываются по клику (`Развернуть ⌄` / `Свернуть ⌃`).
- **📋 Всё лучшее из `v1.0.35–v1.0.39`:** 60 наборов `Hosts` + отдельный **«Мой набор Hosts»** с пресетом **Parsec**, автоприменение тумблеров маршрутизации, выбор туннеля WARP в 1 клик, кнопка уведомлений 🔔, плавный снег до `240 Гц VSync` и проверка целостности PyInstaller PKG-архива (`exe_verify.py`) при обновлении и установке.

---

## ✨ Возможности

| Модуль | Описание |
| :--- | :--- |
| 🛡️ **Zapret (`Flowseal v1.10.4`)** | 22 встроенные стратегии `winws.exe` (`WinDivert`), `GameFilter`, `IPSet Filter`, `TCP Timestamps`, авто-тест стратегий по доменам и диагностика Windows. |
| 🌀 **AmneziaWG и WARP** | Автогенерация бесплатного **Cloudflare WARP**, импорт `.conf`, переключение активного туннеля в 1 клик (`↑↓`), замер пинга, авто-восстановление и расписание рестарта. |
| ⚡ **VLESS и Подписки** | Импорт ссылок и подписок (`vless://`, `trojan://`, `hysteria2://`, `ss://`, `vmess://`), автовыбор лучшего узла по задержке и очистка служебных записей. |
| 🔀 **Steer (`sing-box`)** | Раздельная маршрутизация через `TUN (весь ПК)` или `Прокси 10808`: 22 сервиса с иконками (вкл. `SakleaW2.exe`), 5 категорий, 13 быстрых `.exe`, свои домены и авто-исключение `.ru / .su / .рф`. |
| 🌐 **Hosts (60+) и DoH** | 60 проверенных наборов `Hosts` (вкл. `GeoHide EU/US`, `malw.link`, игровой **Parsec**), блок **«Мой набор Hosts»** (`Smart IP` / свой IPv4), 12 серверов **DoH** и свой DoH URL. |
| ✈️ **TG WS Proxy и 🛡️ Adblock DNS** | Локальный WebSocket-ускоритель для **Telegram Desktop** и локальный **Adblock DNS**-синкхол с блоклистами и белым списком. |
| 📶 **Монитор сети (ETW)** | Скорость приёма/отдачи и расход трафика по каждому процессу в реальном времени (`ETW TCP + UDP`) с группировкой по категориям. |
| 🎨 **Интерфейс и Обновления** | Edge WebView2 + системный трей, 15 тем оформления, живой фон (`VSync`), **Privacy Blur** (маскировка IP и ключей для скриншотов), бэкапы `.zmb` и атомарное автообновление. |

---

## 🧭 Архитектура панели

```mermaid
flowchart TB
    UI["🖥️ ZapretBridge UI<br/>Edge WebView2 + системный трей (127.0.0.1:7788)"]

    UI --> Z["🛡️ Flowseal Zapret<br/>22 стратегии · WinDivert"]
    UI --> S["🔀 Steer Engine (sing-box)<br/>TUN / Прокси 10808 · .exe и домены"]
    UI --> N["🌐 Системная сеть Windows<br/>60 наборов Hosts · Мой Hosts · 12 DoH · Adblock DNS"]
    UI --> T["⚙️ Фоновые утилиты<br/>TG WS Proxy · ETW Монитор · Бэкап .zmb · AppUpdater"]

    S --> W["🌀 AmneziaWG / WARP<br/>Генератор WARP + .conf"]
    S --> V["⚡ VLESS / Trojan / Hysteria2<br/>Подписки + Автопинг"]
```

---

## 📦 Установка и обновление

### Вариант 1 — Установщик Windows (рекомендуется)
1. Скачайте **`ZapretBridge_Setup.exe`** со страницы **[Releases](https://github.com/sakleam1414/ZapretBridge/releases/latest)**.
2. Запустите установщик (потребуются права **Администратора** для работы `WinDivert`, `TUN`, `AmneziaWG` и записи `hosts`).
3. Выберите папку установки — программа создаст ярлыки и перенесёт/сохранит ваши настройки.

### Вариант 2 — Portable-версия
1. Скачайте **`ZapretBridge.exe`** со страницы **[Releases](https://github.com/sakleam1414/ZapretBridge/releases/latest)**.
2. Поместите файл в отдельную папку (рядом создадутся `data/`, `logs/`, `bin/`) и запустите от имени **Администратора**.

### Надёжное автообновление
Встроенный `AppUpdater` перед заменой бинарника проверяет `Content-Length`, PE-заголовок и целостность встроенного PyInstaller PKG-архива (`core/exe_verify.py`), загружает файл через `.part` с повторами, корректно останавливает движки и обновляет программу атомарно с откатом при ошибке.

---

<details>
<summary>🛠️ Структура проекта и сборка из исходников (для разработчиков)</summary>

### Запуск из исходников
1. Установите **Python 3.12+** (Windows 10/11 x64) и зависимости:
   ```powershell
   pip install -r requirements.txt
   ```
2. Запустите десктоп-окно (рекомендуется терминал от **Администратора**):
   ```powershell
   python launcher.py
   ```
   Либо только локальный веб-сервер (откроется на `http://127.0.0.1:7788`):
   ```powershell
   python server.py
   ```

### Сборка EXE (PyInstaller 6.x)
```powershell
# 1. Onedir-база для установщика
$env:ZB_ONEDIR = "1"
python -m PyInstaller --noconfirm --workpath build/ZapretBridge_onedir ZapretBridge.spec

# 2. Portable single-file ZapretBridge.exe
$env:ZB_ONEDIR = "0"
python -m PyInstaller --noconfirm --workpath build/ZapretBridge ZapretBridge.spec

# 3. Графический установщик ZapretBridge_Setup.exe
uv run --offline --with customtkinter --with pyinstaller --with pillow python -m PyInstaller --noconfirm --clean --workpath build/ZapretBridge_Setup --distpath . build/ZapretBridge_Setup.spec
```

### Основные файлы проекта
```text
ZapretBridge/
├── launcher.py                     # Точка входа (WebView2 + системный трей)
├── server.py                       # Локальный HTTP API и отдача статики (127.0.0.1:7788)
├── installer_gui.py                # Графический установщик Windows (CustomTkinter)
├── ZapretBridge.spec               # Spec сборки portable и onedir
├── build/
│   ├── ZapretBridge_Setup.spec     # Spec сборки ZapretBridge_Setup.exe
│   └── win_version.py              # Генератор Windows VersionInfo из APP_VERSION
├── core/
│   ├── config.py                   # Конфигурация, APP_VERSION, журнал и бэкапы .zmb
│   ├── zapret_engine.py            # Движок Flowseal winws.exe и авто-тест стратегий
│   ├── amnezia_engine.py           # Генератор WARP, .conf, выбор туннелей и служба AmneziaWG
│   ├── vless_parser.py             # Парсер подписок/ссылок и замер задержки узлов
│   ├── singbox_engine.py           # Конфигуратор sing-box (Steer / TUN / Прокси)
│   ├── network_tools.py            # Hosts, Windows DoH, системный прокси и проверка маршрута
│   ├── adblock_engine.py           # Локальный Adblock DNS-синкхол
│   ├── tg_ws_engine.py             # Telegram WebSocket Proxy
│   ├── sys_monitor.py              # ETW-монитор трафика процессов
│   ├── app_updater.py              # Проверка и загрузка обновлений с GitHub Releases
│   ├── exe_verify.py               # Проверка PE и целостности PyInstaller PKG-архива
│   ├── downloader.py               # Скачивание и обновление внешних бинарников
│   ├── modules_mgr.py              # Управление независимыми сетевыми модулями
│   └── smart_launch.py             # Умный запуск и оркестрация профилей
├── data/                           # Пресеты стратегий, сервисов (22), Hosts (60), DoH (12)
├── bin/zapret/                     # Встроенный Flowseal Zapret и payload-файлы
└── web/                            # Фронтенд панели (HTML / CSS / Vanilla JS + img/)
```

</details>

---

<div align="center">

Сделано **[sakleam1414](https://github.com/sakleam1414)** · Если панель полезна — поставьте ⭐ репозиторию!

</div>
