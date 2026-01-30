# YikYak (Offline Edition) 📡

**No Internet. No Servers. No Login. Just Vibes.**

This is a peer-to-peer (P2P) mesh messaging application that works completely offline. It uses **Bluetooth Low Energy (BLE)** to create a local network, allowing devices to chat anonymously without Wi-Fi or cellular data.



[Image of Mesh Network Topology]


## 🚀 Features

* **100% Offline:** Zero dependency on ISPs or servers.
* **Bluetooth Mesh:** Messages hop between devices to extend range.
* **Anonymous:** No sign-ups, no profiles, just an ID.
* **Minimalist UI:** High-contrast, distraction-free "YikYak" aesthetic.
* **Battery Efficient:** Optimized for BLE Low Latency.

## 🛠️ How It Works

1.  **Advertise:** Your phone broadcasts a unique "Service UUID" via Bluetooth.
2.  **Scan:** It simultaneously listens for other phones broadcasting the same ID.
3.  **Connect:** When two phones find each other, they form a direct GATT link.
4.  **Sync:** Messages are flooded across the network instantly.

## 📱 Installation

1.  Go to the **[Releases](../../releases)** page.
2.  Download the latest `YikYak.apk`.
3.  Install on at least two Android devices.
4.  Grant **Location** and **Bluetooth** permissions (Required for BLE).
5.  Start chatting!

## 🔧 Tech Stack

* **Language:** Kotlin
* **Architecture:** MVVM
* **Connectivity:** Android Bluetooth Low Energy (BLE) API
* **UI:** Jetpack Compose

---
*Built for the Hackathon 2026. Educational use only.*