<div align="center">

<img src="https://media1.tenor.com/m/4Z5h7F1-vB0AAAAC/lupin-the-third-lupin.gif" width="180" alt="Lupin III" />

# 🏴‍☠️ Lupin — Telegram Bot for qBittorrent Control

**Zero-dependency Python bot (`python:3.12-slim`) to control your qBittorrent server from Telegram via Docker Compose.**

[![Python](https://img.shields.io/badge/Python-3.12--slim-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://hub.docker.com/_/python)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![qBittorrent](https://img.shields.io/badge/qBittorrent-Web%20UI-2F67BA?style=for-the-badge&logo=qbittorrent&logoColor=white)](https://www.qbittorrent.org/)
[![TrueNAS SCALE](https://img.shields.io/badge/TrueNAS-SCALE-0095D5?style=for-the-badge&logo=truenas&logoColor=white)](https://www.truenas.com/truenas-scale/)

[🇺🇸 English](#-english) • [🇧🇷 Português](#-português)

</div>

---

## 📸 Screenshots

<div align="center">

| 1. Category Selector | 2. Live Progress Dashboard | 3. Safe Delete Confirmation |
| :---: | :---: | :---: |
| <img width="260" alt="Category Selector" src="https://github.com/user-attachments/assets/776e743b-58da-4e90-baa9-3ffd8416a532" /> | <img width="260" alt="Live Dashboard" src="https://github.com/user-attachments/assets/4f6c591a-56f1-4fff-9653-a160ab1fc609" /> | <img width="260" alt="Delete Confirmation" src="https://github.com/user-attachments/assets/aa3aeb03-dbb6-4200-b35c-bbdbe05b0764" /> |

</div>

---

<a name="-english"></a>

# 🇺🇸 Lupin — Telegram Bot for qBittorrent Control

**Lupin** is a lightweight Python bot (zero external dependencies, running directly on `python:3.12-slim`) designed to manage your **qBittorrent** server via Telegram using Docker Compose — ideal for **TrueNAS SCALE**, CasaOS, Portainer, Ubuntu Server, or Raspberry Pi.

### ✨ Features

| Feature | Description |
| :--- | :--- |
| 🧲 **Quick Additions** | Send `magnet:?` links or `.torrent` files directly in the chat. |
| 🗂️ **Category Selector** | Pick via inline buttons (`Filmes`, `series`, `Animes`, `Animations`, or `No category`) — or prefix the link/file with the category name (e.g., `filmes magnet:?xt=...`). |
| 📊 **Visual Dashboard** | Progress bars (`▓▓▓▓▓░░░░░`), live download/upload speeds, ETA, torrent state, and one-tap category filtering (`/status`). |
| ⏯️ **Full Playback Control** | Pause or resume torrents individually (`#1`, `#2`...) or all at once via `/pausar` and `/retomar`. |
| 🗑️ **Safe Deletion** | Two-step confirmation to remove only the `.torrent` entry or wipe **torrent + downloaded files** from disk. |
| 🔒 **Whitelist Security** | Restricts bot interaction strictly to authorized numeric Telegram user IDs (`ALLOWED_USERS`). |

---

### 📋 Prerequisites

* A server running **Docker / Docker Compose** (or **TrueNAS SCALE**).
* A **qBittorrent** instance with the **Web UI** enabled and reachable over your local network.
* A **Telegram** account.

---

### 🛠️ Step 1: Create Your Bot on Telegram (`@BotFather`)

1. Open Telegram and search for the official **`@BotFather`** bot (with the blue verification badge).
2. Tap **Start** (or send `/start`) and run:
   ```text
   /newbot
   ```
3. Enter a **display name** for your bot (e.g., `Lupin qBittorrent`).
4. Enter a unique **username** ending in `bot` (e.g., `lupin_qbit_bot`).
5. Copy the **HTTP API Token** returned by `@BotFather`:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

> [!IMPORTANT]
> Keep your `BOT_TOKEN` private. Never commit your real token to a public repository.

---

### 🆔 Step 2: Find Your Telegram User ID

1. Search for **`@userinfobot`** or **`@getidsbot`** on Telegram and tap **Start**.
2. Copy your numeric **`Id:`** field (a 9- to 10-digit number, e.g., `7914243274`).

> [!TIP]
> To authorize multiple users (e.g., household members), separate the IDs with commas: `7914243274,9876543210`.

---

### ⚙️ Step 3: Check Your qBittorrent Settings

Open your **qBittorrent Web UI** in a browser (e.g., `http://192.168.1.100:8080`) and note:

* **Full URL** (no trailing slash): `http://SERVER_IP:PORT`
* **Web UI Username** (default: `admin`)
* **Web UI Password**

*(Optional, recommended)* Create categories in qBittorrent matching the exact names used by the bot so downloads route automatically to the right folders:

`Filmes` • `series` • `Animes` • `Animations`

---

### 🚀 Step 4: Install and Run the Bot

#### Option A — TrueNAS SCALE (via Custom App / YAML)

1. Open your **TrueNAS SCALE** web dashboard and go to **Apps** → **Discover Apps**.
2. Click the three-dot menu (`⋮`) in the top-right corner and select **Install via YAML** (or **Custom App**).
3. Set **Application Name** to `lupin` (or `qbit-bot`).
4. Paste the full contents of [`docker-compose.yml`](./docker-compose.yml) from this repository.
5. Update the 5 environment variables under `environment:`:
   ```yaml
   environment:
     - QBIT_URL=[http://192.168.1.100:8080](http://192.168.1.100:8080)
     - QBIT_USER=admin
     - QBIT_PASSWORD=YOUR_QBITTORRENT_PASSWORD
     - BOT_TOKEN=1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     - ALLOWED_USERS=7914243274
   ```
6. Click **Save** and wait until the app status changes to **Running**.

#### Option B — Linux / Ubuntu / Debian / Portainer

1. Clone this repository:
   ```bash
   git clone [https://github.com/GJRibeiroP/YOUR_REPOSITORY.git](https://github.com/GJRibeiroP/YOUR_REPOSITORY.git)
   cd YOUR_REPOSITORY
   ```
2. Edit `docker-compose.yml` with your `BOT_TOKEN`, `ALLOWED_USERS`, and qBittorrent credentials:
   ```bash
   nano docker-compose.yml
   ```
3. Start the container in detached mode and check the logs:
   ```bash
   docker compose up -d
   docker compose logs -f
   ```
   Expected log output:
   ```text
   Bot iniciado com opcao de deletar torrent e painel visual...
   ```

---

### 📱 Step 5: Commands & Usage

| Command / Input | Action |
| :--- | :--- |
| `/start` | Check if the bot is online and view quick instructions. |
| `/status` | Open the interactive dashboard with progress bars, speeds, filters, and controls. |
| `/pausar` | Pause all active torrents at once. |
| `/retomar` | Resume all paused torrents at once. |
| `magnet:?xt=...` or `.torrent` | Opens the inline category selector menu. |
| `filmes magnet:?xt=...` | Direct add (skips buttons) — also works with `series`, `animes`, `animations`. |

---

### 🔧 Troubleshooting

> [!WARNING]
> **Using `localhost` inside Docker will fail.** Always use your server's LAN IP in `QBIT_URL` (e.g., `http://192.168.1.100:8080`).

* **The bot doesn't reply on Telegram:** Verify your numeric Telegram ID in `ALLOWED_USERS` and ensure no second instance is polling with the same `BOT_TOKEN`.
* **Errors when adding magnets or opening `/status`:** Confirm the container can reach `QBIT_URL` over the local network and verify your Web UI username and password.

---
---

<div align="center">

<img src="https://media1.tenor.com/m/M_K5p7X8k2EAAAAC/lupin-iii-jigen.gif" width="180" alt="Lupin & Jigen" />

</div>

<a name="-português"></a>

# 🇧🇷 Lupin — Bot de Controle do qBittorrent via Telegram

O **Lupin** é um bot leve em Python (zero dependências externas, rodando direto em `python:3.12-slim`) para gerenciar seu servidor **qBittorrent** pelo Telegram via Docker Compose — ideal para **TrueNAS SCALE**, CasaOS, Portainer, Ubuntu Server ou Raspberry Pi.

### ✨ Funcionalidades

| Recurso | Descrição |
| :--- | :--- |
| 🧲 **Adição Rápida** | Envie links `magnet:?` ou arquivos `.torrent` diretamente no chat. |
| 🗂️ **Seletor de Categorias** | Escolha por botões inline (`Filmes`, `series`, `Animes`, `Animations` ou `Sem categoria`) — ou escreva a categoria antes do link/arquivo (ex.: `filmes magnet:?xt=...`). |
| 📊 **Painel Visual (`/status`)** | Barras de progresso (`▓▓▓▓▓░░░░░`), velocidade de download/upload, tempo restante (ETA), estado e filtro por categoria com um clique. |
| ⏯️ **Controle Total** | Pause ou retome downloads individualmente (`#1`, `#2`...) ou todos de uma vez com `/pausar` e `/retomar`. |
| 🗑️ **Exclusão Segura** | Confirmação em duas etapas para remover apenas o `.torrent` da lista ou apagar o **torrent + arquivos baixados** do disco. |
| 🔒 **Controle de Acesso** | Apenas os IDs numéricos autorizados em `ALLOWED_USERS` conseguem operar o bot. |

---

### 📋 Pré-requisitos

* Um servidor com **Docker / Docker Compose** (ou **TrueNAS SCALE**).
* Uma instância do **qBittorrent** com a **Web UI** ativada e acessível na rede local pelo container.
* Uma conta no **Telegram**.

---

### 🛠️ Passo 1: Criar o Bot no Telegram (`@BotFather`)

1. Abra o Telegram, procure por **`@BotFather`** (com selo de verificação azul) e clique em **Começar**.
2. Envie o comando:
   ```text
   /newbot
   ```
3. Digite o **nome de exibição** do seu bot (exemplo: `Lupin qBittorrent`).
4. Digite o **nome de usuário (username)** terminando obrigatoriamente com `bot` (exemplo: `lupin_qbit_bot`).
5. Copie o **Token HTTP API** retornado:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```

> [!IMPORTANT]
> Mantenha seu `BOT_TOKEN` em segredo. Nunca envie seu token real para um repositório público.

---

### 🆔 Passo 2: Descobrir o seu ID do Telegram

1. No Telegram, procure por **`@userinfobot`** ou **`@getidsbot`** e clique em **Começar**.
2. Copie o número do campo **`Id:`** (9 a 10 dígitos, exemplo: `7914243274`).

> [!TIP]
> Para autorizar mais de uma pessoa (ex.: familiares), separe os IDs por vírgula: `7914243274,9876543210`.

---

### ⚙️ Passo 3: Conferir os dados do qBittorrent

Abra a interface web do seu **qBittorrent** no navegador (exemplo: `http://192.168.1.100:8080`) e anote:

* **URL completa** (sem barra no final): `http://IP_DO_SERVIDOR:PORTA`
* **Usuário** da Web UI (padrão: `admin`)
* **Senha** da Web UI

*(Opcional, mas recomendado)* Crie as categorias no qBittorrent com os nomes exatos usados pelo bot para que cada mídia vá para a pasta correta:

`Filmes` • `series` • `Animes` • `Animations`

---

### 🚀 Passo 4: Instalar e Rodar o Bot

#### Opção A — No TrueNAS SCALE (via Custom App / YAML)

1. Acesse o painel web do **TrueNAS SCALE** e vá em **Apps** → **Discover Apps**.
2. No canto superior direito, clique nos três pontinhos (`⋮`) e selecione **Install via YAML** (ou **Custom App**).
3. Em **Application Name**, digite `lupin` (ou `qbit-bot`).
4. Cole todo o conteúdo do arquivo [`docker-compose.yml`](./docker-compose.yml) deste repositório.
5. Edite as 5 variáveis na seção `environment:`:
   ```yaml
   environment:
     - QBIT_URL=[http://192.168.1.100:8080](http://192.168.1.100:8080)
     - QBIT_USER=admin
     - QBIT_PASSWORD=SUA_SENHA_QBITTORRENT
     - BOT_TOKEN=1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     - ALLOWED_USERS=7914243274
   ```
6. Clique em **Save** e aguarde o status mudar para **Running**.

#### Opção B — Em Linux / Ubuntu / Debian / Portainer

1. Clone este repositório:
   ```bash
   git clone [https://github.com/GJRibeiroP/SEU_REPOSITORIO.git](https://github.com/GJRibeiroP/SEU_REPOSITORIO.git)
   cd SEU_REPOSITORIO
   ```
2. Edite o arquivo `docker-compose.yml` com seu `BOT_TOKEN`, `ALLOWED_USERS` e dados do qBittorrent:
   ```bash
   nano docker-compose.yml
   ```
3. Inicie o container em segundo plano e acompanhe os logs:
   ```bash
   docker compose up -d
   docker compose logs -f
   ```
   Mensagem esperada:
   ```text
   Bot iniciado com opcao de deletar torrent e painel visual...
   ```

---

### 📱 Passo 5: Comandos e Como Usar

| Comando / Entrada | Ação |
| :--- | :--- |
| `/start` | Verifica se o bot está online e mostra as instruções rápidas. |
| `/status` | Abre o painel interativo com progresso, velocidades, filtros e controles. |
| `/pausar` | Pausa todos os torrents de uma vez. |
| `/retomar` | Retoma todos os torrents de uma vez. |
| `magnet:?xt=...` ou `.torrent` | Abre o menu de botões para escolher a categoria. |
| `filmes magnet:?xt=...` | Envio direto sem clicar em botões — funciona também com `series`, `animes`, `animations`. |

---

### 🔧 Solução de Problemas Comuns

> [!WARNING]
> **Não use `localhost` ou `127.0.0.1` dentro do Docker.** Informe sempre o IP real do servidor na rede local em `QBIT_URL` (ex.: `http://192.168.1.100:8080`).

* **O bot não responde no Telegram:** Confira se o seu ID numérico está correto em `ALLOWED_USERS` e garanta que não há outro container rodando com o mesmo `BOT_TOKEN`.
* **Erro ao enviar magnet ou abrir `/status`:** Confirme se o container alcança o `QBIT_URL` na rede local e revise usuário e senha da Web UI do qBittorrent.
