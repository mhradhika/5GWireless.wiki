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

## 🔁 Integrated Slicing

<img width="911" height="656" alt="5g_slicing_2" src="https://github.com/user-attachments/assets/8bbd9df3-95a8-43d5-b91a-96cc1c4086e1" />

- **RAN Slicing**: Virtualizes radio resources for service-specific treatment.
- **Core Slicing**: Partitions core functions based on service type via S-NSSAI.
- **Cross-Domain Orchestration**: Unified policy enforcement across RAN and Core.
- **QoS Enforcement**: PCF applies slice-specific policies and SLAs.

## 🧠 Core Network Functions

- **AMF** – UE registration, mobility
- **SMF** – Session control and QoS
- **UPF** – Traffic routing and flow enforcement
- **NSSF** – Slice selection based on service type
- **PCF** – QoS & policy enforcement across domains

<img width="1310" height="930" alt="ppt_arch" src="https://github.com/user-attachments/assets/cf021f44-a914-4f23-a4c3-ae9ca54185cf" />

---

## 🧱 Prerequisites

## 📦 Hardware

- **Core PC**: 8+ core CPU, 16–32 GB RAM, SSD, 10 Gbps NIC
- **gNB & UE VM**: 4+ cores, 8 GB RAM
- All systems on same local network

## 💽 Software

- **Linux (Ubuntu 20.04 or later)**
- **Open5GS (built from source)**
- **UERANSIM (built from source)**
- **Prometheus and Grafana**
- **Wireshark** (for traffic analysis)

---

## 🛠️ Setup Instructions

Follow the instructions given in [Open5Gs and UERANSIM](https://github.com/mhradhika/5GTrial/wiki/1.Open5Gs-and-UERANSIM) to successfully install Open5GS and UERANSIM.

Check status of Open5GS and Mongodb using the commands to see if it is successfully installed and working or not:

- `sudo systemctl status open5gs-*`
- `sudo systemctl status mongod`

---

## ⚙️ Configuration Guide

This section provides the configuration details for setting up **Open5GS** (5G Core) and **UERANSIM** (gNB and UE) to support integrated RAN-Core slicing with QoS.

## 🧠 Open5GS Configuration

## 👤 **Subscriber Registration**

1. Open browser at: `http://localhost:9999`
2. Login: `admin` Password: `1234`
3. Go to **Subscriber** tab → Add IMSI: `001010000000001`

<img width="1554" height="854" alt="UE-1_Info" src="https://github.com/user-attachments/assets/6d3fa87d-0fd3-4bd4-8111-4ebd3f271095" />

## 📝 Config Files

- **AMF.yaml**:

```
logger:
  file:
    path: /var/log/open5gs/amf.log
    level: debug
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 64

amf:
  sbi:
    server:
      - address: 127.0.0.5
        port: 7777
    client:
      nrf:
        - uri: http://127.0.0.10:7777
  ngap:
    server:
      - address: 10.2.22.85
  metrics:
    server:
      - address: 127.0.0.5
        port: 9090
  guami:
    - plmn_id:
        mcc: "001"
        mnc: "01"
      amf_id:
        region: 202
        set: 1016
  tai:
    - plmn_id:
        mcc: "001"
        mnc: "01"
      tac: 1
    - plmn_id:
        mcc: "001"
        mnc: "01"
      tac: 2
  plmn_support:
    - plmn_id:
        mcc: "001"
        mnc: "01"
      s_nssai:
        - sst: 1
        - sst: 2
        - sst: 3
  location_service:
    enable: true
    periodic_reporting: true
    reporting_interval: 10
  security:
    integrity_order : [ NIA2, NIA1 ]
    ciphering_order : [ NEA0, NEA1, NEA2 ]
  network_name:
    full: Open5GS
  amf_name: open5gs-amf0
  time:
    t3512:
      value: 540     # 9 minutes * 60 = 540 seconds
  support_features:
    enable: true
    features:
      - feature_name: "Slice Selection Support"
  handover:
    enable: true
    gnb_handover:
      - from_gnb: 10.2.22.89
        to_gnb: 10.2.22.93
        handover_type: "Inter-gNB Handover"
      - from_gnb: 10.2.22.93
        to_gnb: 10.2.22.89
        handover_type: "Inter-gNB Handover"
  session:
    sessionEstablishmentTimeout: 5 # Time for session startup
    sessionModificationTimeout: 5 # Time for session modification
  reestablishment:
    retries: 3 # Maximum number of retries if UE disconnects from one gnb
    timeout: 10 # Timeout before attempting reestablishment to other gnb
```

- **SMF.yaml**:

```
logger:
  file:
    path: /var/log/open5gs/smf.log
    level: debug
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 64

smf:
  sbi:
    server:
      - address: 127.0.0.4
        port: 7777
    client:
      scp:
        - uri: http://127.0.0.200:7777
  pfcp:
    server:
      - address: 127.0.0.4
    client:
      upf:
        - address: 127.0.0.7
  gtpc:
    server:
      - address: 127.0.0.4
  gtpu:
    server:
      - address: 127.0.0.4
  metrics:
    server:
      - address: 127.0.0.4
        port: 9090
  s_nssai:
      - sst: 1
      - sst: 2
      - sst: 3
  session:
    - subnet: 10.45.0.0/16
      gateway: 10.45.0.1
      s_nssai:
        sst: 1
        dnn: embb
    - subnet: 2001:db8:cafe::/48
      gateway: 2001:db8:cafe::1
      s_nssai:
        sst: 2
        dnn: urllc
    - subnet: fe80::6d84:386b:620b:1/64
      gateway: fe80::6d84:386b:620b:1
      s_nssai:
        sst: 3
        dnn: crit
  qos_profiles:
    - sst: 1
      5qi: 9
      arp: 2
      gbr: 100Mbps #High Throughput
      mbr: 1Gbps
    - sst: 2
      5qi: 1
      arp: 1
      gbr: 1Mbps #Ultra Low Throughput
      mbr: 3Mbps
    - sst: 3
      5qi: 7
      arp: 10
      gbr: 25Mbps #Low Throughput
      mbr: 50Mbps
  dns:
     - 8.8.8.8
     - 8.8.4.4
     - 2001:4860:4860::8888
     - 2001:4860:4860::8844
  mtu: 1400
  freeDiameter: /etc/freeDiameter/smf.conf
```

- **UPF.yaml**:

```
logger:
  file:
    path: /var/log/open5gs/upf.log
    level: debug
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 64

upf:
  pfcp:
    server:
      - address: 127.0.0.7
    client:
  gtpu:
    server:
      - address: 10.2.22.85
  session:
    - subnet: 10.45.0.0/16
      gateway: 10.45.0.1
      s_nssai:
        sst: 1
        dnn: embb
    - subnet: 2001:db8:cafe::/48
      gateway: 2001:db8:cafe::1
      s_nssai:
        sst: 2
        dnn: urllc
    - subnet: fe80::6d84:386b:620b:1/64
      gateway: fe80::6d84:386b:620b:1
      s_nssai:
        sst: 3
        dnn: crit
  nssai:
      s_nssai:
          - sst: 1
          - sst: 2
          - sst: 3
  qos_profiles:
    - sst: 1
      5qi: 9
      arp: 2
      gbr: 100Mbps
      mbr: 1Gbps
    - sst: 2
      5qi: 1
      arp: 1
      gbr: 1Mbps
      mbr: 3Mbps
    - sst: 3
      5qi: 7
      arp: 10
      gbr: 25Mbps
      mbr: 50Mbps
  metrics:
    server:
      - address: 127.0.0.7
        port: 9090
```

- **NRF.yaml**:

```
logger:
  file:
    path: /var/log/open5gs/nrf.log
    level: debug
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 64

nrf:
  serving:  # 5G roaming requires PLMN in NRF
    - plmn_id:
        mcc: "001"
        mnc: "01"
  sbi:
    server:
      - address: 127.0.0.10
        port: 7777
```

- **NSSF.yaml**:

```
logger:
  file:
    path: /var/log/open5gs/nssf.log
    level: debug
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 6

nssf:
  sbi:
    server:
      - address: 127.0.0.14
        port: 7777
    client:
      nrf:
        - uri: http://127.0.0.10:7777
      nsi:
        - uri: http://127.0.0.19:7777
          s_nssai:
            sst: 1
            #sd: "000001"  # Slice 1
          mapping:
            dnn: embb
        - uri: http://127.0.0.10:7777
          s_nssai:
            sst: 2
            #sd: "000002"  # Slice 2
          mapping:
            dnn: urllc
        - uri: http://127.0.0.11:7777
          s_nssai:
            sst: 3
            #sd: "000003"  # Slice 3
          mapping:
            dnn: crit
    nssai:
        supported_nssai:
            - sst: 1
              #sd: "000001"
            - sst: 2
              #sd: "000002"
            - sst: 3
              #sd: "000003"
    amf_nssai_availability:
        - sst: 1
          #sd: "000001"
        - sst: 2
          #sd: "000002"
        - sst: 3
          #sd: "000003"
    tai_list:
      - plmn_id:
          mcc: 001
          mnc: 01
        tac: 1
```

- **PCF.yaml**:

```
db_uri: mongodb://localhost/open5gs
logger:
  file:
    path: /var/log/open5gs/pcf.log
#  level: info   # fatal|error|warn|info(default)|debug|trace

global:
  max:
    ue: 1024  # The number of UE can be increased depending on memory size.
#    peer: 64

pcf:
  sbi:
    server:
      - address: 127.0.0.13
        port: 7777
    client:
      nrf:
        - uri: http://127.0.0.10:7777
      scp:
        - uri: http://127.0.0.200:7777
  metrics:
    server:
      - address: 127.0.0.13
        port: 9090
  policy:
    - plmn_id:
        mcc: 001
        mnc: 01
      slice:
        - sst: 1  # Slice/Service Type for Immersive AR/VR and Cloud Gaming
          default_indicator: true
          session:
            - name: embb
              type: 3  # 1:IPv4, 2:IPv6, 3:IPv4v6
              ambr:
                downlink:
                  value: 1
                  unit: 3 # 0:bps, 1:Kbps, 2:Mbps, 3:Gbps, 4:Tbps
                uplink:
                  value: 1
                  unit: 3
              qos:
                index: 9  # 1, 2, 3, 4, 65, 66, 67, 75, 71, 72, 73, 74, 76, 5, 6, 7, 8, 9, 69, 70, 79, 80, 82, 83, 84, 85, 86
                arp:
                  priority_level: 2  # 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
                  pre_emption_vulnerability: 1  # 1: Disabled, 2:Enabled
                  pre_emption_capability: 1  # 1: Disabled, 2:Enabled
        - sst: 2  # Slice/Service Type for Autonomous Vehicles and V2X Communications
          default_indicator: true
          session:
            - name: urllc
              type: 3  # 1:IPv4, 2:IPv6, 3:IPv4v6
              ambr:
                downlink:
                  value: 1
                  unit: 2  # 0:bps, 1:Kbps, 2:Mbps, 3:Gbps, 4:Tbps
                uplink:
                  value: 1
                  unit: 2
              qos:
                index: 1  # 1, 2, 3, 4, 65, 66, 67, 75, 71, 72, 73, 74, 76, 5, 6, 7, 8, 9, 69, 70, 79, 80, 82, 83, 84, 85, 86
                arp:
                  priority_level: 1  # 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
                  pre_emption_vulnerability: 1  # 1: Disabled, 2:Enabled
                  pre_emption_capability: 1  # 1: Disabled, 2:Enabled
        - sst: 3  # Slice/Service Type for Real-Time Control in Smart Manufacturing
          default_indicator: true
          session:
            - name: crit
              type: 3  # 1:IPv4, 2:IPv6, 3:IPv4v6
              ambr:
                downlink:
                  value: 25
                  unit: 2  # 0:bps, 1:Kbps, 2:Mbps, 3:Gbps, 4:Tbps
                uplink:
                  value: 25
                  unit: 2
              qos:
                index: 7  # 1, 2, 3, 4, 65, 66, 67, 75, 71, 72, 73, 74, 76, 5, 6, 7, 8, 9, 69, 70, 79, 80, 82, 83, 84, 85, 86
                arp:
                  priority_level: 10  # 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15
                  pre_emption_vulnerability: 1  # 1: Disabled, 2:Enabled
                  pre_emption_capability: 1  # 1: Disabled, 2:Enabled
  qos_profiles:
    - sst: 1
      5qi: 9
      arp: 2
      gbr: 100Mbps
      mbr: 1Gbps
    - sst: 2
      5qi: 1
      arp: 1
      gbr: 1Mbps
      mbr: 3Mbps
    - sst: 3
      5qi: 7
      arp: 10
      gbr: 25Mbps
      mbr: 50Mbps
```

## 🧰 Service Scripts

Create bash scripts to restart and stop all Open5gs services at once.

**restart.sh**
Restarts all Open5GS components.
```bash
#!/bin/bash
sudo systemctl restart open5gs-mmed
sudo systemctl restart open5gs-sgwcd
sudo systemctl restart open5gs-sgwud
sudo systemctl restart open5gs-smfd
sudo systemctl restart open5gs-amfd
sudo systemctl restart open5gs-upfd
sudo systemctl restart open5gs-hssd
sudo systemctl restart open5gs-pcrfd
sudo systemctl restart open5gs-nrfd
sudo systemctl restart open5gs-scpd
sudo systemctl restart open5gs-ausfd
sudo systemctl restart open5gs-udmd
sudo systemctl restart open5gs-pcfd
sudo systemctl restart open5gs-nssfd
sudo systemctl restart open5gs-bsfd
sudo systemctl restart open5gs-udrd
sudo systemctl restart open5gs-webui
```

**stop.sh**
Stops all Open5GS services safely.
```bash
#!/bin/bash
sudo systemctl stop open5gs-mmed
sudo systemctl stop open5gs-sgwcd
sudo systemctl stop open5gs-smfd
sudo systemctl stop open5gs-amfd
sudo systemctl stop open5gs-sgwud
sudo systemctl stop open5gs-upfd
sudo systemctl stop open5gs-hssd
sudo systemctl stop open5gs-pcrfd
sudo systemctl stop open5gs-nrfd
sudo systemctl stop open5gs-scpd
sudo systemctl stop open5gs-ausfd
sudo systemctl stop open5gs-udmd
sudo systemctl stop open5gs-pcfd
sudo systemctl stop open5gs-nssfd
sudo systemctl stop open5gs-bsfd
sudo systemctl stop open5gs-udrd
sudo systemctl stop open5gs-webui
```
## 🧱 IPTables Settings

Ensure Routing Rules Are Not Blocking GTP-U:

![iptables_1](https://github.com/mhradhika/5GTrial/assets/107171044/ff70c46b-e24d-45f6-9dcb-4d624b6f74be)
![iptables_2](https://github.com/mhradhika/5GTrial/assets/107171044/f924e794-3875-4b2e-88eb-0df60087ece4)

## 📶 UERANSIM Configuration

## 📡 gNB Config File

Edit `open5gs-gnb.yaml` to point to the Core's AMF IP.
```
mcc: "001"  # Primary PLMN MCC
mnc: "01"  # Primary PLMN MNC
nci: '0x000000010'  # gNB NCI
idLength: 32  # gNB ID length
tac: 1  # Tracking Area Code for PLMN 001/01
linkIp: 10.2.22.89  # gNB IP address for NGAP
ngapIp: 10.2.22.89  # gNB IP address for NGAP
gtpIp: 10.2.22.89  # gNB IP address for GTP-U

# AMF configurations
amfConfigs:
  - address: 10.2.22.85  # AMF IP address
    port: 38412  # AMF port

ignoreStreamIds: true

# System information broadcast (true/false)
systemInfo:
  broadcast: true

# gNB Search List (list of AMFs that the gNB can contact)
gnbSearchList:
  - 10.2.22.85

# Barred flag (used to block the gNB)
barred: false

# PLMN list configuration
plmnList:
  - plmn:
      mcc: "001"
      mnc: "01"
    tac: 1

# Slices configuration
slices:
  - sst: 1  # Slice/Service Type for Immersive AR/VR and Cloud Gaming
    qos:
      5qi: 9
      arp: 2
      priority: 2
      gbr: 100Mbps  # High throughput
      mbr: 1Gbps
      latency: 50ms  # High latency
      packet_loss: 0.01 # Low packet loss
  - sst: 2  # Slice/Service Type for Autonomous Vehicles and V2X Communications
    qos:
      5qi: 1
      arp: 1
      priority: 1
      gbr: 1Mbps  # Moderate throughput
      mbr: 3Mbps
      latency: 0.0001ms  # Ultra-low latency
      packet_loss: 0.000001 # Minimal packet loss
  - sst: 3  # Slice/Service Type for Real-Time Control in Smart Manufacturing
    qos:
      5qi: 7
      arp: 10
      priority: 3
      gbr: 25Mbps  # Low throughput
      mbr: 50Mbps
      latency: 10000ms  # latency
      packet_loss: 10000 # Tolerable packet loss

# Target gNB configuration file example (gnb2.yaml)
handover:
  enabled: true
  source_gnbs:
    - gnbId: 2
      address: 10.2.22.93
      port: 38412
```

## 📱 UE Config Files

- **UE-1 eMBB Slice**
