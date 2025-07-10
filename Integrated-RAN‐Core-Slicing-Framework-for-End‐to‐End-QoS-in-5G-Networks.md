This project presents an **Integrated RAN-Core Slicing Framework** for 5G Standalone (SA) networks. It ensures **end-to-end Quality of Service (QoS)** across diverse applications such as **URLLC**, **eMBB**, and **mMTC**, using **Open5GS** for Core and **UERANSIM** for RAN. The system supports **dynamic slice orchestration**, **cross-domain policy enforcement**, and **performance-aware resource allocation** — all monitored using **Prometheus** and **Grafana** dashboards.

---

## 🧩 System Overview

**Tech Stack**:
- **Open5GS** – Simulated 5G Core (AMF, SMF, UPF, PCF, NSSF)
- **UERANSIM** – Simulated gNB and UE for 5G RAN
- **Prometheus** – Metrics collection
- **Grafana** – Visualization
- **Wireshark** – Network traffic validation
- **Linux (Ubuntu)** – Deployment environment

---

## 🔐 Architecture Overview

<img width="836" height="523" alt="5g_arch" src="https://github.com/user-attachments/assets/8c49ade4-9095-4b07-a932-58d9812c6a14" />

### 🔁 Integrated Slicing

<img width="911" height="656" alt="5g_slicing_2" src="https://github.com/user-attachments/assets/8bbd9df3-95a8-43d5-b91a-96cc1c4086e1" />

- **RAN Slicing**: Virtualizes radio resources for service-specific treatment.
- **Core Slicing**: Partitions core functions based on service type via S-NSSAI.
- **Cross-Domain Orchestration**: Unified policy enforcement across RAN and Core.
- **QoS Enforcement**: PCF applies slice-specific policies and SLAs.

### 🧠 Core Network Functions

- **AMF** – UE registration, mobility
- **SMF** – Session control and QoS
- **UPF** – Traffic routing and flow enforcement
- **NSSF** – Slice selection based on service type
- **PCF** – QoS & policy enforcement across domains

<img width="1310" height="930" alt="ppt_arch" src="https://github.com/user-attachments/assets/cf021f44-a914-4f23-a4c3-ae9ca54185cf" />

---

## 🧱 Prerequisites

### 📦 Hardware

- **Core PC**: 8+ core CPU, 16–32 GB RAM, SSD, 10 Gbps NIC
- **gNB & UE VM**: 4+ cores, 8 GB RAM
- All systems on same local network

### 💽 Software

- **Linux (Ubuntu 20.04 or later)**
- **Open5GS (built from source)**
- **UERANSIM (built from source)**
- **Prometheus and Grafana**
- **Wireshark** (for traffic analysis)

---

## 🛠️ Setup Instructions

Follow the instructions given in [Open5Gs and UERANSIM](https://github.com/mhradhika/5GTrial/wiki/1.Open5Gs-and-UERANSIM) to successfully install Open5GS and UERANSIM.

## ⚙️ Configuration Guide

This section provides the configuration details for setting up **Open5GS** (5G Core) and **UERANSIM** (gNB and UE) to support integrated RAN-Core slicing with QoS.

### 🧠 Open5GS Configuration



