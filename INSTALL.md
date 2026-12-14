# Install from Git · Установка через Git

[English](#en) · [Русский](#ru) · [Nodera](README.md)

<a id="en"></a>

## English

### 1. Git and repository access

Install [Git](https://git-scm.com/downloads) and [GitHub CLI](https://cli.github.com/).
On each machine, sign in with the GitHub account that has access to the repositories:

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
gh auth status
```

This also configures HTTPS cloning of private repositories. Keep credentials in
the credential helper; do not put a token into a clone URL or this document.

For Linux server installation, use a root session and authenticate **inside that
session**. On Debian/Ubuntu, prepare Git and GitHub CLI as follows
(skip `sudo -i` if you are already root):

```bash
sudo -i
apt-get update
apt-get install -y git gh
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
mkdir -p /opt/nodera-src
cd /opt/nodera-src
```

Choose **PRO or Light** for a server and run the corresponding section.
Their installers prepare system dependencies and build the application locally.

<a id="pro-en"></a>

### 2. PRO Panel — Linux

Use the prepared root session. Requirements: Ubuntu Server 22.04/24.04/26.04
or Debian 12/13, amd64/arm64, systemd, at least 1 GB RAM and 5 GB of disk space.

```bash
cd /opt/nodera-src
git clone --single-branch --branch pro https://github.com/aske312/pro-panel.git
cd pro-panel
bash scripts/install-panel.sh
python3 /opt/vps-control/api/pro_release_source.py configure
vps-control status
vps-control verify
```

Run the installer from this full clone. Follow its setup prompts; the `configure`
command sets access for subsequent application and component updates.

<a id="light-en"></a>

### 3. Light Panel — Linux

Use the prepared root session. Requirements: Debian 13 or Ubuntu Server
22.04/24.04, amd64/arm64, systemd, at least 1 GB RAM and 5 GB of disk space.

```bash
cd /opt/nodera-src
git clone --single-branch --branch light https://github.com/aske312/light-panel.git
cd light-panel
bash scripts/install-panel.sh
vps-control release-access
vps-control status
vps-control verify
```

Run the installer from this full clone. `release-access` configures access to updates.

<a id="relay-en"></a>

### 4. Relay Agent — Linux

Requirements: Debian/Ubuntu, Python 3.11+, systemd, root and a public IPv4 address.
Replace `PUBLIC_IPV4` with this server's address:

```bash
cd /opt/nodera-src
git clone --single-branch --branch agent https://github.com/aske312/agent-relay.git
cd agent-relay
bash install.sh --public-ip PUBLIC_IPV4
systemctl status vps-control-relay-agent
```

Add the installed node to your panel using its connection settings.

<a id="client-en"></a>

### 5. Nodera Client — Windows

Use PowerShell with Git, GitHub CLI, Python 3.12 and
[Inno Setup 6.7+](https://jrsoftware.org/isinfo.php) installed.
Complete the GitHub login from section 1 under your Windows account.
Install Inno Setup 6 to its default location, or make `ISCC.exe` available on PATH.

```powershell
git clone --single-branch --branch pc-prod https://github.com/aske312/nodera-client-pc.git
cd nodera-client-pc
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Installer
Start-Process .\dist\installers\Nodera-Setup.exe -Wait
```

The build script prepares the embedded core, builds the application and creates
the installer. After installation, open Nodera and add your subscription with **+**.

<a id="ai-en"></a>

### 6. AI Assistant — Git runtime

Use Python 3.12 and an authenticated Git account. On Linux:

```bash
git clone --single-branch --branch ai-agent https://github.com/aske312/nodera-ai-agent.git
cd nodera-ai-agent
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python runner.py --self-check
```

This prepares and checks the independent runtime. In PRO, install/activate
**AI assistant** through component management and configure the provider, model
and API key. PRO manages its pinned runtime and service configuration; do not copy
files from this clone over the managed installation.
For direct runtime integration, see [usage](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md).

<a id="bot-en"></a>

### 7. Telegram Bot — Git runtime

Use Python 3.12 and an authenticated Git account. On Linux:

```bash
git clone --single-branch --branch bot https://github.com/aske312/nodera-telegram-bot.git
cd nodera-telegram-bot
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python bot.py --self-check
```

This prepares and checks the runtime without starting message polling. PRO
manages the working bot service: install/activate **Telegram bot**, set the Bot API
token and user access, then start the service. Configuration is supplied by the
host; a clone alone does not create it.
[Setup](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md).

---

<a id="ru"></a>

## Русский

### 1. Git и доступ к репозиториям

Установите [Git](https://git-scm.com/downloads) и [GitHub CLI](https://cli.github.com/).
На каждой машине войдите в аккаунт GitHub, у которого есть доступ к репозиториям:

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
gh auth status
```

После этого через HTTPS можно клонировать и приватные репозитории. Учётные
данные хранит credential helper; токен не нужно вписывать в URL или инструкцию.

Для установки на Linux-сервер используйте root-сессию и авторизуйте GitHub
**внутри неё**. Подготовка на Debian/Ubuntu
(если вы уже root, пропустите `sudo -i`):

```bash
sudo -i
apt-get update
apt-get install -y git gh
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
mkdir -p /opt/nodera-src
cd /opt/nodera-src
```

Для конкретного сервера выберите **PRO или Light** и выполните соответствующий
раздел. Установщик подготовит системные зависимости и соберёт приложение локально.

<a id="pro-ru"></a>

### 2. PRO Panel — Linux

Используйте подготовленную root-сессию. Требования: Ubuntu Server 22.04/24.04/26.04
или Debian 12/13, amd64/arm64, systemd, минимум 1 ГБ RAM и 5 ГБ диска.

```bash
cd /opt/nodera-src
git clone --single-branch --branch pro https://github.com/aske312/pro-panel.git
cd pro-panel
bash scripts/install-panel.sh
python3 /opt/vps-control/api/pro_release_source.py configure
vps-control status
vps-control verify
```

Запускайте установщик из полного клона и следуйте его подсказкам.
Команда `configure` настраивает доступ для последующих обновлений приложения
и компонентов.

<a id="light-ru"></a>

### 3. Light Panel — Linux

Используйте подготовленную root-сессию. Требования: Debian 13 или Ubuntu Server
22.04/24.04, amd64/arm64, systemd, минимум 1 ГБ RAM и 5 ГБ диска.

```bash
cd /opt/nodera-src
git clone --single-branch --branch light https://github.com/aske312/light-panel.git
cd light-panel
bash scripts/install-panel.sh
vps-control release-access
vps-control status
vps-control verify
```

Запускайте установщик из полного клона. `release-access` настраивает доступ к обновлениям.

<a id="relay-ru"></a>

### 4. Relay Agent — Linux

Требования: Debian/Ubuntu, Python 3.11+, systemd, root и публичный IPv4.
Подставьте адрес этого сервера вместо `PUBLIC_IPV4`:

```bash
cd /opt/nodera-src
git clone --single-branch --branch agent https://github.com/aske312/agent-relay.git
cd agent-relay
bash install.sh --public-ip PUBLIC_IPV4
systemctl status vps-control-relay-agent
```

После установки добавьте узел в панель, используя его параметры подключения.

<a id="client-ru"></a>

### 5. Nodera Client — Windows

Используйте PowerShell. Нужны Git, GitHub CLI, Python 3.12 и
[Inno Setup 6.7+](https://jrsoftware.org/isinfo.php).
Авторизацию из первого раздела выполните под своей учётной записью Windows.
Установите Inno Setup 6 в стандартный каталог либо добавьте `ISCC.exe` в PATH.

```powershell
git clone --single-branch --branch pc-prod https://github.com/aske312/nodera-client-pc.git
cd nodera-client-pc
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1 -Installer
Start-Process .\dist\installers\Nodera-Setup.exe -Wait
```

Скрипт подготовит встроенное ядро, соберёт приложение и создаст установщик.
После установки откройте Nodera и добавьте подписку кнопкой **+**.

<a id="ai-ru"></a>

### 6. ИИ-помощник — runtime из Git

Нужны Python 3.12 и авторизованный Git. На Linux:

```bash
git clone --single-branch --branch ai-agent https://github.com/aske312/nodera-ai-agent.git
cd nodera-ai-agent
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python runner.py --self-check
```

Команды подготавливают и проверяют отдельный runtime. В PRO установите/активируйте
**ИИ-ассистент** через управление компонентами и задайте провайдера, модель и
API-ключ. PRO управляет закреплённой версией runtime и конфигурацией службы;
файлы из клона не нужно копировать поверх управляемой установки.
Прямое подключение runtime описано в [инструкции](https://github.com/aske312/nodera-ai-agent/blob/ai-agent/docs/USAGE.md).

<a id="bot-ru"></a>

### 7. Telegram-бот — runtime из Git

Нужны Python 3.12 и авторизованный Git. На Linux:

```bash
git clone --single-branch --branch bot https://github.com/aske312/nodera-telegram-bot.git
cd nodera-telegram-bot
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python bot.py --self-check
```

Команды подготавливают и проверяют runtime, не запуская получение сообщений.
Рабочей службой управляет PRO: установите/активируйте **Telegram-бот**, задайте
токен Bot API и права пользователей, затем запустите службу. Настройки передаёт
хост-приложение; одного клонирования для этого недостаточно.
[Настройка](https://github.com/aske312/nodera-telegram-bot/blob/bot/docs/USAGE.md).
