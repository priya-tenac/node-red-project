# Smart Gas Leakage Detection System

A real-time IoT-based gas leakage detection and monitoring system built using Node-RED, ThingsBoard, ThingSpeak, and MQTT. The system detects gas levels, classifies them as SAFE, MEDIUM GAS, or DANGER, and sends alerts via email and dashboard visualizations.

---

##  Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Project Setup](#project-setup)
- [Node-RED Flow](#node-red-flow)
- [ThingsBoard Dashboard](#thingsboard-dashboard)
- [ThingSpeak Integration](#thingspeak-integration)
- [MQTT Integration](#mqtt-integration)
- [Email Alerts](#email-alerts)
- [Gas Level Classification](#gas-level-classification)
- [How to Run](#how-to-run)


---

## Overview

The Smart Gas Leakage Detection System is an IoT project designed to monitor gas concentration levels in real time. When dangerous gas levels are detected, the system:

- Displays live data on a Node-RED dashboard
- Sends telemetry to ThingsBoard EU Cloud
- Logs data to ThingSpeak for historical analysis
- Publishes alerts via MQTT
- Sends email notifications automatically

---

##  Features

- Real-time gas level monitoring
- Three-level gas classification: SAFE / MEDIUM GAS / DANGER
- Live line chart and gauge on Node-RED dashboard
- ThingsBoard cloud dashboard with historical data
- ThingSpeak channel for data logging and visualization
- MQTT publish on `gas/leakage` topic
- Automated email alerts on gas detection
- Switch-based routing for different alert levels
- Debug nodes for real-time monitoring

---

## System Architecture

```
[Gas Sensor / Inject Node]
        │
        ▼
  [function 1] ── Classifies gas level
        │
        ├──► [Gas CHart]         → Node-RED Dashboard Chart
        ├──► [Gas Level]         → Node-RED Gauge Widget
        ├──► [Status]            → Node-RED Text Widget
        ├──► [gas/leakage]       → MQTT Broker
        ├──► [ThingsBoard Send]  → ThingsBoard EU Cloud
        ├──► [ThingSpeak Send]   → ThingSpeak Channel
        ├──► [Gas Alert Email Body] → [Send Gas Alert] → Email
        └──► [switch] ──► [debug 3]
```


##  Hardware Requirements

| Component | Description |
|-----------|-------------|
| ESP32 / NodeMCU | Microcontroller with Wi-Fi |
| MQ2 / MQ5 Gas Sensor | Detects LPG, smoke, methane |
| Jumper Wires | For connections |
| Breadboard | For prototyping |
| USB Cable | For programming ESP32 |

### Wiring

| Sensor Pin | ESP32 Pin |
|------------|-----------|
| VCC | 3.3V or 5V |
| GND | GND |
| AO (Analog Out) | GPIO34 |
| DO (Digital Out) | GPIO35 (optional) |

---

## Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| Node-RED | Latest | Flow-based IoT middleware |
| Node.js | 18+ | Runtime for Node-RED |
| Arduino IDE | 2.x | Programming ESP32 |
| ThingsBoard EU Cloud | Free tier | Cloud dashboard |
| ThingSpeak | Free tier | Data logging |
| MQTT Broker | Mosquitto | Message broker |

### Node-RED Plugins Required

```bash
npm install node-red-dashboard
npm install node-red-contrib-mqtt-broker
```

---

## Project Setup

### 1. Clone or Import Flow

Import the Node-RED flow JSON into your Node-RED instance:

1. Open Node-RED at `http://localhost:1880`
2. Click the hamburger menu (top right)
3. Select **Import**
4. Paste the flow JSON
5. Click **Import**

### 2. Configure ThingsBoard

1. Sign up at [eu.thingsboard.cloud]
2. Go to **Entities → Devices → Add Device**
3. Name it `GasSensor`
4. Copy the **Device Access Token**
5. Update the ThingsBoard HTTP node URL:



### 3. Configure ThingSpeak

1. Sign up at [thingspeak.mathworks.com]
2. Create a new channel named **Gas Monitor**
3. Add **Field 1** as `gas_level`
4. Go to **API Keys** tab and copy the **Write API Key**
5. Update the ThingSpeak HTTP node URL:



### 4. Configure Email Alerts

1. Open the **Send Gas Alert** email node
2. Enter your Gmail address
3. Generate a **Gmail App Password**:
   - Go to Google Account → Security → App Passwords
   - Generate password for "Mail"
4. Enter the App Password in the node
5. Set recipient email address

### 5. Configure MQTT

1. Open the **gas/leakage** MQTT node
2. Set broker to `localhost` or your MQTT broker IP
3. Set port to `1883`
4. Topic is already set to `gas/leakage`

---

## Node-RED Flow

### Nodes Description

| Node | Type | Description |
|------|------|-------------|
| Safe Gas | Inject | Simulates safe gas level (< 300 ppm) |
| Medium gas | Inject | Simulates medium gas level (300-700 ppm) |
| Danger | Inject | Simulates dangerous gas level (> 700 ppm) |
| function 1 | Function | Classifies gas and routes messages |
| switch | Switch | Routes based on gas level |
| ThingsBoard Send | Function | Formats payload for ThingsBoard |
| ThingsBoard HTTP | HTTP Request | POST to ThingsBoard telemetry API |
| ThingSpeak Send | Function | Formats payload for ThingSpeak |
| ThingSpeak HTTP | HTTP Request | POST to ThingSpeak API |
| gas/leakage | MQTT Out | Publishes gas level to MQTT topic |
| Gas CHart | Dashboard Chart | Line chart of gas levels over time |
| Gas Level | Dashboard Gauge | Circular gauge showing current level |
| Status | Dashboard Text | Shows SAFE / MEDIUM GAS / DANGER |
| Gas Alert Email Body | Template | Formats email body |
| Send Gas Alert | Email | Sends alert email |
| debug 1/2/3 | Debug | For monitoring messages |

### Function 1 — Core Logic

```javascript
var gasValue = msg.payload;

// Determine status
var status = gasValue < 300 ? "SAFE" :
             gasValue < 700 ? "MEDIUM GAS" : "DANGER";

// Output 1: Chart and Gauge (number only)
var msg1 = { payload: gasValue };

// Output 2: Status text
var msg2 = { payload: status };

// Output 3: MQTT message
var msg3 = { payload: { gas_level: gasValue, status: status }};

// Output 4: ThingsBoard and ThingSpeak
var msg4 = { payload: gasValue };

// Output 5: Email alert
var msg5 = { payload: "Gas Alert! Level: " + gasValue + " Status: " + status };

msg.topic = "Gas Level";

return [msg1, msg2, msg3, msg4, msg5];
```

---

## ThingsBoard Dashboard

- **Platform**: ThingsBoard EU Cloud
- **URL**: [eu.thingsboard.cloud]
- **Dashboard Name**: Gas Monitor
- **Device Name**: GasSensor
- **Telemetry Key**: `gas_level`

### Viewing Historical Data

1. Go to **Dashboards → Gas Monitor**
2. Click the clock icon (top right of dashboard)
3. Switch to **History** tab
4. Set custom date range
5. Click **Update**

---

##  ThingSpeak Integration

- **Platform**: ThingSpeak by MathWorks
- **Channel Name**: Gas Monitor
- **Channel ID**: 3320963
- **Access**: Private
- **Field 1**: gas_level

### Viewing Data

1. Go to [thingspeak.mathworks.com]
2. Navigate to **My Channels → Gas Monitor**
3. Click **Private View** to see charts

---

## MQTT Integration

- **Topic**: `gas/leakage`
- **Broker**: localhost (Mosquitto)
- **Port**: 1883
- **Payload format**:

```json
{
  "gas_level": 300,
  "status": "MEDIUM GAS"
}
```

### Subscribe to Topic (Terminal)

```bash
mosquitto_sub -h localhost -t gas/leakage
```

---

## Email Alerts

Automatic email alerts are sent when gas is detected. The email contains:
- Current gas level in ppm
- Status classification (SAFE / MEDIUM GAS / DANGER)
- Timestamp of detection

---

##  Gas Level Classification

| Level | PPM Range | Status | Action |
|-------|-----------|--------|--------|
| Low | 0 - 299 |  SAFE | Monitor only |
| Medium | 300 - 699 | MEDIUM GAS | Alert sent |
| High | 700+ | DANGER | Emergency alert |

---

##  How to Run

1. Start Node-RED:
```bash
node-red
```

2. Open browser: `http://localhost:1880`

3. Click **Deploy** button

4. Open dashboard: `http://localhost:1880/ui`

5. Click inject buttons to simulate gas levels:
   - **Safe Gas** → Normal reading
   - **Medium gas** → Warning reading
   - **Danger** → Critical alert

6. Check all platforms:
   - Node-RED Dashboard: `localhost:1880/ui`
   - ThingsBoard: `eu.thingsboard.cloud`
   - ThingSpeak: `thingspeak.mathworks.com/channels/3320963`


