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
