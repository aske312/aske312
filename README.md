<div align="center">

# Nodera

**Connections · Server management · Assistance**

**Подключения · Управление серверами · Ассистент**

</div>

<details>
<summary><strong>English</strong></summary>

Independent applications for connecting devices, managing network services
and working with an assistant. Each product has its own releases and updates.

## Products and installation

| Product | Purpose | Installation |
| :--- | :--- | :--- |
| [**Nodera Client**](https://github.com/aske312/nodera-client-pc) | Windows client for Mihomo subscriptions, TUN and Proxy | [Download installer](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), then add your subscription with **+** |
| [**PRO Panel**](https://github.com/aske312/pro-panel) | Subscriptions, devices and network services | [Linux archive](https://github.com/aske312/pro-panel/releases/tag/pro-latest) · [Install guide](https://github.com/aske312/pro-panel#en-install) |
| [**Light Panel**](https://github.com/aske312/light-panel) | Personal protocol connections and VPS monitoring | [Linux archive](https://github.com/aske312/light-panel/releases/tag/light-latest) · [Install guide](https://github.com/aske312/light-panel#en-install) |
| [**Relay Agent**](https://github.com/aske312/agent-relay) | TCP/UDP forwarding through separate nodes | Install from your panel, or use the [standalone installer](https://github.com/aske312/agent-relay#en-install) |
| [**AI Assistant**](https://github.com/aske312/nodera-ai-agent) | Conversations, web research and documents | PRO → Components → **AI assistant**; [configure a model provider](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md#en) |
| [**Telegram Bot**](https://github.com/aske312/nodera-telegram-bot) | Subscriptions, support and notifications in Telegram | PRO → Components → **Telegram bot**; [add your bot token and start the service](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md#en) |

**Platforms:** Windows 10/11 x64 for the desktop client; Linux for the panels and
Relay. Choose the server architecture and OS listed in the product's install guide.

## How it fits together

![Nodera architecture: PRO provides subscriptions to the Windows client and manages Relay, AI and Telegram components; Light also manages Relay.](https://raw.githubusercontent.com/aske312/Nodera/main/assets/overview.en.svg)

The AI assistant and Telegram Bot are separate components. Ordinary bot commands
and subscription access work without an AI model.

## Documentation

[Windows client](https://github.com/aske312/nodera-client-pc#readme) ·
[PRO](https://github.com/aske312/pro-panel/blob/pro/docs/README.md) ·
[Light](https://github.com/aske312/light-panel/blob/light/docs/README.md) ·
[Relay](https://github.com/aske312/agent-relay/blob/agent/docs/README.md) ·
[AI assistant](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md) ·
[Telegram Bot](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md)

</details>

<details open>
<summary><strong>Русский</strong></summary>

Самостоятельные приложения для подключения устройств, управления сетевыми
сервисами и работы с ассистентом. У каждого продукта свои релизы и обновления.

## Продукты и установка

| Продукт | Назначение | Установка |
| :--- | :--- | :--- |
| [**Nodera Client**](https://github.com/aske312/nodera-client-pc) | Windows-клиент для подписок Mihomo, TUN и Proxy | [Скачайте установщик](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), затем добавьте подписку кнопкой **+** |
| [**PRO Panel**](https://github.com/aske312/pro-panel) | Подписки, устройства и сетевые сервисы | [Linux-архив](https://github.com/aske312/pro-panel/releases/tag/pro-latest) · [Инструкция установки](https://github.com/aske312/pro-panel#ru-install) |
| [**Light Panel**](https://github.com/aske312/light-panel) | Персональные подключения и мониторинг VPS | [Linux-архив](https://github.com/aske312/light-panel/releases/tag/light-latest) · [Инструкция установки](https://github.com/aske312/light-panel#ru-install) |
| [**Relay Agent**](https://github.com/aske312/agent-relay) | Пересылка TCP/UDP через отдельные узлы | Установите из панели или используйте [отдельный установщик](https://github.com/aske312/agent-relay#ru-install) |
| [**ИИ-помощник**](https://github.com/aske312/nodera-ai-agent) | Общение, поиск в интернете и документы | PRO → Компоненты → **ИИ-ассистент**; [настройте провайдера модели](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md#ru) |
| [**Telegram-бот**](https://github.com/aske312/nodera-telegram-bot) | Подписки, поддержка и уведомления в Telegram | PRO → Компоненты → **Telegram-бот**; [укажите токен и запустите службу](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md#ru) |

**Платформы:** Windows 10/11 x64 для клиента; Linux для панелей и Relay.
Поддерживаемые ОС и архитектуры сервера указаны в инструкции соответствующего продукта.

## Как всё связано

![Схема Nodera: PRO выдаёт подписки Windows-клиенту и управляет Relay, ИИ и Telegram-компонентами; Light также управляет Relay.](https://raw.githubusercontent.com/aske312/Nodera/main/assets/overview.ru.svg)

ИИ-помощник и Telegram-бот — отдельные компоненты. Обычные команды бота
и доступ к подпискам работают без модели ИИ.

## Документация

[Windows-клиент](https://github.com/aske312/nodera-client-pc#readme) ·
[PRO](https://github.com/aske312/pro-panel/blob/pro/docs/README.md) ·
[Light](https://github.com/aske312/light-panel/blob/light/docs/README.md) ·
[Relay](https://github.com/aske312/agent-relay/blob/agent/docs/README.md) ·
[ИИ-помощник](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md) ·
[Telegram-бот](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md)

</details>
