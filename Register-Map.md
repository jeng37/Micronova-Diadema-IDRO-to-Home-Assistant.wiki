# 🗺️ Register-Map (Diadema IDRO)

## 🇩🇪 Deutsch

Bestätigte Register des **Diadema IDRO**. Bei anderen Modellen weichen die Adressen ab – mit dem Zuordnungs-Assistenten anpassen.

| Element | Ort | Adresse | Umrechnung | Status |
|---|---|---|---|---|
| Ofenstatus | RAM | `0x21` | 0 Off, 1 Start, 2 Pellet laden, 3 Zündung, 4 Working, 5 Brazier, 6 Final cleaning, 7 Standby, 8–10 Alarm | bestätigt |
| Wassertemperatur | RAM | `0x01` | ÷ 2 °C | bestätigt |
| Abgastemperatur | RAM | `0x5A` | °C | bestätigt |
| Lüfter-RPM | RAM | `0x37` | × 10 + 240 | bestätigt |
| H2O-Soll (= PG12) | EEPROM | `0x0C` | °C | bestätigt |
| Leistungsstufe | EEPROM | `0x85` | 1–5 | bestätigt |
| Uhr Tag/Std/Min | EEPROM | `0xF8`/`0xF9`/`0xFA` | 1–7 / BCD / BCD | bestätigt |

**Protokoll:** 1200 Baud 8N2, Lesen `0x00` (RAM) / `0x20` (EEPROM), Schreiben `0x80` (RAM) / `0xA0` (EEPROM), Prüfsumme = (Ort + Adresse + Wert) & 0xFF.

**Modulation:** `0x21` = 4 für *Working* UND *Modulation*. Erkennung über **Wasser ≥ Soll UND Leistungsstufe ≥ 2** (bei Stufe 1 läuft der Ofen schon auf Minimum → bleibt „Working").

---

## 🇬🇧 English

Confirmed registers of the **Diadema IDRO**. Addresses differ on other models – adapt them with the mapping assistant.

| Item | Location | Address | Conversion | Status |
|---|---|---|---|---|
| Stove status | RAM | `0x21` | 0 Off, 1 Start, 2 Pellet load, 3 Ignition, 4 Working, 5 Brazier, 6 Final cleaning, 7 Standby, 8–10 Alarm | confirmed |
| Water temperature | RAM | `0x01` | ÷ 2 °C | confirmed |
| Fumes temperature | RAM | `0x5A` | °C | confirmed |
| Fan RPM | RAM | `0x37` | × 10 + 240 | confirmed |
| H2O setpoint (= PG12) | EEPROM | `0x0C` | °C | confirmed |
| Power level | EEPROM | `0x85` | 1–5 | confirmed |
| Clock day/hour/min | EEPROM | `0xF8`/`0xF9`/`0xFA` | 1–7 / BCD / BCD | confirmed |

**Protocol:** 1200 baud 8N2, read `0x00` (RAM) / `0x20` (EEPROM), write `0x80` (RAM) / `0xA0` (EEPROM), checksum = (location + address + value) & 0xFF.

**Modulation:** `0x21` = 4 for both *Working* AND *Modulation*. Detected via **water ≥ setpoint AND power level ≥ 2** (at level 1 the stove is already at minimum → stays "Working").

See also [OpenXtraflame](https://github.com/Isno-Open/OpenXtraflame/blob/main/docs/REGISTRES.md).

👉 **Vollständige Hex-Tabelle mit Formeln und allen Technikerparametern: [Hex-Adress-Tabelle · Hex table](Hex-Address-Translation)**
