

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
<img width="767" height="333" alt="image" src="https://github.com/user-attachments/assets/e98a618e-3da4-427b-bc98-5b4bd74c18d6" />


##  Quick Start Instructions

[See the installation setup video here :](https://github.com/user-attachments/assets/5c29ebb9-1efd-4f6c-8a15-cc4a867ccafd)  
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
### Refer this link to know more about the project : https://github.com/mhradhika/5GWireless/blob/main/5G_Digital_Twin/Technical-Doc.md