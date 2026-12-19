# 🧰 Hardware (ESP32 Wemos D1 mini 32)

[🇬🇧 English](Hardware) · 🇩🇪 **Deutsch**

Der ESP32 hängt am **Micronova-Serial-Port** des Ofens (die 3-polige Buchse: **VCC · DATA · GND**). TX wird über einen Transistor invertiert; der ESP sieht sein eigenes TX-Echo (`discard_tx_echo: true`).

```
Micronova DATA -> 100k -> MITTELPUNKT -> GPIO26 (RX)
                               |
                              220k -> GND
GPIO22 (TX) -> 10k -> 2N2222 Basis, Kollektor -> Micronova DATA, Emitter -> GND
VL53L0X: VIN 3V3, GND, SDA GPIO19, SCL GPIO23 (50 kHz)
```

- **VCC** → ESP 5V · **GND** → ESP GND · **DATA** → 100k/Transistor-Knoten.
- Buchse stromlos messen (GND = Durchgang zu Masse, VCC = Spannung) – **VCC und GND nie vertauschen**.

![Verkabelung ESP32 ↔ Micronova + VL53L0X](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/wiring.png)

### Original-WiFi-Modul öffnen (so wurden die Pins gefunden)
![ESP32-Pins](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/ESP32_Pins.jpg)
![USB-UART-Anschluss](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/ESP32_Usb2UART.jpg)

---
