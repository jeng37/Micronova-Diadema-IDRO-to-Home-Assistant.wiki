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

See also [OpenXtraflame](https://github.com/Isno-Open/OpenXtraflame/blob/main/docs/REGISTRES.md).

---

## ⚙️ Modulation & H-OFF

### 🇩🇪 Deutsch

**Handbuch:** Nähert sich die Wassertemperatur dem Sollwert, beginnt der Kessel zu **modulieren** und erreicht automatisch die **minimale Leistungsstufe**. Überschreitet die Temperatur den Sollwert, schaltet er automatisch ab und meldet **H-OFF**; er schaltet automatisch wieder ein, sobald die Temperatur unter den Sollwert sinkt.

**Erkennung im Projekt:**

| Bedingung | Anzeige |
|---|---|
| `RAM 0x21 = 4` + Wasser ≥ Soll + Leistungsstufe (`0x85`) ≥ 2 | **MODULATION** |
| `RAM 0x21 = 4` + Stufe 1 (Minimum) | **Working** |
| `RAM 0x21 = 7` | **H-OFF / Standby** |

`0x21 = 4` gilt für *Working* **und** *Modulation* (kein eigener Wert). Auf Stufe 1 kann der Ofen nicht weiter modulieren → Anzeige wieder „Working". **H-OFF** kommt erst bei **Soll + Delta T OFF** (wahrscheinlich PG14 / EEPROM `0x0E`) – deshalb bei Wasser 66 / Soll 65 noch MODULATION statt H-OFF.

### 🇬🇧 English

**Manual:** As the water temperature approaches the setpoint, the boiler starts to **modulate** and automatically reaches the **minimum power level**. When the temperature exceeds the setpoint it switches off automatically and reports **H-OFF**; it switches back on automatically once the temperature drops below the setpoint.

**Detection in this project:**

| Condition | Display |
|---|---|
| `RAM 0x21 = 4` + water ≥ setpoint + power level (`0x85`) ≥ 2 | **MODULATION** |
| `RAM 0x21 = 4` + level 1 (minimum) | **Working** |
| `RAM 0x21 = 7` | **H-OFF / Standby** |

`0x21 = 4` means both *Working* **and** *Modulation* (no separate value). At level 1 the stove cannot modulate further → display shows "Working" again. **H-OFF** only triggers at **setpoint + Delta T OFF** (likely PG14 / EEPROM `0x0E`) – that is why water 66 / setpoint 65 still showed MODULATION, not H-OFF yet.

👉 **Vollständige Hex-Tabelle mit Formeln und allen Technikerparametern: [Hex-Adress-Tabelle · Hex table](Hex-Address-Translation)**
