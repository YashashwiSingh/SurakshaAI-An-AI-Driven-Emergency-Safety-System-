<div align="center">

# 🛡️ SurakshaAI
### *AI-Driven Emergency Safety System*

[![Android](https://img.shields.io/badge/Android-Studio-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/studio)
[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Lite-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com)
[![Bluetooth](https://img.shields.io/badge/Bluetooth-Mesh_API-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)](https://developer.android.com/guide/topics/connectivity/bluetooth)
[![Status](https://img.shields.io/badge/Status-In_Development-FF6B6B?style=for-the-badge)]()

<br/>

> **SurakshaAI** is an Android application designed for emergency safety scenarios where internet connectivity is unavailable or unreliable.  
> It uses **Bluetooth mesh networking** for offline communication, **AI-powered voice and keyword detection** for automatic SOS triggering, and **real-time location sharing** to connect people in danger with those who can help.

<br/>

```
No Internet? No Problem.
SurakshaAI keeps you connected when it matters most.
```

</div>

---

## 📌 Table of Contents

- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Core Components](#-core-components)
- [AI & Detection Engine](#-ai--detection-engine)
- [Bluetooth Mesh Network](#-bluetooth-mesh-networking)
- [Location Sharing](#-real-time-location-sharing)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Use Cases](#-use-cases)
- [Roadmap](#-roadmap)

---

## 🚨 The Problem

During emergencies — natural disasters, remote area accidents, areas with network congestion or infrastructure failure — **conventional communication breaks down**:

- 📵 Cellular networks get **overloaded or destroyed**
- 🌐 Internet-dependent SOS apps **become useless**
- 📍 Victims can't share their **location** with rescuers
- ⏱️ Precious **response time is lost** manually triggering alerts

---

## 💡 The Solution

SurakshaAI creates a **self-healing, offline-first emergency network** using the devices people already carry — their smartphones. By chaining Bluetooth connections between nearby devices, the app forms a **mesh network** that can relay SOS signals and location data across large areas without any internet or cellular infrastructure.

Combined with **AI-powered automatic detection**, users don't even need to manually press a button — the system triggers alerts on its own when it hears distress voices or keywords.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📡 **Offline Mesh Communication** | Bluetooth mesh networking enables device-to-device SOS relay without internet |
| 🎙️ **AI Voice Detection** | TensorFlow Lite model detects distress in voice patterns automatically |
| 🔑 **Keyword Trigger** | NLP-based keyword spotting (e.g., "help", "bachao", "emergency") activates SOS |
| 📍 **Real-Time Location Sharing** | GPS coordinates broadcast through the mesh to connected rescuers |
| 🤖 **OpenAI Integration** | Intelligent response suggestions and context-aware emergency guidance |
| 🔋 **Low-Power Design** | Optimized for extended operation during prolonged emergency scenarios |

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User's Device                        │
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  Microphone  │    │  GPS Module  │    │  Bluetooth   │  │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘  │
│         │                   │                   │          │
│         ▼                   ▼                   ▼          │
│  ┌────────────────────────────────────────────────────┐    │
│  │              AI Detection Engine                   │    │
│  │                                                    │    │
│  │  ┌──────────────┐      ┌─────────────────────┐    │    │
│  │  │ TensorFlow   │      │   NLP Keyword       │    │    │
│  │  │ Lite Voice   │      │   Spotting Engine   │    │    │
│  │  │ Classifier   │      │   (OpenAI API)      │    │    │
│  │  └──────┬───────┘      └──────────┬──────────┘    │    │
│  │         └──────────┬──────────────┘               │    │
│  │                    ▼                               │    │
│  │           SOS Trigger Decision                     │    │
│  └────────────────────┬───────────────────────────────┘    │
│                       │                                     │
│                       ▼                                     │
│  ┌────────────────────────────────────────────────────┐    │
│  │          Bluetooth Mesh Communication Layer        │    │
│  │                                                    │    │
│  │   [Device A] ←──→ [Device B] ←──→ [Device C]      │    │
│  │       ↑                                  ↓         │    │
│  │   [Victim]                         [Rescuer/       │    │
│  │                                     Authority]     │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 Core Components

### 1. Emergency Detection Layer
Continuously monitors audio input in the background using a lightweight on-device model. When a distress pattern is detected — either through voice tone analysis or keyword recognition — it automatically assembles and broadcasts an SOS packet without requiring manual input.

### 2. Mesh Communication Layer
Uses Android's **Bluetooth API** to discover nearby SurakshaAI-enabled devices and form a dynamic peer-to-peer mesh. SOS signals and location data are **relayed hop-by-hop** across the network, extending communication range far beyond a single device's Bluetooth radius.

### 3. Location Broadcasting Layer
Captures real-time GPS coordinates and packages them with the SOS alert, giving rescuers precise location data even in areas with no cellular signal.

### 4. AI Response Layer
Integrates the **OpenAI API** to provide context-aware emergency guidance — suggesting immediate actions, relaying structured alerts, and helping users communicate effectively during high-stress situations.

---

## 🤖 AI & Detection Engine

### Voice Detection (TensorFlow Lite)
```
Audio Input (Microphone)
        ↓
Preprocessing (Noise reduction, feature extraction)
        ↓
TensorFlow Lite On-Device Model
        ↓
Distress Classification → [Distress | Normal]
        ↓
SOS Trigger (if Distress detected)
```

- Runs **entirely on-device** — no internet required for detection
- Optimized with TensorFlow Lite for **minimal battery and CPU usage**
- Trained to detect distress voice patterns across languages

### Keyword Spotting (NLP)
```
Speech → Text Transcription
        ↓
NLP Keyword Matching Engine
        ↓
Trigger Words: "help", "emergency", "bachao", "fire", "accident", ...
        ↓
SOS Trigger (on keyword match)
```

- Multilingual keyword support — designed for Indian emergency vocabulary
- Combines with voice detection for **dual-confirmation** before triggering to minimize false positives

---

## 📡 Bluetooth Mesh Networking

SurakshaAI's mesh layer is what sets it apart from conventional emergency apps:

```
Normal App:  Device → Internet → Server → Responder   ← FAILS without internet

SurakshaAI: Device A → Device B → Device C → Device D → Responder
                  (Bluetooth hops, no internet needed)
```

| Property | Detail |
|----------|--------|
| **Protocol** | Android Bluetooth API (BLE + Classic) |
| **Topology** | Dynamic mesh — devices join/leave automatically |
| **Range Extension** | Each device extends the network radius by ~10–30 meters |
| **Payload** | SOS flag + GPS coordinates + timestamp + device ID |
| **Resilience** | Self-healing — if one node drops, signal re-routes through others |

---

## 📍 Real-Time Location Sharing

- GPS coordinates captured at the moment of SOS trigger
- Packaged with the emergency signal and relayed across the mesh
- **Updates continuously** as the victim moves, keeping rescuers on track
- Works with the device's built-in GPS — no additional hardware needed

---

## 🛠 Tech Stack

| Technology | Role |
|------------|------|
| ![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white&style=flat) | Core Android application development |
| ![Android Studio](https://img.shields.io/badge/-Android_Studio-3DDC84?logo=androidstudio&logoColor=white&style=flat) | IDE and build environment |
| ![TensorFlow Lite](https://img.shields.io/badge/-TensorFlow_Lite-FF6F00?logo=tensorflow&logoColor=white&style=flat) | On-device voice distress detection |
| ![NLP](https://img.shields.io/badge/-NLP_Engine-4B8BBE?style=flat) | Keyword spotting and speech processing |
| ![OpenAI API](https://img.shields.io/badge/-OpenAI_API-412991?logo=openai&logoColor=white&style=flat) | Intelligent emergency response guidance |
| ![Bluetooth API](https://img.shields.io/badge/-Bluetooth_API-0082FC?logo=bluetooth&logoColor=white&style=flat) | Mesh network communication layer |
| ![GPS](https://img.shields.io/badge/-GPS_/_Location_API-34A853?logo=googlemaps&logoColor=white&style=flat) | Real-time location tracking and sharing |

---

## 🚀 Getting Started

### Prerequisites

- Android Studio (latest stable)
- Android device or emulator running **Android 8.0 (API 26)** or higher
- Bluetooth and Location permissions enabled
- OpenAI API key (for AI response features)

### Setup

```bash
# Clone the repository
git clone https://github.com/your-username/SurakshaAI.git
cd SurakshaAI
```

1. Open the project in **Android Studio**
2. Add your OpenAI API key to `local.properties`:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```
3. Sync Gradle dependencies
4. Build and run on a physical device (recommended — Bluetooth requires real hardware)

### Permissions Required

```xml
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
```

---

## 🎯 Use Cases

| Scenario | How SurakshaAI Helps |
|----------|---------------------|
| 🌊 **Natural Disaster** (flood, earthquake) | Mesh network survives infrastructure destruction; voice detection triggers SOS hands-free |
| 🏔️ **Remote Area Trekking Accident** | Bluetooth relay chains between group members; GPS location sent to rescuers |
| 🔥 **Fire / Building Emergency** | Keyword "fire" or distress voice auto-triggers alert to all nearby devices |
| 👩 **Personal Safety Threat** | Discreet voice-activated SOS without needing to unlock the phone |
| 🏙️ **Network Congestion Events** | Works when cellular towers are overwhelmed during large incidents |

---

## 🗺 Roadmap

- [x] Core Android application structure
- [x] Bluetooth mesh networking layer
- [x] AI-based voice and keyword detection
- [x] Real-time GPS location sharing
- [ ] Multi-hop mesh routing optimization
- [ ] Offline map integration for rescuer view
- [ ] Battery-efficient background listening mode
- [ ] Multi-language keyword model training
- [ ] Integration with official emergency services API
- [ ] Wearable device (smartwatch) companion app

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---
