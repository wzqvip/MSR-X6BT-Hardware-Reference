# MSR X6BT Hardware Reference & Open Software Initiative

This repository contains high-resolution teardown photos and component analysis of the MSR X6BT magnetic stripe reader/writer.

# MSR X6BT Hardware Reference & Open Software Initiative

## ⚠️ Statement of Purpose (声明)

This repository contains high-resolution teardown photos and component analysis of the **MSR X6BT** magnetic stripe reader/writer.

**The goal of this project is strictly to facilitate the development of Open-Source Software (OSS) clients.** There is currently a lack of clean, ad-free, and open-source software for this device, especially for Bluetooth mobile applications. By providing the hardware architecture, I hope to help developers understand the physical layer and write better drivers, Python scripts, or cross-platform apps (Android/Linux/Windows) via USB and Bluetooth Serial communication.

**Please note:** This repository is **NOT** intended for hardware reverse engineering, cloning, or manufacturing counterfeit devices. No schematics or PCB gerber files are provided.

---

## 📷 Teardown Photos

![1774823334131](image/README/1774823334131.png)

![1774823337700](image/README/1774823337700.png)![1774823342848](image/README/1774823342848.png)![1774823346614](image/README/1774823346614.png)![1774823350155](image/README/1774823350155.png)![1774823353220](image/README/1774823353220.png)

---

## 💻 Hardware Specifications & Chipset

Based on the physical teardown, here is the component breakdown of the MSR X6BT:

* **Product Model:** MSR X6BT (Bluetooth + USB Portable Encoder)
* **Legacy Lineage:** Fully command-compatible with the classic MSR605 / MSR206 protocols.
* **Core Components:**
  * **MCU (Main Controller):** Silicon Labs `C8051F321` (8051-core microcontroller with an integrated USB controller). Handles all logic, F2F decoding, and USB/Serial handshaking.
  * **EEPROM (Memory):** STMicroelectronics `24C256` (256-Kbit I2C). Likely stores device configuration, BPI settings, and temporary read/write buffers.
  * **Relays:** AXICOM `FP2 D3009` (5V signal relays). Used to switch the heavy currents required for writing Hi-Co (High Coercivity) cards.
  * **Current Limiting:** Massive wirewound/cement resistors (R36, R37, R38) paired with the relays for track 1, 2, and 3 write heads.
  * Bluetooth Chip: YiChip YC1021

---

## 🔌 Communication Interfaces

The device does not use complex proprietary drivers. It relies on standard serial communication protocols:

* **USB Mode:** Enumerates as a standard HID device or Virtual COM port.
* **Bluetooth Mode:** Uses standard Bluetooth Serial Port Profile (SPP) / BLE UART.

---

## 🚀 Call for Open Source Software (OSS)

Currently, the official mobile apps (like EasyMSR) are closed-source and heavily monetized with in-app purchases.
If you are a developer, you can use the information here to build:

1. Open-source Android/iOS apps using Bluetooth Serial APIs.
2. Python-based CLI tools for Linux/Windows.
3. Automated testing scripts for card formatting.

Feel free to open an issue or submit a pull request if you have started an open-source client project!
