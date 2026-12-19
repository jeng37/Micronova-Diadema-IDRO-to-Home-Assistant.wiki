# 🛢️ Pufferpumpe · Buffer pump (Sonoff THR316D + Tasmota)

[🇬🇧 English](Buffer-Pump-THR316D) · 🇩🇪 **Deutsch**

![Verkabelung THR316D, Pumpe, DS18B20](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/puffer-wiring.png)


Die Pufferladepumpe wird von einem **Sonoff THR316D** mit **Tasmota** geschaltet. Je ein **DS18B20** pro Puffer misst die Temperatur; eine Tasmota-Rule schaltet mit Hysterese über **beide** Puffer. Home Assistant setzt die Schwellen, schaltet Automatik/Hand und prüft alle 5 min, dass Tasmota die konfigurierten Werte nutzt.

![Pumpenlogik](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/puffer-logic.png)

| Bedingung | Pumpe |
|---|---|
| Puffer 1 **oder** 2 ≥ Mem1 (Einschalt) | **EIN** |
| Puffer 1 **und** 2 ≤ Mem2 (Ausschalt) | **AUS** |
| dazwischen | hält Zustand |

- Schwellen: `input_number.pufferpumpe_einschalt_temperatur` / `_ausschalt_temperatur` → MQTT `Mem1`/`Mem2` (nur wenn AUS < EIN).
- Automatik/Hand: `input_boolean.pufferpumpe_automatik` → `Rule2 1`/`Rule2 0`.
- **Leersaugschutz:** schaltet die Pumpe AUS, sobald der wärmste Puffer ≤ Ausschalt-Temp – auch im Handbetrieb.

![HA – Pufferpumpen-Regelung](https://github.com/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/raw/main/docs/ha-puffer-regelung.png)
