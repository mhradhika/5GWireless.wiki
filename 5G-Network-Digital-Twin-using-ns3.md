

# Overview

A real-time, physics-accurate simulation platform that mirrors live 5G network behaviour in a virtual digital twin. The system pairs a single-cell real network simulator (RealisticSim) with a fully configurable multi-gNB digital twin (TwinSim), exposes all metrics through a browser dashboard, and generates Wireshark-compatible PCAP traces across all 5G protocol layers.

**Technology Stack:** Python 3.10+ | ns-3 v3.46 | cppyy | 3GPP TR 38.901 | HTTP/REST


# Architecture

<img width="571" height="231" alt="Untitled Diagram drawio(3)" src="https://github.com/user-attachments/assets/bf45f94a-fe01-47b9-8677-2ec266d2471d" />



# Installation & Setup
## Prerequisites
* **Operating System**: Ubuntu 22.04 or later (recommended).
* **Internet Connection**: Required to download ns-3 source files and system dependencies.
* **Sudo Access**: Required to install networking libraries.

---

##  Quick Start Instructions
<video src="https://github.com/user-attachments/assets/f8bad5d2-0e23-4876-a46a-2a055a76bd18" controls="controls" style="max-width: 100%;">
  Your browser does not support the video tag.
</video>

Follow these steps to get the dashboard running:

### 1. Clone the Repository
Open your terminal and download the project files :
```bash
git clone https://github.com/mhradhika/5GTrial.git
cd 5GTrial
cd 5G_Digital_Twin
```

### 2. Run the Installer
```bash
chmod +x install.sh
./install.sh
```
On startup you will see:  
[1/3] Starting Real Network simulator ...  
[2/3] Starting Digital Twin (multi-gNB, math-coherent) ...  
[3/3] Dashboard -> http://localhost:9095/  

Open `http://localhost:9095` in your browser.
The dashboard will look like this
<img width="2500" height="750" alt="image" src="https://github.com/user-attachments/assets/65ee8f9c-980e-4b17-b464-b88e3fad82e9" />




### 3. To Run the twin after the cloning 
```bash
cd 5GTrial
cd 5G_Digital_Twin
python3 dt.py
```

**PCAP captures** are saved to `./pcap/` and can be downloaded via the dashboard or REST API:
```bash
curl -O http://localhost:9095/download_pcap?iface=uu_radio
curl -O http://localhost:9095/download_pcap?iface=n2_ngap
```

**Fallback mode (no ns3):** If ns3 libraries are not found, the platform automatically falls back to a pure-Python implementation of all 3GPP TR 38.901 models — no changes needed, just run the same command.

**Stop the application:**
```bash
# Ctrl+C in terminal, or:
kill -SIGINT <pid>
```

---
# Technical Doc: The 5G Digital Twin Engine

---




The platform is structured into five layers:

<img width="683" height="566" alt="Untitled Diagram drawio(10)" src="https://github.com/user-attachments/assets/ffeb8351-1dee-4d87-bdd4-8109b071b4ad" />
<img width="782" height="703" alt="Untitled Diagram drawio(8)" src="https://github.com/user-attachments/assets/9db93e08-2be6-4e5b-b04f-8265dc3eaa32" />

## 1. The Core Ideology: Two Worlds, One State
The platform operates on the principle of **Coherent Synchronization** between two distinct simulation environments:

* **RealisticSim (The "Real" Network):** A single-cell reference simulator that acts as the "source of truth" for 5G protocol state machines (NAS, RRC). It manages the actual lifecycle of every UE, from initial cell search to PDU session establishment.
* **TwinSim (The Digital Twin):** A multi-gNB environment that mirrors the real network's state but applies complex multi-cell physics. It handles interference from neighboring cells, handovers, and beamforming gains.

The two are kept in sync via a shared **State Bus**, ensuring that if a UE's signal drops in the Digital Twin due to distance, the Protocol Engine in the Real Sim correctly triggers a retransmission or handover.

---

## 2. The Physics Pipeline (PHY & Radio)
The simulation calculates throughput using the **3GPP TR 38.901 UMi (Urban Micro)** model.

### **A. Path Loss & Shadowing**
The engine calculates the signal decay between a gNB and a UE using a dual-slope model:
* **Line-of-Sight (LOS):** Used when the UE has a clear path.
* **Non-Line-of-Sight (NLOS):** Applied when urban obstacles interfere, significantly increasing the path loss.
* **Shadowing:** An $AR(1)$ log-normal process simulates the effect of a UE moving behind a building, adding "temporal memory" to signal fluctuations.

### **B. The SINR Calculation**
The **Signal-to-Interference-plus-Noise Ratio (SINR)** is the heartbeat of the simulation:

$$SINR = \frac{P_{rx} \cdot G_{ant}}{N + I_{inter} + I_{intra}}$$

* **$G_{ant}$**: Includes **64-antenna beamforming gain** (up to 18 dB) and **4-antenna MRC gain**.
* **Interference ($I$)**: The TwinSim calculates the sum of signals from all other active gNBs, creating a realistic "Cell Edge" experience.

---

## 3. Protocol Engine & MAC Schedulers

While the physics engine handles the "air," the Protocol Engine builds the actual packets and manages resource allocation.

| Component | Responsibility |
| :--- | :--- |
| **MAC Scheduler** | Decisions on which UE gets Resource Blocks (RBs) every 1ms (PF, Max CQI, or RR). |
| **Network Slicing** | Enforces strict RB limits for **URLLC** (Low Latency) vs **eMBB** (High Bandwidth). |
| **PcapEngine** | Builds binary-compliant frames for Wireshark (NAS, RRC, GTP-U, NGAP). |

### **The Lifecycle of a Packet**
1.  **UE Move**: User drags a UE on the Dashboard.
2.  **Physics Update**: `TwinSim` recalculates distance $\to$ Path Loss $\to$ SINR.
3.  **Link Adaptation**: The `NsLteAmc` module maps SINR to a **CQI** (1–15).
4.  **Resource Mapping**: The Scheduler assigns RBs based on the CQI.
5.  **Packet Construction**: The `Protocol Engine` wraps data in PDCP/RLC/MAC headers.
6.  **Trace Capture**: The `PcapEngine` writes the binary frame to `uu_radio.pcap`.

---

## 4. Software Architecture (ns-3 + Python)

The project utilizes a **Hybrid-Native** approach to ensure high performance without sacrificing ease of use.

* **cppyy Integration**: The system uses `cppyy` to dynamically bind Python to high-performance C++ libraries of **ns-3 (v3.46)**. This allows math to run at native speeds.
* **Fallback Mechanism**: If ns-3 is missing, the system activates a pure-Python port of the 3GPP math, ensuring the simulation runs on any machine.

> [!TIP]
> You can observe this entire flow by downloading the `.pcap` files from the dashboard and opening them in Wireshark to see the standards-compliant 5G headers.