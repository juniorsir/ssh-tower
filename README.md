# 🗼 SSH Tower

**SSH Tower** is a masterpiece-level, Python-based CLI ecosystem designed for secure remote device management, seamless pairing, and advanced network tracking. It turns your terminal (Linux, Windows, or Termux/Android) into a powerful Command & Control (C2) center.

Built entirely using native Python libraries (with no heavy UI dependencies), it features a modern, responsive TUI (Text User Interface) with smooth animations, robust error handling, and unparalleled security features.

---

## 🌟 Key Features

### 🔌 Seamless SSH Connectivity
- **Profile Manager:** Store, encrypt (AES-128 via Fernet), and quickly connect to remote devices using passwords or Private Keys.
- **Live Interactive Terminal:** A true PTY implementation that correctly handles resizing, colors, and complex tools like `nano` or `htop`.
- **SFTP File Manager:** Instantly list, upload, and download files from the remote device without opening a separate FTP client.

### ✈️ "AirDrop" Style Pairing
- **Local Pairing (Wi-Fi):** Share a randomly generated 6-digit PIN. The client sweeps the subnet, finds the host, and securely exchanges encrypted SSH credentials instantly.
- **Global Pairing (Internet):** Powered by Cloudflare WebSockets. Share a single `Tower ID` (e.g., `123456-SecretString`) with anyone in the world. Tower automates the tunnel creation, bridge negotiation, and payload decryption.

### 🛡️ Ironclad Security
- **Gatekeeper Lockdown:** One-click firewall for your SSH Server. It modifies your `sshd_config` to reject all standard SSH connections. Only connections routed through Tower carrying a dynamically injected `TOWER_TOKEN` are allowed in.
- **Background Alert Daemon:** Runs silently in the background. Detects process forks (`sshd`) and sends native push notifications (Android, Linux, Windows) whenever someone logs in or attempts pairing.
- **Password Auditing:** Detects if the host system lacks an SSH password and guides the user to set one.

### 📡 Advanced Network & Hardware Tools
- **Aggressive Subnet Scanner:** Multi-threaded (100 workers) ARP and Port scanner. Finds all online devices and maps SSH ports (`22`, `2222`, `8022`) quickly.
- **Broadcast Tools:** While connected, trigger the remote device to take a photo (`fswebcam` / `termux-camera-photo`) or fetch live GPS coordinates.

---

## 📦 Installation

Ensure you have Python 3.7+ installed.

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/ssh-tower.git
cd ssh-tower
pip install .
```
###Wan Features:
```bash
pkg install cloudflared
# or
apt install cloudflared
# or
winget install cloudflared
```
```
pkg install termux-api
```
### Usage:
**Launch the interactive dashboard:**
```bash
tower
```
**CLI Arguments**
```baah
tower --scan        # Silent network scan
tower --lock        # Enable Gatekeeper Lockdown
tower --unlock      # Disable Lockdown
tower --daemon      # Start alert daemon
```
### 🎨 UI Showcase
```bash
╭─ SSH Tower    ───────────────────────────────────────────────────╮
│ Advanced Remote Management                                                        │
╰──────────────────────────────────────────────────╯

╭─ Main Menu ───────────────────────────────────────────────────╮
│  1 Connect to Profile                                                             │
│  2 Add Profile                                                                    │
│  3 Scan Network                                                                   │
│  4 AirDrop Pairing                                                                │
│  5 Alert Daemon [ON]                                                              │
│  6 Connection History                                                             │
│  7 Toggle Lockdown [UNLOCKED]                                                     │
│  8 Global WAN Sharing                                                             │
│  9 Exit                                                                           │
╰──────────────────────────────────────────────────╯

❯ Option:
```
### 🔒 Security Disclaimer
**SSH Tower is designed for educational purposes, legitimate remote administration, and personal security hardening.
Do NOT share your 6-digit PIN or Tower ID with untrusted users.
Remote photo/GPS features must only be used on authorized devices.
Use responsibly.**
