# 🏀 MORPH BolaHub - Official Releases

Official releases, downloads, and installation guides for **MORPH BolaHub** — a high-performance, real-time Basketball Scoreboard & Live Stream Graphics System for OBS Studio.

---

## 📥 Download Latest Version

Go to the [**Releases Page**](https://github.com/morphcute/MORPH-BolaHub-Releases/releases) to download the latest Windows standalone executable:

| Asset | Format | Platform | Description |
| :--- | :--- | :--- | :--- |
| **`MORPH-BolaHub.exe`** | `.exe` | Windows 10 / 11 (x64) | Standalone application (No installation required) |

---

## ⚡ Quick Start Guide (Paano Gamitin)

### 1. Run the App
- Double-click **`MORPH-BolaHub.exe`**.
- It runs locally in the background and starts the local server.

### 2. Open in Your Browser
Open any web browser (Chrome, Edge, Firefox, Brave) and navigate to:
```text
http://localhost:3000
```

### 3. URLs for OBS Studio Browser Sources

Add these URLs as **Browser Sources** in OBS Studio:

| Screen | URL | Recommended OBS Resolution |
| :--- | :--- | :--- |
| **Main Scoreboard Overlay** | `http://localhost:3000/overlay` | `1920 x 1080` (60 FPS) |
| **Operator Control Dashboard** | `http://localhost:3000/dashboard` | Standard Browser Tab |
| **Team & Roster Manager** | `http://localhost:3000/teammanager` | Standard Browser Tab |
| **League Standings & Stats** | `http://localhost:3000/standings` | Standard Browser Tab |

### 4. How to Close the Application
- Open **Task Manager** (`Ctrl + Shift + Esc`).
- Look for **`MORPH-BolaHub`** under Processes.
- Click **End Task**.

---

## ✨ Features

- ⏱️ **Precision Clocks**: Synchronized Game Clock & 24s/14s Shot Clock with millisecond interpolation.
- 🎨 **Modern OBS Layouts**: Floating banner, scorebugs, NBA/MPBL/NBL broadcast styles.
- 📋 **Starting Lineups**: 5v5 starting five presentation screens.
- ⭐ **MPBL MVP Showcase**: Official Player of the Game broadcast overlay.
- 👥 **Team & Roster Builder**: Create teams, upload logos, take player webcam photos, and manage cumulative stats.
- 📱 **Mobile Remote Access**: Control scoreboard clocks and scores from any smartphone on the local Wi-Fi network.
- 🔊 **Sound FX**: Built-in buzzers, sub horns, foul whistles, and playlist music player.

---

## 💻 System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Browser**: Google Chrome, Microsoft Edge, or Mozilla Firefox
- **OBS Studio**: v28.0 or later (Recommended)
- **Network**: Local Area Network / Wi-Fi (for mobile controller feature)

---

## 🛡️ Support & Inquiries

For technical support, custom branding, or feature requests, contact:
- **Developer**: [morphcute](https://github.com/morphcute)
- **Project**: MORPH BolaHub
