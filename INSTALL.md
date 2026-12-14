# Download and installation · Скачивание и установка

[English](#en) · [Русский](#ru) · [Nodera overview](README.md)

<a id="en"></a>

## English

### Download an application

Open the product's **Releases** page, open the required release and expand
**Assets**. Download the installer or archive for your operating system and
architecture. **Source code (zip)** contains source files, not a prepared installer.

| Product | What to download / how to install |
| :--- | :--- |
| **Nodera Client** | [Download `Nodera-Setup.exe`](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), run it on Windows, then add your subscription with **+** |
| **PRO Panel** | [PRO Releases](https://github.com/aske312/pro-panel/releases/tag/pro-latest) → `vps-control-pro-linux-amd64.tar.gz` or `vps-control-pro-linux-arm64.tar.gz`; copy to your server and follow the commands below |
| **Light Panel** | [Light Releases](https://github.com/aske312/light-panel/releases/tag/light-latest) → `vps-control-light-linux-amd64.tar.gz` or `vps-control-light-linux-arm64.tar.gz`; copy to your server and follow the commands below |
| **Relay Agent** | Install from the Agent section of your panel, or clone its repository using the table below and run `sudo bash install.sh --public-ip PUBLIC_IPV4` inside `agent-relay` |
| **AI Assistant** | In PRO: Components → **AI assistant** → install → configure the model provider |
| **Telegram Bot** | In PRO: Components → **Telegram bot** → install → enter your bot token → start the service |

For PRO, run these commands on the Linux server in the directory containing the
downloaded archive. This example uses amd64; replace the filename for arm64:

```bash
tar -xzf vps-control-pro-linux-amd64.tar.gz
sudo bash vps-control-release/scripts/vps-control.sh install-release "$PWD/vps-control-pro-linux-amd64.tar.gz"
sudo python3 /opt/vps-control/api/pro_release_source.py configure
```

For Light, run as root in the directory containing the downloaded archive:

```bash
tar -xzf vps-control-light-linux-amd64.tar.gz
bash vps-control-release/scripts/vps-control.sh install-release "$PWD/vps-control-light-linux-amd64.tar.gz"
vps-control release-access
```

### Download a repository

Install [Git](https://git-scm.com/downloads), open a terminal in your chosen
working directory and run **one** of the commands below. Each command creates
a directory with the repository's name; enter it with `cd REPOSITORY_NAME`.

| Repository | Stable source download |
| :--- | :--- |
| Nodera Client | `git clone --single-branch --branch pc-prod https://github.com/aske312/nodera-client-pc.git` |
| PRO Panel | `git clone --single-branch --branch pro https://github.com/aske312/pro-panel.git` |
| Light Panel | `git clone --single-branch --branch light https://github.com/aske312/light-panel.git` |
| Relay Agent | `git clone --single-branch --branch agent https://github.com/aske312/agent-relay.git` |
| AI Assistant | `git clone --single-branch --branch ai-agent https://github.com/aske312/nodera-ai-agent.git` |
| Telegram Bot | `git clone --single-branch --branch bot https://github.com/aske312/nodera-telegram-bot.git` |

For Relay, replace `PUBLIC_IPV4` with the server's public IPv4 address:

```bash
cd agent-relay
sudo bash install.sh --public-ip PUBLIC_IPV4
```

Without Git, open the repository → **Code → Download ZIP**, then extract the
archive. Cloning and ZIP download provide source files. For everyday installation
of the desktop client and panels, use the prepared packages above.

---

<a id="ru"></a>

## Русский

### Скачать приложение

Откройте **Releases** нужного продукта, выберите выпуск и раскройте **Assets**.
Скачайте установщик или архив под свою ОС и архитектуру.
**Source code (zip)** — архив исходников, а не готовый установщик.

| Продукт | Что скачать / как установить |
| :--- | :--- |
| **Nodera Client** | [Скачайте `Nodera-Setup.exe`](https://github.com/aske312/nodera-client-pc/releases/latest/download/Nodera-Setup.exe), запустите в Windows, затем добавьте подписку кнопкой **+** |
| **PRO Panel** | [Релизы PRO](https://github.com/aske312/pro-panel/releases/tag/pro-latest) → `vps-control-pro-linux-amd64.tar.gz` или `vps-control-pro-linux-arm64.tar.gz`; перенесите архив на сервер и выполните команды ниже |
| **Light Panel** | [Релизы Light](https://github.com/aske312/light-panel/releases/tag/light-latest) → `vps-control-light-linux-amd64.tar.gz` или `vps-control-light-linux-arm64.tar.gz`; перенесите архив на сервер и выполните команды ниже |
| **Relay Agent** | Установите из раздела Agent в панели либо скачайте репозиторий командой из таблицы ниже и выполните `sudo bash install.sh --public-ip PUBLIC_IPV4` внутри каталога `agent-relay` |
| **ИИ-помощник** | В PRO: Компоненты → **ИИ-ассистент** → установить → настроить провайдера модели |
| **Telegram-бот** | В PRO: Компоненты → **Telegram-бот** → установить → указать токен бота → запустить службу |

Для PRO выполните на Linux-сервере, в каталоге со скачанным архивом.
Пример для amd64; для arm64 замените имя файла:

```bash
tar -xzf vps-control-pro-linux-amd64.tar.gz
sudo bash vps-control-release/scripts/vps-control.sh install-release "$PWD/vps-control-pro-linux-amd64.tar.gz"
sudo python3 /opt/vps-control/api/pro_release_source.py configure
```

Для Light выполните от root, в каталоге со скачанным архивом:

```bash
tar -xzf vps-control-light-linux-amd64.tar.gz
bash vps-control-release/scripts/vps-control.sh install-release "$PWD/vps-control-light-linux-amd64.tar.gz"
vps-control release-access
```

### Скачать репозиторий

Установите [Git](https://git-scm.com/downloads), откройте терминал в выбранной
рабочей папке и выполните **одну** команду из таблицы. Появится каталог с именем
репозитория; перейдите в него командой `cd ИМЯ_РЕПОЗИТОРИЯ`.

| Репозиторий | Команда скачивания стабильных исходников |
| :--- | :--- |
| Nodera Client | `git clone --single-branch --branch pc-prod https://github.com/aske312/nodera-client-pc.git` |
| PRO Panel | `git clone --single-branch --branch pro https://github.com/aske312/pro-panel.git` |
| Light Panel | `git clone --single-branch --branch light https://github.com/aske312/light-panel.git` |
| Relay Agent | `git clone --single-branch --branch agent https://github.com/aske312/agent-relay.git` |
| ИИ-помощник | `git clone --single-branch --branch ai-agent https://github.com/aske312/nodera-ai-agent.git` |
| Telegram-бот | `git clone --single-branch --branch bot https://github.com/aske312/nodera-telegram-bot.git` |

Для Relay подставьте публичный IPv4 сервера вместо `PUBLIC_IPV4`:

```bash
cd agent-relay
sudo bash install.sh --public-ip PUBLIC_IPV4
```

Без Git: откройте репозиторий → **Code → Download ZIP**, затем распакуйте архив.
Клонирование и ZIP дают исходники. Для обычной установки клиента и панелей
используйте готовые пакеты из первого раздела.
