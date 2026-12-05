<div align="center">

# ⚡ ZapretBridge (v2.1.0-rust)

**Нативная панель управления обходом для Windows (Rust + WebView2): Flowseal Zapret v2 + Zapret Оркестратор + AmneziaWG / WARP + VLESS + Steer + Hosts / DoH**

[![Release](https://img.shields.io/badge/Release-v2.1.0--rust-2563EB?style=for-the-badge)](https://github.com/sakleam1414/ZapretBridge/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sakleam1414/ZapretBridge/releases/latest)
[![Flowseal](https://img.shields.io/badge/Zapret-winws2%20%2B%20zapret--auto.lua-10B981?style=for-the-badge)](https://github.com/bol-van/zapret2)
[![UI](https://img.shields.io/badge/UI-Edge%20WebView2-0EA5E9?style=for-the-badge)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

<br/>

[![Скачать ZapretBridge-Rust.exe](https://img.shields.io/badge/⬇_Скачать_ZapretBridge--Rust.exe_(~5.6_МБ)-10B981?style=for-the-badge)](https://github.com/sakleam1414/ZapretBridge/releases/latest)

*Быстрая нативная панель без Python: динамический DPI-оркестратор по доменам, бесплатный AmneziaWG / WARP, VLESS/Reality/Hysteria2, раздельная маршрутизация `sing-box` (66 сервисов + свои сайты), `Hosts`, шифрованный DNS (`DoH` / `Adblock DNS`), `TG WS Proxy` и ETW-монитор трафика.*

</div>

---

## 🔥 Что нового в v2.1.0-rust

- **Zapret Оркестратор (`winws2 + zapret-auto.lua`):** автоперебор стратегий (`circular`) отдельно под каждый домен при обнаружении DPI-сбоев (`TCP RST`, ретрансмиссии, HTTP-редиректы, молчание QUIC UDP), сохранение базы доменов (`orchestrator_state.json`), закрепление стратегий и живой лог `[ZB_ORCH]`.
- **Связка Zapret → Cloudflare WARP (UDP):** приоритетный UDP-обход (`ACTIVE_GAME × 12`) портов Cloudflare WARP (`500, 854–987, 2408, 4500`) для AmneziaWG с привязкой и тестированием в 1 клик.
- **6 категорий маршрутизации (66 сервисов) + «Свои сайты и домены (URL)»:** расширенная карта сервисов в AmneziaWG и VLESS с поддержкой вставки любых `https://...` ссылок и подсетей.
- **Автономный единый бинарник `ZapretBridge-Rust.exe` (~5.6 МБ):** веб-интерфейс и каталоги пресетов встроены внутрь `.exe` — при обновлении или запуске из новой папки файлы `web/` и `data/presets_*.json` распаковываются автоматически без потери ваших конфигов.
- **Фиксы стабильности и UI:** реальные домены в результатах авто-теста Zapret, исправленный журнал событий, фикс переключателей, ровная сетка настроек `2×2` и корректная работа при кириллице в пути (например, `Рабочий стол`).

---

## 📦 Установка и обновление

1. Скачайте **`ZapretBridge-Rust.exe`** со страницы **[Releases](https://github.com/sakleam1414/ZapretBridge/releases/latest)**.
2. Поместите файл в удобную папку (или замените старый `ZapretBridge-Rust.exe` — ваши настройки в `data/` сохранятся) и запустите от имени **Администратора** (нужно для драйвера `WinDivert`, `TUN` и `hosts`).
3. Веб-интерфейс (`web/`), пресеты сервисов и Lua-оркестратор распакуются и обновятся автоматически при запуске.

---

<div align="center">

Сделано **[sakleam1414](https://github.com/sakleam1414)** · Если панель полезна — поставьте ⭐ репозиторию!

</div>
