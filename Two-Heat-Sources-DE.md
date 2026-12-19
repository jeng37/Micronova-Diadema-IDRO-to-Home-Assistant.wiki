# 🏠 Zwei Wärmequellen · Two heat sources

[🇬🇧 English](Two-Heat-Sources) · 🇩🇪 **Deutsch**

Diese Anlage heizt das **ganze Haus – Heizkörper und Warmwasser – aus zwei unabhängigen Wärmequellen**, mit den **zwei 850-l-Puffern** als Drehscheibe:

1. **Buderus Logamatic 2107 Ölheizung** – Live-Werte über die Firmware **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (ESP32 an der KM271-Schnittstelle, MQTT + Web-UI).
2. **Micronova Diadema IDRO Pelletkessel** (dieses Projekt) – lädt die Puffer.

Der **Sonoff THR316D** bringt beide Systeme **automatisch** zusammen – **Pellet hat Vorrang, Öl ist die Reserve**:

- **Puffer heiß (≥ Sollwert):** Ölbrenner geht **automatisch AUS**; die Puffer heizen Haus + Warmwasser allein.
- **Puffer unter Sollwert + Heizbedarf ODER Behälter leer:** der **Ölbrenner übernimmt automatisch** wieder.

![ESP_Buderus_KM271 Web-UI (© dewenni, MIT)](https://github.com/dewenni/ESP_Buderus_KM271/raw/main/Doc/weubui_dash.png)
