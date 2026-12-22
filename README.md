# Guptchar v6.5 — Zero-Server Encrypted Mesh Messenger

An offline-first, zero-server, end-to-end encrypted (E2EE) mesh messenger designed for low-connectivity and disaster-resilient environments.

**Live Web Demo:** [https://rahulrajvedi.github.io/guptchar-mesh/](https://rahulrajvedi.github.io/guptchar-mesh/)
**Direct Android APK (BLE Mesh):** https://rahulrajvedi.github.io/guptchar-mesh/guptchar-ble.apk

---

## Key Features

- **3 Transport Modes:**
  - **Local Wi-Fi (WebRTC DataChannels):** Direct peer-to-peer messaging over local networks without internet access.
  - **Android BLE GATT (Capacitor + Kotlin):** Native Bluetooth Low Energy radio transport for offline nearby communication (Android app build).
  - **Nostr Relays (NIP-01):** Optional decentralized relay fallback when internet connectivity is available.
- **End-to-End Encryption (Web Crypto API):**
  - Ephemeral **ECDH P-256** key exchange
  - **AES-256-GCM** authenticated payload encryption
  - **Optical QR Handshakes** for out-of-band peer pairing
- **Zero Central Servers:** No phone numbers, no user accounts, and no cloud message storage.

---

## Tech Stack

- **Frontend & Web Transport:** HTML5, Tailwind CSS, JavaScript (ES6+), WebRTC, Web Crypto API
- **Mobile / Native Radio:** Capacitor, Kotlin (Android BLE GATT Foreground Service)
- **Decentralized Fallback:** Nostr Protocol (NIP-01)

---

## Quick Start

1. Open the live web demo: [https://rahulrajvedi.github.io/guptchar-mesh/](https://rahulrajvedi.github.io/guptchar-mesh/)
2. Or run locally by opening `index.html` via a local HTTPS/localhost server (required for Web Crypto API and WebRTC).

> **Note:** Guptchar is an ongoing security-engineering prototype built for research and educational demonstration.

---

## Author

**Rahul Raj**  
B.Tech CSE (Cyber Security) | Government Engineering College, West Champaran  
- **GitHub:** [github.com/rahulrajvedi](https://github.com/rahulrajvedi)
- **LinkedIn:** [linkedin.com/in/rahulrajvedi](https://www.linkedin.com/in/rahulrajvedi/)
