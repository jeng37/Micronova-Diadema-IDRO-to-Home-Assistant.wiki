# 🏠 Zwei Wärmequellen · Two heat sources

🇬🇧 **English** · [🇩🇪 Deutsch](Two-Heat-Sources-DE)

This installation heats the **whole house – radiators and domestic hot water – from two independent heat sources**, with the **two 850 l buffers** as the hub:

1. **Buderus Logamatic 2107 oil heating** – live values via **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (ESP32 on the KM271 interface, MQTT + web UI).
2. **Micronova Diadema IDRO pellet boiler** (this project) – charges the buffers.

The **Sonoff THR316D** makes the two systems cooperate **automatically** – **pellet has priority, oil is the fallback**:

- **Buffers hot (≥ set point):** oil burner **OFF** automatically; buffers heat the house + hot water on their own.
- **Buffers below set point + heat demand, OR hopper empty:** the **oil burner automatically takes over** again.

> **Credit:** the Buderus side is **not** part of this repo. It uses **[dewenni / ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271)** (MIT; base code by Michael Mayer). The image is from that project.
