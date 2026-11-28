# Hybrid XIAO nRF52840 & ESP32 Wireless Sensor Network Architecture

This document outlines the dual-platform topology combining **Seeed Studio XIAO nRF52840** battery-powered dispenser nodes with **Espressif ESP32** Wi-Fi/MQTT telemetry gateways.

---

## 1. Network Topology

```mermaid
flowchart TD
    subgraph BatteryNodes ["Battery Dispenser Nodes (4x AA Pack)"]
        N1["XIAO nRF52840 Node 01<br/>Bluefruit BLE 5.0 + LittleFS"] -->|"BLE 5.0 Broadcast<br/>16-Byte Packed Frame"| GW
        N2["XIAO nRF52840 Node 02<br/>Bluefruit BLE 5.0 + LittleFS"] -->|"BLE 5.0 Broadcast<br/>16-Byte Packed Frame"| GW
    end

    subgraph EdgeGateway ["Edge Gateway (ESP32 - Mains Powered)"]
        GW["Non-Blocking Gateway FSM"]
        P1["1. NimBLE Scan & Filter"] --> P2["2. CRC-32 Verification"] --> P3["3. NVS Flash Persistence"] --> P4["4. Wi-Fi / MQTT Coexistence"]
        GW -.-> P1
    end

    subgraph CloudMQTT ["Cloud Telemetry Ingestion"]
        P4 -->|"MQTTS / TLS 1.2 (Port 8883)"| BROKER["AWS IoT Core / MQTT Broker"]
        BROKER --> DASH["Fleet Monitoring Dashboard"]
    end
```

---

## 2. Platform Roles & Engineering Decisions

### A. Seeed Studio XIAO nRF52840 — Dispenser Sensor Node
- **Power Source:** Powered from the dispenser's **4× AA battery compartment** rather than external mains wiring.
- **Firmware Stack:** Built on **Adafruit Bluefruit52 (`Nordic SoftDevice S140`)** with internal **LittleFS** storage to retain actuation counters across battery swaps and brownouts.
- **Event Handling:** Interrupt-driven pulse counting and debounced lid microswitch detection track refill events and remaining consumable ratio, broadcasting compact 16-byte BLE frames without requiring persistent GATT connections for routine telemetry.

### B. Espressif ESP32 — Edge Wi-Fi / MQTT Gateway
- **Role:** Bridges local BLE sensor nodes to cloud MQTT brokers over Wi-Fi.
- **Radio Scheduling:** Alternates NimBLE scanning windows with Wi-Fi/MQTT publishing inside a non-blocking state machine (`INIT`, `WIFI_CONNECT`, `MQTT_CONNECT`, `BLE_SCAN`, `VALIDATE_CRC`, `BUFFER_RECORD`, `DISPATCH`, `OTA_CHECK`, `IDLE`, `FAULT_RECOVERY`) to avoid single-radio contention.
- **Persistence:** Stores counters and node metadata in **NVS Flash** to prevent telemetry regression on power loss.
