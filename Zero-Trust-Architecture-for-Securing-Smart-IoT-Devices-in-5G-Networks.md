# 🔐 Zero Trust Architecture for Securing Smart IoT Devices in 5G Networks

This project showcases a **Zero Trust-based security framework** for Smart IoT devices operating in **5G network environments**. It emphasizes **continuous authentication**, **lightweight hybrid encryption**, and **real-time monitoring** — all integrated into a simulated 5G core using **Open5GS** and **UERANSIM**.

---

## ⚙️ System Overview

**Tech Stack**:
- 🧠 **ESP32** – Collects sensor data
- 📡 **Raspberry Pi 4** – Acts as UE (User Equipment) with UERANSIM
- 🧵 **UERANSIM + Open5GS** – Simulate 5G RAN and Core
- 🔐 **Keycloak** – OAuth 2.0-based Identity Provider
- 🔄 **Flask-based Authenticator** – Validates token, encrypts data
- 📊 **Flask Dashboard** – Monitors decrypted, verified data in real-time

---

## 🔐 Security Architecture

- **Zero Trust Principle**: No device is trusted by default. Each session requires re-authentication.
- **OAuth 2.0 with Keycloak**: Devices use access tokens to communicate securely.
- **Hybrid Encryption**:
  - RSA for secure session key exchange
  - ChaCha20-Poly1305 for authenticated, fast, symmetric encryption

---

## 🛠️ Setup Instructions

This section provides step-by-step guidance to set up and run the complete system.

---

### 🔌 1. ESP32 Setup (IoT Device)

- Connect sensors (e.g., DHT11, ultrasonic, etc.) to the ESP32.
- Flash firmware that reads sensor values and sends them over the serial port.

> 📍 **Note**: Ensure baud rate (e.g., 115200) matches the Flask serial reader.

---

### 🧠 2. Raspberry Pi Setup (User Equipment / UE)

- **Install Ubuntu / Raspberry Pi OS**
- **Connect to your local network (same as Open5GS Core)**

#### 🔧 Install UERANSIM:
```bash
git clone https://github.com/aligungr/UERANSIM.git
cd UERANSIM
make
```

---

#### Run Flask Authenticator
```bash
cd /home/isfcr/server/authenticator
pip install -r requirements.txt
python3 app.py
```

This server:

- Reads data from ESP32 over /dev/ttyUSB0

- Authenticates with Keycloak using client credentials

- Encrypts data using RSA + ChaCha20

- Sends encrypted UDP packets to Receiver

---

#### 3. Core-PC Setup

- Setup Open5gs and Configure yaml files for AMF, SMF, and UPF

**Run Flask UDP Receiver:**
```bash
cd /home/isfcr/server/receiver
pip install -r requirements.txt
python3 receiver.py
```


