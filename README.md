<div align="center">

# Battery-Powered Dispenser BLE Node & ESP32 Edge Gateway

**Multi-Platform Wireless Telemetry: Seeed Studio XIAO nRF52840 (4× AA Battery Dispenser Node, Bluefruit BLE 5.0, LittleFS) → ESP32 Wi-Fi / MQTT Gateway**

[![Nordic nRF52840](https://img.shields.io/badge/Node-Seeed_XIAO_nRF52840-00A9CE?logo=nordicsemiconductor&logoColor=white)](https://www.nordicsemi.com/)
[![Espressif ESP32](https://img.shields.io/badge/Gateway-Espressif_ESP32-E7352C?logo=espressif&logoColor=white)](https://www.espressif.com/)
[![Embedded C++](https://img.shields.io/badge/Language-Embedded_C%2B%2B-00599C?logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![BLE Protocol](https://img.shields.io/badge/Protocol-BLE_5.0_Bluefruit_%7C_CRC--32-brightgreen)](protocol/packet_schema.h)
[![License: Proprietary Showcase](https://img.shields.io/badge/License-Proprietary_Showcase-red.svg)](LICENSE)

[System Architecture](docs/ARCHITECTURE.md) • [Binary Protocol Spec](protocol/packet_schema.h) • [nRF52 Node Firmware](firmware/nrf52840-sensor-node/) • [ESP32 Gateway Firmware](firmware/esp32-telemetry-gateway/) • [Python Sniffer](tools/)

</div>

---

## Architectural Overview

In commercial facility retrofits, battery-powered dispensers cannot easily be wired to mains AC power. To integrate these battery dispensers into a central cloud telemetry pipeline without overloading a single node with Wi-Fi TX current draw, this architecture splits sensing and cloud backhaul across two platforms:

1. **Dispenser Sensor Node (`Seeed Studio XIAO nRF52840`):**
   - Powered directly from the dispenser's existing **4× AA alkaline battery pack**.
   - Built on **Adafruit Bluefruit52 (`Nordic SoftDevice S140`)** and **Internal `LittleFS`** to persist actuation counts and device state across battery swaps or resets.
   - Tracks usage pulses and lid-open refill events via debounced interrupts, serializing state into a **16-byte packed binary frame** protected by **IEEE 802.3 CRC-32**.
2. **Edge Wi-Fi / MQTT Gateway (`Espressif ESP32`):**
   - Continuously scans nearby BLE nodes via **NimBLE**, verifies the 16-byte magic header (`0xA5 0x5A`) and CRC-32 checksum, maintains persistent state in **NVS Flash**, and forwards JSON telemetry to **AWS IoT Core / MQTT** over TLS.
   - Coordinates BLE scanning and Wi-Fi MQTT publishing cleanly within a non-blocking state machine so radio tasks do not starve each other.

---

## System Topology & Data Flow

```mermaid
flowchart LR
    subgraph BatteryNodes ["Battery Dispenser Nodes (4x AA Pack)"]
        N1["XIAO nRF52840 Node 01<br/>Bluefruit BLE 5.0 + LittleFS"] -->|"BLE 5.0 Broadcast<br/>16-Byte CRC-32 Frame"| GW
        N2["XIAO nRF52840 Node 02<br/>Actuation & Refill Interrupts"] -->|"BLE 5.0 Broadcast<br/>16-Byte CRC-32 Frame"| GW
    end

    subgraph Gateway ["Edge Gateway (ESP32 - Mains Powered)"]
        GW["Non-Blocking Gateway FSM"]
        P1["1. NimBLE Scan"] --> P2["2. CRC-32 Checksum"] --> P3["3. NVS Persistence"] --> P4["4. Wi-Fi / MQTT Dispatch"]
        GW -.-> P1
    end

    subgraph Cloud ["Cloud Telemetry"]
        P4 -->|"MQTTS / TLS 1.2 (8883)"| BROKER["AWS IoT Core / MQTT Broker"]
        BROKER --> DASH["Fleet Monitoring Dashboard"]
    end
```

---

## 16-Byte Compact Binary Protocol

Telemetry frames are packed into an atomic **16-byte C struct** defined in [`protocol/packet_schema.h`](protocol/packet_schema.h):

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Magic 1 (0xA5)   |   Magic 2 (0x5A)   |    Device ID (1-255)  |   Group ID (1-16) |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Boot Counter     |   Sequence ID      |   State Flags (Bits)  |   Level (0-100%)  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Actuation / Pulse Counter (32-bit uint)                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Standard IEEE 802.3 CRC-32 Checksum                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

* **Frame Synchronization:** Fixed magic header `0xA5 0x5A` filters non-system BLE traffic.
* **State Flags:** Reports operational state, prior state, and lid/refill transition indicators.
* **Integrity:** Trailing 32-bit CRC drops malformed or noisy RF frames before cloud publishing.

---

## Repository Structure

```
nrf52-esp32-ble-iot-network/
├── firmware/
│   ├── nrf52840-sensor-node/        # Seeed XIAO nRF52840 (Bluefruit BLE 5.0 + LittleFS)
│   │   ├── src/main.cpp
│   │   ├── include/node_config.h
│   │   └── platformio.ini
│   │
│   └── esp32-telemetry-gateway/     # ESP32 BLE-to-MQTT edge gateway
│       ├── src/main.cpp
│       ├── include/config.example.h
│       └── platformio.ini
│
├── protocol/
│   ├── packet_schema.h              # Shared 16-byte packed frame definition
│   └── protocol.h
├── tools/
│   └── ble_packet_sniffer.py        # Python Bleak sniffer & CRC-32 validator
├── docs/
│   └── ARCHITECTURE.md              # Topology & state machine notes
├── .github/workflows/
│   └── firmware-build.yml           # PlatformIO CI workflow
├── LICENSE
└── README.md
```

---

## Compilation & Quick Start

### 1. Build nRF52840 Node Firmware
```bash
cd firmware/nrf52840-sensor-node
pio run
```

### 2. Build ESP32 Gateway Firmware
```bash
cd firmware/esp32-telemetry-gateway
pio run
```

### 3. Run Python Packet Sniffer
```bash
python tools/ble_packet_sniffer.py
```

---

## License & Attribution

This project is licensed under the **Proprietary Source-Available Showcase License** — see the [LICENSE](LICENSE) file for details.  
*Published strictly for technical architecture evaluation and engineering review; unauthorized commercial deployment is prohibited.*

Engineered by **[Kadir Mercan](https://www.linkedin.com/in/kadir-mercan-/)**  
*Mechatronics Engineer | Embedded Systems, Multi-Layer PCB Design & Industrial IoT* • [kadirmercan5@gmail.com](mailto:kadirmercan5@gmail.com)
