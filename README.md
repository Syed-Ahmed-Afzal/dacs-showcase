# DACS: Door Access Control System

A fingerprint door access and attendance system on the ESP32. Built as a fully working prototype to go deep on ESP-IDF, FreeRTOS and connected-device design.

> The firmware source is kept in a private repository. This page describes the design.

## What it does

- Unlocks a door when an enrolled fingerprint is recognised and writes an attendance record with date, time and user.
- Lets an admin add, rename, delete and list users from a mobile app over Bluetooth Low Energy.
- Keeps one attendance file per month on an SD card, readable over BLE or uploaded to a server on request.
- Accepts remote commands over MQTT: unlock the door, upload logs, report device and SD card status, restart, start a firmware update.
- Updates its own firmware over HTTPS (OTA).

## System overview

```mermaid
flowchart LR
    FP[R503 fingerprint sensor] -- UART + wake-up IRQ --> ESP[ESP32<br/>ESP-IDF + FreeRTOS]
    APP[Mobile app] -- BLE GATT --> ESP
    ESP -- GPIO --> LOCK[Door lock]
    ESP -- SPI --> SD[(SD card<br/>monthly logs)]
    ESP -- MQTT --> BROKER[MQTT broker]
    ESP -- HTTPS --> SRV[Log upload and OTA server]
    ESP -- SNTP --> NTP[NTP time]
```

## Firmware design

| Part | How it works |
|---|---|
| Fingerprint task | The sensor's wake-up pin fires a GPIO interrupt; the ISR gives a semaphore and the task wakes, runs search or enrollment, logs the result and drives the lock. The interrupt is re-armed only after the finger is lifted. |
| R503 driver | Packet framing, checksum and confirmation-code handling over UART; enrollment and search use the sensor's automatic modes. |
| BLE | NimBLE GATT service with RX (write) and TX (notify) characteristics. Commands use a table-driven dispatcher; large replies are split to the negotiated MTU. |
| MQTT | Topic scheme `dacs/<device-id>/<app\|esp>/<module>/<action>`, a route table for commands, last-will message and a 30 s heartbeat. |
| HTTPS worker | A separate task, woken by a semaphore, streams a log file to the server in chunks or runs the OTA update, so network work never blocks the main loop. |
| OTA | `esp_https_ota` with TLS certificate checking, onto a factory + ota_0 + ota_1 partition layout in 4 MB flash. |
| Storage | Wi-Fi credentials and user names in NVS; attendance logs on FAT over SPI SD. |
| Wi-Fi | Provisioned over BLE; if new credentials fail, the device returns to the previous network. Time comes from NTP, or from the phone over BLE when offline. |

## Hardware

ESP32 (4 MB flash) · R503 capacitive fingerprint sensor · micro-SD card module · door lock driver · RGB status LED

## Tech

C · ESP-IDF 5.5 · FreeRTOS · NimBLE · MQTT · HTTPS / TLS · OTA · NVS · FATFS · UART · SPI · GPIO interrupts
