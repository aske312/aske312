<div align="center">

<h1>Nodera</h1>

<p><strong>Connections · Server management · Assistance</strong></p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square" alt="Windows 10 / 11" />
  <img src="https://img.shields.io/badge/Linux-amd64%20%2F%20arm64-FCC624?style=flat-square&amp;logo=linux&amp;logoColor=black" alt="Linux amd64 / arm64" />
  <img src="https://img.shields.io/badge/Assistant-AI%20%2B%20Telegram-8B5CF6?style=flat-square" alt="AI and Telegram" />
</p>

<p>Desktop client · VPS panels · Relay nodes · Assistant services</p>

</div>

---

<details>
<summary><strong>🌐 English</strong></summary>

Connect your devices, manage your servers and work with an assistant.
Nodera brings these tasks together through independent applications,
each with its own releases and updates.

### ✨ Products and installation

[📥 Download repositories and install applications](INSTALL.md#en)

| Product | Purpose | Get started |
| :--- | :--- | :--- |
| 🖥️ [**Nodera Client**](https://github.com/aske312/nodera-client-pc) | Mihomo subscriptions, TUN and Proxy on Windows | [Download installer](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), then add your subscription with **+** |
| 🛡️ [**PRO Panel**](https://github.com/aske312/pro-panel) | Subscriptions, devices and network services | [Linux archive](https://github.com/aske312/pro-panel/releases/tag/pro-latest) · [Install guide](https://github.com/aske312/pro-panel#en-install) |
| ⚡ [**Light Panel**](https://github.com/aske312/light-panel) | Personal connections and VPS monitoring | [Linux archive](https://github.com/aske312/light-panel/releases/tag/light-latest) · [Install guide](https://github.com/aske312/light-panel#en-install) |
| 🔁 [**Relay Agent**](https://github.com/aske312/agent-relay) | TCP/UDP forwarding through separate nodes | Install from your panel, or use the [standalone installer](https://github.com/aske312/agent-relay#en-install) |
| 🧠 [**AI Assistant**](https://github.com/aske312/nodera-ai-agent) | Conversations, web research and documents | PRO → Components → **AI assistant** · [Setup](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md#en) |
| ✉️ [**Telegram Bot**](https://github.com/aske312/nodera-telegram-bot) | Subscriptions, support and notifications | PRO → Components → **Telegram bot** · [Setup](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md#en) |

**Platforms:** Windows 10/11 x64 for the desktop client; Linux for panels and
Relay. See each install guide for supported operating systems and architectures.

### 🧩 How it fits together

![PRO connects the Windows client, Relay and assistant components; Light also manages Relay.](assets/overview.en.svg)

AI and Telegram are separate components. Ordinary bot commands and subscription
access work without an AI model.

### 🧰 Technology stack

| Area | Technologies |
| :--- | :--- |
| **Web interfaces** | React, TypeScript, Next.js API / vinext, Vite, Tailwind CSS, QR codes |
| **Server API** | Python 3, FastAPI, Starlette, Uvicorn, Pydantic, HTTPX, gRPC / Protobuf |
| **Windows client** | Python 3.12+, PySide6 / Qt 6, HTTPX, PyYAML, Windows DPAPI |
| **Relay nodes** | Python standard library, asyncio, TCP / UDP, authenticated control API |
| **Network services** | Mihomo, Xray-core, WireGuard / AmneziaWG, OpenVPN, IKEv2, Hysteria2, TUIC, VLESS / REALITY / XHTTP, Shadowsocks, Trojan, Snell |
| **AI and Telegram** | Chat Completions-compatible APIs, MCP, Telethon, Telegram Bot API, pypdf |
| **Data and security** | SQLite, JSON / YAML, cryptography, OpenSSL, Ed25519 signatures, Windows DPAPI |
| **Server environment** | Debian / Ubuntu, systemd, Caddy, Bash, Node.js, npm |
| **Verification** | Python unittest / pytest, Node.js test runner, TypeScript checks, ESLint, Ruff, native network and package checks |
| **Build and delivery** | Git / GitHub, manually dispatched GitHub Actions on local runners, QEMU Linux builders, Go toolchains, PyInstaller, Inno Setup, verified Release archives |

### 📚 Documentation

[Windows client](https://github.com/aske312/nodera-client-pc#readme) ·
[PRO](https://github.com/aske312/pro-panel/blob/pro/docs/README.md) ·
[Light](https://github.com/aske312/light-panel/blob/light/docs/README.md) ·
[Relay](https://github.com/aske312/agent-relay/blob/agent/docs/README.md) ·
[AI assistant](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md) ·
[Telegram Bot](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md)

</details>

<details open>
<summary><strong>🌐 Русский</strong></summary>

Подключайте устройства, управляйте серверами и работайте с ассистентом.
Nodera объединяет эти задачи в самостоятельных приложениях —
со своими релизами и обновлениями.

### ✨ Продукты и установка

[📥 Как скачать репозитории и установить приложения](INSTALL.md#ru)

| Продукт | Назначение | Начать работу |
| :--- | :--- | :--- |
| 🖥️ [**Nodera Client**](https://github.com/aske312/nodera-client-pc) | Подписки Mihomo, TUN и Proxy на Windows | [Скачайте установщик](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), затем добавьте подписку кнопкой **+** |
| 🛡️ [**PRO Panel**](https://github.com/aske312/pro-panel) | Подписки, устройства и сетевые сервисы | [Linux-архив](https://github.com/aske312/pro-panel/releases/tag/pro-latest) · [Установка](https://github.com/aske312/pro-panel#ru-install) |
| ⚡ [**Light Panel**](https://github.com/aske312/light-panel) | Персональные подключения и мониторинг VPS | [Linux-архив](https://github.com/aske312/light-panel/releases/tag/light-latest) · [Установка](https://github.com/aske312/light-panel#ru-install) |
| 🔁 [**Relay Agent**](https://github.com/aske312/agent-relay) | Пересылка TCP/UDP через отдельные узлы | Из панели или через [отдельный установщик](https://github.com/aske312/agent-relay#ru-install) |
| 🧠 [**ИИ-помощник**](https://github.com/aske312/nodera-ai-agent) | Общение, поиск в интернете и документы | PRO → Компоненты → **ИИ-ассистент** · [Настройка](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md#ru) |
| ✉️ [**Telegram-бот**](https://github.com/aske312/nodera-telegram-bot) | Подписки, поддержка и уведомления | PRO → Компоненты → **Telegram-бот** · [Настройка](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md#ru) |

**Платформы:** Windows 10/11 x64 для клиента; Linux для панелей и Relay.
Поддерживаемые ОС и архитектуры указаны в инструкции соответствующего продукта.

### 🧩 Как всё связано

![PRO объединяет Windows-клиент, Relay и компоненты ассистента; Light также управляет Relay.](assets/overview.ru.svg)

ИИ-помощник и Telegram-бот — отдельные компоненты. Обычные команды бота
и доступ к подпискам работают без модели ИИ.

### 🧰 Используемый стек

| Область | Технологии |
| :--- | :--- |
| **Веб-интерфейсы** | React, TypeScript, Next.js API / vinext, Vite, Tailwind CSS, QR-коды |
| **Серверный API** | Python 3, FastAPI, Starlette, Uvicorn, Pydantic, HTTPX, gRPC / Protobuf |
| **Windows-клиент** | Python 3.12+, PySide6 / Qt 6, HTTPX, PyYAML, Windows DPAPI |
| **Relay-узлы** | Стандартная библиотека Python, asyncio, TCP / UDP, защищённый API управления |
| **Сетевые сервисы** | Mihomo, Xray-core, WireGuard / AmneziaWG, OpenVPN, IKEv2, Hysteria2, TUIC, VLESS / REALITY / XHTTP, Shadowsocks, Trojan, Snell |
| **ИИ и Telegram** | API с поддержкой Chat Completions, MCP, Telethon, Telegram Bot API, pypdf |
| **Данные и защита** | SQLite, JSON / YAML, cryptography, OpenSSL, подписи Ed25519, Windows DPAPI |
| **Серверное окружение** | Debian / Ubuntu, systemd, Caddy, Bash, Node.js, npm |
| **Проверки** | Python unittest / pytest, тесты Node.js, проверка типов TypeScript, ESLint, Ruff, нативные сетевые и пакетные проверки |
| **Сборка и выпуск** | Git / GitHub, ручные задания GitHub Actions на локальных раннерах, Linux-сборщики QEMU, Go toolchains, PyInstaller, Inno Setup, проверяемые архивы Releases |

### 📚 Документация

[Windows-клиент](https://github.com/aske312/nodera-client-pc#readme) ·
[PRO](https://github.com/aske312/pro-panel/blob/pro/docs/README.md) ·
[Light](https://github.com/aske312/light-panel/blob/light/docs/README.md) ·
[Relay](https://github.com/aske312/agent-relay/blob/agent/docs/README.md) ·
[ИИ-помощник](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md) ·
[Telegram-бот](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md)

</details>
