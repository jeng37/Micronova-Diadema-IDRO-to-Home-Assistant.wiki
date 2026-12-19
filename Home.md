# 🔥 Micronova Diadema IDRO → Home Assistant

🇬🇧 **English** · [🇩🇪 Deutsch](Home-DE)

<p align="center">
  <img src="https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/Diadema_IDRO.png" alt="Extraflame / La Nordica Diadema IDRO" width="420">
</p>

![ESPHome web UI](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/web-ui.png)


Local, cloud-free control and diagnostics for an **Extraflame / La Nordica Diadema IDRO** hydro pellet boiler (Micronova board) with **ESP32 + ESPHome** – including a full **technician menu** in the web UI, EEPROM backups in Home Assistant and a live stove status. Plus the **buffer-tank control** (Sonoff THR316D + Tasmota) and the interplay with a **Buderus oil heating**.

**The project has three parts:**
1. **ESP32 on the stove** – reads/writes the Micronova board (status, temperatures, power, weekly plan, technician menu).
2. **Buffer pump THR316D** – charges the tanks, hysteresis over both buffers.
3. **Two heat sources** – pellet/buffer has priority, the Buderus oil heating is the automatic fallback.

➡️ Use the sidebar to navigate. Start with [Installation](Installation).
