# 🛢️ Pufferpumpe · Buffer pump (Sonoff THR316D + Tasmota)

🇬🇧 **English** · [🇩🇪 Deutsch](Buffer-Pump-THR316D-DE)

![Verkabelung THR316D, Pumpe, DS18B20](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/puffer-wiring.png)


The buffer charging pump is switched by a **Sonoff THR316D** running **Tasmota**. One **DS18B20** probe per buffer measures the temperature; a Tasmota rule switches the pump with a hysteresis over **both** buffers. Home Assistant sets the thresholds, toggles automatic/manual and checks every 5 min that Tasmota uses the configured values.

| Condition | Pump |
|---|---|
| Buffer 1 **or** 2 ≥ Mem1 (switch-on) | **ON** |
| Buffer 1 **and** 2 ≤ Mem2 (switch-off) | **OFF** |
| in between | keeps state |

- Thresholds: `input_number.pufferpumpe_einschalt_temperatur` / `_ausschalt_temperatur` → MQTT `Mem1`/`Mem2` (only if OFF < ON).
- Automatic/manual: `input_boolean.pufferpumpe_automatik` → `Rule2 1`/`Rule2 0`.
- **Anti-dry-run protection:** turns the pump OFF as soon as the hottest buffer ≤ switch-off temp – even in manual mode.

![HA – buffer dashboard](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/ha-puffer.png)

> Tasmota-Konsolenbefehle · console commands: `puffer-thr316d/tasmota_console_setup.txt`
