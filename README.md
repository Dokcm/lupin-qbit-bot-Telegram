<div align="center">

  <img src="https://media.giphy.com/media/l4pTdcifPZLpDjL1e/giphy.gif" alt="Lupin Banner" width="260" />

  <h1>🏴‍☠️ Lupin — qBittorrent Telegram Bot</h1>

  <p>
    <strong>Controle total do seu servidor qBittorrent direto pelo Telegram.</strong><br/>
    <em>Full control of your qBittorrent server right from Telegram.</em>
  </p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Python-3.12--slim-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
    <img src="https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot" />
    <img src="https://img.shields.io/badge/Dependencies-Zero-00C853?style=for-the-badge" alt="Zero Dependencies" />
    <img src="https://img.shields.io/badge/TrueNAS_SCALE-Compatible-0095D5?style=for-the-badge&logo=truenas&logoColor=white" alt="TrueNAS SCALE" />
  </p>

  <p>
    <a href="#-english">🇺🇸 English Documentation</a> •
    <a href="#-português">🇧🇷 Documentação em Português</a> •
    <a href="#-screenshots">📱 Screenshots</a>
  </p>

</div>

---

## 📱 Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center"><strong>Menu & Categorias</strong></td>
      <td align="center"><strong>Painel Visual (/status)</strong></td>
      <td align="center"><strong>Controles & Exclusão</strong></td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/776e743b-58da-4e90-baa9-3ffd8416a532" width="240" alt="Tela 1"/></td>
      <td><img src="https://github.com/user-attachments/assets/4f6c591a-56f1-4fff-9653-a160ab1fc609" width="240" alt="Tela 2"/></td>
      <td><img src="https://github.com/user-attachments/assets/aa3aeb03-dbb6-4200-b35c-bbdbe05b0764" width="240" alt="Tela 3"/></td>
    </tr>
  </table>
</div>

---

<a name="-english"></a>
# 🇺🇸 English Documentation

<img align="right" width="180" src="https://media.giphy.com/media/13V60VgE2ED7oc/giphy.gif" alt="Lupin Hacking" />

**Lupin** is an ultra-lightweight Python bot (**zero external dependencies**, running directly on `python:3.12-slim`) built to manage your **qBittorrent** server via Telegram using Docker Compose.

Ideal for **TrueNAS SCALE**, **CasaOS**, **Portainer**, **Ubuntu Server**, or **Raspberry Pi**.

<br clear="right"/>

## ✨ Features

| Feature | Description |
| :--- | :--- |
| 🧲 **Quick Additions** | Send `magnet:?` links or `.torrent` files directly into the chat. |
| 🗂️ **Smart Categories** | Pick via inline buttons (`Filmes`, `series`, `Animes`, `Animations`, or `No category`) — or prefix the message (e.g., `filmes magnet:?xt=...`) to add instantly. |
| 📊 **Live Dashboard (`/status`)** | Real-time progress bars (`▓▓▓▓▓░░░░░`), download/upload speeds, ETA, and one-tap category filters. |
| ⏯️ **Granular & Bulk Control** | Pause/resume individual torrents (`#1`, `#2`...) or manage all at once with `/pausar` and `/retomar`. |
| 🗑️ **Safe Deletion** | Confirmation prompt to remove only the `.torrent` entry or wipe **torrent + downloaded files** from disk. |
| 🔒 **Whitelist Security** | Strictly restricted to authorized Telegram User IDs. |

---

## 📋 Prerequisites

1. A host running **Docker / Docker Compose** (or **TrueNAS SCALE**).
2. A **qBittorrent** instance with **Web UI** enabled and reachable over your LAN.
3. A **Telegram** account.

---

## 🛠️ Step 1: Create Your Bot (`@BotFather`)

1. Open Telegram and search for **`@BotFather`** (look for the blue verified badge).
2. Tap **Start** and send:
   ```text
   /newbot
