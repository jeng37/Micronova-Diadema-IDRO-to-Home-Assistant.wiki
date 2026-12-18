# 🏠 Zwei Wärmequellen · Two heat sources

## 🇩🇪 Deutsch

Diese Anlage heizt das **ganze Haus – Heizkörper und Warmwasser – aus zwei unabhängigen Wärmequellen**, mit den **zwei 850-l-Puffern** als Drehscheibe:

1. **Buderus Logamatic 2107 Ölheizung** – Live-Werte über die Firmware **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (ESP32 an der KM271-Schnittstelle, MQTT + Web-UI).
2. **Micronova Diadema IDRO Pelletkessel** (dieses Projekt) – lädt die Puffer.

Der **Sonoff THR316D** bringt beide Systeme **automatisch** zusammen – **Pellet hat Vorrang, Öl ist die Reserve**:

- **Puffer heiß (≥ Sollwert):** Ölbrenner geht **automatisch AUS**; die Puffer heizen Haus + Warmwasser allein.
- **Puffer unter Sollwert + Heizbedarf ODER Behälter leer:** der **Ölbrenner übernimmt automatisch** wieder.

![ESP_Buderus_KM271 Web-UI (© dewenni, MIT)](https://github.com/dewenni/ESP_Buderus_KM271/raw/main/Doc/weubui_dash.png)

---

## 🇬🇧 English

This installation heats the **whole house – radiators and domestic hot water – from two independent heat sources**, with the **two 850 l buffers** as the hub:

1. **Buderus Logamatic 2107 oil heating** – live values via **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (ESP32 on the KM271 interface, MQTT + web UI).
2. **Micronova Diadema IDRO pellet boiler** (this project) – charges the buffers.

The **Sonoff THR316D** makes the two systems cooperate **automatically** – **pellet has priority, oil is the fallback**:

- **Buffers hot (≥ set point):** oil burner **OFF** automatically; buffers heat the house + hot water on their own.
- **Buffers below set point + heat demand, OR hopper empty:** the **oil burner automatically takes over** again.

> **Credit:** the Buderus side is **not** part of this repo. It uses **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (MIT; base code by Michael Mayer). The image is from that project.
