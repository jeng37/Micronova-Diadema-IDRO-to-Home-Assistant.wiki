# 🔥 Micronova Diadema IDRO → Home Assistant

[🇬🇧 English](Home) · 🇩🇪 **Deutsch**

<p align="center">
  <img src="https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/Diadema_IDRO.png" alt="Extraflame / La Nordica Diadema IDRO" width="420">
</p>

![ESPHome web UI](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/web-ui.png)


Lokale, cloudfreie Steuerung und Diagnose eines **Extraflame / La Nordica Diadema IDRO** Hydro-Pelletkessels (Micronova-Platine) mit **ESP32 + ESPHome** – inklusive vollem **Technikermenü** im Web-UI, EEPROM-Backups in Home Assistant und Live-Ofenstatus. Dazu die **Pufferspeicher-Steuerung** (Sonoff THR316D + Tasmota) und das Zusammenspiel mit einer **Buderus-Ölheizung**.

**Das Projekt besteht aus drei Teilen:**
1. **ESP32 am Ofen** – liest/schreibt die Micronova-Platine (Status, Temperaturen, Leistung, Wochenplan, Technikermenü).
2. **Pufferpumpe THR316D** – lädt die Puffer, Hysterese über beide Speicher.
3. **Zwei Wärmequellen** – Pellet/Puffer hat Vorrang, die Buderus-Ölheizung ist die automatische Reserve.

➡️ Navigation in der Seitenleiste. Start: [Installation](Installation-DE).
