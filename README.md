# 🏴‍☠️ Lupin — Telegram Bot for qBittorrent Control

**Lupin** is a lightweight Python bot (zero external dependencies, running directly on `python:3.12-slim`) designed to manage your **qBittorrent** server via Telegram using Docker Compose (ideal for **TrueNAS SCALE**, CasaOS, Portainer, Ubuntu Server, or Raspberry Pi).

---

## ✨ Features

- 🧲 **Quick download additions:** send `magnet:?` links or `.torrent` files directly in the chat.
- <img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/ebf22a41-1bd4-443c-8f37-e18358f1c860" />

- 🗂️ **Interactive category selector:** pick a category via inline buttons (`Filmes`, `series`, `Animes`, `Animations`, or `No category`) — or type the category name before the link/file (e.g., `filmes magnet:?xt=...`) to add it immediately.
- 📊 **Real-time visual dashboard (`/status`):**
- <img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/b0e3fe47-b90a-4d7c-97a0-e7c67694ecc9" />

  - Progress bar (`▓▓▓▓▓░░░░░`), download/upload speeds, ETA, and status for each torrent.
  - One-tap filtering by category.
- ⏯️ **Individual and bulk controls:** pause or resume downloads individually using the `#1`, `#2`... buttons, or manage everything at once with `/pausar` and `/retomar`.
- 🗑️ **Safe deletion with confirmation:** choose between removing only the `.torrent` from the list or deleting both the **torrent + downloaded files** from disk.
- <img width="768" height="1376" alt="image" src="https://github.com/user-attachments/assets/a4d055cd-ddad-4c9c-bcf2-5026a12165d7" />

- 🔒 **Access control (Whitelist):** only authorized Telegram user IDs can interact with the bot.

---

## 📋 Prerequisites

Before deploying the container, make sure you have:
1. A server running **Docker / Docker Compose** (or **TrueNAS SCALE**).
2. A **qBittorrent** instance with the **Web UI** enabled and reachable over your local network.
3. A **Telegram** account.

---

## 🛠️ Step 1: Create Your Bot on Telegram (`@BotFather`)

1. Open Telegram and search for the official **`@BotFather`** bot (with the blue verification badge).
2. Tap **Start** (or send `/start`).
3. Send the command:
   ```text
   /newbot
   ```
4. Enter a **display name** for your bot (e.g., `Lupin qBittorrent`).
5. Enter a **username** for your bot. It must be unique and end with `bot` (e.g., `lupin_qbit_bot`).
6. `@BotFather` will reply with your **HTTP API Token**, which looks like this:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
7. **Copy and save this token** — you will need it for the `BOT_TOKEN` environment variable.

---

## 🆔 Step 2: Find Your Telegram User ID

To prevent unauthorized users from controlling your downloads, Lupin restricts access to the numeric IDs listed in `ALLOWED_USERS`:

1. On Telegram, search for **`@userinfobot`** or **`@getidsbot`**.
2. Tap **Start** (or send `/start`).
3. The bot will immediately reply with your account info, including your **`Id:`** field (a 9- to 10-digit number, e.g., `7914243274`).
4. **Copy that number**.
   > 💡 *Tip:* To authorize multiple users (e.g., household members), separate the IDs with commas: `7914243274,9876543210`.

---

## ⚙️ Step 3: Check Your qBittorrent Settings

1. Open your **qBittorrent Web UI** in a browser (e.g., `http://192.168.1.100:8080`).
2. Take note of:
   - **Full URL** (without a trailing slash): `http://SERVER_IP:PORT`
   - **Web UI Username** (default: `admin`)
   - **Web UI Password**
3. *(Optional, recommended)* Create categories in qBittorrent matching the exact names configured in the bot so downloads are routed to the right folders:
   - `Filmes`
   - `series`
   - `Animes`
   - `Animations`

---

## 🚀 Step 4: Install and Run the Bot

### Option A — TrueNAS SCALE (via Custom App / YAML)

1. Open your **TrueNAS SCALE** web dashboard.
2. Go to **Apps** → **Discover Apps**.
3. Click the three-dot menu (`⋮`) in the top-right corner and select **Install via YAML** (or **Custom App**).
4. Set the **Application Name** to `lupin` (or `qbit-bot`).
5. Paste the full contents of [`docker-compose.yml`](./docker-compose.yml) from this repository.
6. Update the 5 environment variables under `environment:` with your own values:
   ```yaml
   environment:
     - QBIT_URL=[http://192.168.1.100:8080](http://192.168.1.100:8080)
     - QBIT_USER=admin
     - QBIT_PASSWORD=YOUR_QBITTORRENT_PASSWORD
     - BOT_TOKEN=1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     - ALLOWED_USERS=7914243274
   ```
7. Click **Save** and wait for the app status to change to **Running**.

### Option B — Linux / Ubuntu / Debian / Portainer

1. Clone this repository or download `docker-compose.yml`:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git)
   cd YOUR_REPOSITORY
   ```
2. Edit `docker-compose.yml` and fill in your `BOT_TOKEN`, `ALLOWED_USERS`, and qBittorrent credentials:
   ```bash
   nano docker-compose.yml
   ```
3. Start the container in detached mode:
   ```bash
   docker compose up -d
   ```
4. Check the logs to confirm it started properly:
   ```bash
   docker compose logs -f
   ```
   You should see:
   ```text
   Bot iniciado com opcao de deletar torrent e painel visual...
   ```

---

## 📱 Step 5: How to Use on Telegram

1. Open a chat with the bot you created in Step 1 and send `/start`.
2. **Available commands:**
   - `/start` — Check if the bot is online and view quick instructions.
   - `/status` — Open the interactive dashboard with progress bars, speeds, category filters, and pause/resume/delete buttons.
   - `/pausar` — Pause all torrents at once.
   - `/retomar` — Resume all torrents at once.
3. **Adding downloads:**
   - **Using inline buttons:** paste a `magnet:?xt=...` link or upload a `.torrent` file and tap the desired category.
   - **Direct add (skipping buttons):** type the category name before the magnet link (or in the `.torrent` file caption):
     - `filmes magnet:?xt=urn:btih:...`
     - `series magnet:?xt=urn:btih:...`
     - `animes magnet:?xt=urn:btih:...`
     - `animations magnet:?xt=urn:btih:...`

---

## 🔧 Troubleshooting

- **The bot doesn't reply on Telegram:**
  - Verify that your numeric Telegram ID is accurately listed in `ALLOWED_USERS`.
  - Make sure no other container or script is running with the same `BOT_TOKEN` (Telegram prevents two polling instances from using the same token simultaneously).
- **Errors when adding magnets or opening `/status`:**
  - Ensure the container can reach `QBIT_URL` over your local network (do not use `localhost` or `127.0.0.1` inside Docker; use your server's LAN IP, such as `http://192.168.1.100:8080`).
  - Double-check your qBittorrent Web UI username and password.

-_________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________

# 🏴‍☠️ Lupin — Bot de Controle do qBittorrent via Telegram

O **Lupin** é um bot leve em Python (zero dependências externas, rodando direto em `python:3.12-slim`) para gerenciar seu servidor **qBittorrent** pelo Telegram via Docker Compose (ideal para **TrueNAS SCALE**, CasaOS, Portainer, Ubuntu Server ou Raspberry Pi).

---

## ✨ Funcionalidades

- 🧲 **Adição rápida de downloads:** envie links `magnet:?` ou arquivos `.torrent` diretamente no chat.
- 🗂️ **Seletor interativo de categorias:** escolha por botões inline (`Filmes`, `series`, `Animes`, `Animations` ou `Sem categoria`) — ou escreva a categoria antes do link/arquivo (ex.: `filmes magnet:?xt=...`) para enviar direto.
- 📊 **Painel visual em tempo real (`/status`):**
  - Barra de progresso (`▓▓▓▓▓░░░░░`), velocidade de download/upload, tempo restante (ETA) e estado de cada torrent.
  - Filtro por categoria com um clique.
- ⏯️ **Controle individual e em massa:** pause ou retome cada download individualmente pelos botões `#1`, `#2`... ou use `/pausar` e `/retomar`.
- 🗑️ **Exclusão segura com confirmação:** remova apenas o `.torrent` da lista ou apague o **torrent + arquivos baixados** do disco.
- 🔒 **Controle de acesso (Whitelist):** apenas os IDs do Telegram autorizados conseguem operar o bot.

---

## 📋 Pré-requisitos

Antes de subir o container, você vai precisar de:
1. Um servidor com **Docker / Docker Compose** (ou **TrueNAS SCALE**).
2. Uma instância do **qBittorrent** com a **Web UI** ativada (e acessível na rede local pelo container).
3. Uma conta no **Telegram**.

---

## 🛠️ Passo 1: Criar o Bot no Telegram (`@BotFather`)

1. Abra o Telegram e procure pelo bot oficial **`@BotFather`** (com selo de verificação azul).
2. Clique em **Começar** (ou envie `/start`).
3. Envie o comando:
   ```text
   /newbot
   ```
4. Digite o **nome de exibição** do seu bot (exemplo: `Lupin qBittorrent`).
5. Digite o **nome de usuário (username)** do bot. Ele precisa ser único e terminar obrigatoriamente com `bot` (exemplo: `lupin_qbit_bot`).
6. O `@BotFather` vai responder com uma mensagem contendo o seu **Token HTTP API**, parecido com este:
   ```text
   Use this token to access the HTTP API:
   1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
7. **Copie e guarde esse token** — ele será usado na variável `BOT_TOKEN`.

---

## 🆔 Passo 2: Descobrir o seu ID do Telegram

Para impedir que estranhos controlem seus downloads, o Lupin exige seu ID numérico na variável `ALLOWED_USERS`:

1. No Telegram, procure por **`@userinfobot`** ou **`@getidsbot`**.
2. Clique em **Começar** (ou envie `/start`).
3. O bot responderá imediatamente com os seus dados, incluindo o campo **`Id:`** (um número de 9 a 10 dígitos, por exemplo: `7914243274`).
4. **Copie esse número**.
   > 💡 *Dica:* Se quiser autorizar mais de uma pessoa (ex.: você e outra pessoa da casa), separe os IDs por vírgula: `7914243274,9876543210`.

---

## ⚙️ Passo 3: Conferir os dados do qBittorrent

1. Abra a interface web do seu **qBittorrent** no navegador (exemplo: `http://192.168.1.100:8080`).
2. Anote:
   - **URL completa** (sem barra no final): `http://IP_DO_SERVIDOR:PORTA`
   - **Usuário** da Web UI (padrão: `admin`)
   - **Senha** da Web UI
3. *(Opcional, mas recomendado)* Crie as categorias no qBittorrent com os nomes exatos usados pelo bot para que cada mídia vá para sua pasta correta:
   - `Filmes`
   - `series`
   - `Animes`
   - `Animations`

---

## 🚀 Passo 4: Instalar e Rodar o Bot

### Opção A — No TrueNAS SCALE (via Custom App / YAML)

1. Acesse o painel web do **TrueNAS SCALE**.
2. No menu lateral, vá em **Apps** → **Discover Apps**.
3. No canto superior direito, clique nos três pontinhos (`⋮`) e selecione **Install via YAML** (ou **Custom App**).
4. Em **Application Name**, digite `lupin` (ou `qbit-bot`).
5. Cole todo o conteúdo do arquivo [`docker-compose.yml`](./docker-compose.yml) deste repositório.
6. Edite as 5 variáveis na seção `environment:` com os seus dados:
   ```yaml
   environment:
     - QBIT_URL=[http://192.168.1.100:8080](http://192.168.1.100:8080)
     - QBIT_USER=admin
     - QBIT_PASSWORD=SUA_SENHA_QBITTORRENT
     - BOT_TOKEN=1234567890:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
     - ALLOWED_USERS=7914243274
   ```
7. Clique em **Save** e aguarde o status do app mudar para **Running**.

### Opção B — Em Linux / Ubuntu / Debian / Portainer

1. Clone este repositório ou baixe o `docker-compose.yml`:
   ```bash
   git clone [https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git](https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git)
   cd SEU_REPOSITORIO
   ```
2. Edite o arquivo `docker-compose.yml` colocando seu `BOT_TOKEN`, `ALLOWED_USERS` e os dados do qBittorrent:
   ```bash
   nano docker-compose.yml
   ```
3. Inicie o container em segundo plano:
   ```bash
   docker compose up -d
   ```
4. Verifique se iniciou sem erros nos logs:
   ```bash
   docker compose logs -f
   ```
   A mensagem esperada é:
   ```text
   Bot iniciado com opcao de deletar torrent e painel visual...
   ```

---

## 📱 Passo 5: Como Usar no Telegram

1. Abra o chat com o bot que você criou no Passo 1 e envie `/start`.
2. **Comandos disponíveis:**
   - `/start` — Verifica se o bot está online e mostra as instruções rápidas.
   - `/status` — Abre o painel interativo com progresso, velocidades, filtros por categoria e botões de pausar/retomar/excluir.
   - `/pausar` — Pausa todos os torrents de uma vez.
   - `/retomar` — Retoma todos os torrents de uma vez.
3. **Adicionando downloads:**
   - **Com menu de botões:** apenas cole um link `magnet:?xt=...` ou envie um arquivo `.torrent` no chat e toque na categoria desejada.
   - **Envio direto sem clicar em botões:** escreva o nome da categoria antes do link (ou na legenda do `.torrent`):
     - `filmes magnet:?xt=urn:btih:...`
     - `series magnet:?xt=urn:btih:...`
     - `animes magnet:?xt=urn:btih:...`
     - `animations magnet:?xt=urn:btih:...`

---

## 🔧 Solução de Problemas Comuns

- **O bot não responde no Telegram:**
  - Confira se o seu ID numérico está correto em `ALLOWED_USERS`.
  - Verifique se não há outro container rodando com o mesmo `BOT_TOKEN` (o Telegram bloqueia duas instâncias usando o mesmo token simultaneamente).
- **Erro ao enviar magnet ou abrir `/status`:**
  - Confirme se o container consegue acessar o `QBIT_URL` na rede local (não use `localhost` ou `127.0.0.1` dentro do Docker; use o IP real do servidor na rede, como `http://192.168.1.100:8080`).
  - Verifique se usuário e senha da Web UI do qBittorrent estão corretos.
