# 🗺️ Register-Map (Diadema IDRO)

[🇬🇧 English](Register-Map) · 🇩🇪 **Deutsch**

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

See also [OpenXtraflame](https://github.com/Isno-Open/OpenXtraflame/blob/main/docs/REGISTRES.md).

## ⚙️ Modulation & H-OFF

**Handbuch:** Nähert sich die Wassertemperatur dem Sollwert, beginnt der Kessel zu **modulieren** und erreicht automatisch die **minimale Leistungsstufe**. Überschreitet die Temperatur den Sollwert, schaltet er automatisch ab und meldet **H-OFF**; er schaltet automatisch wieder ein, sobald die Temperatur unter den Sollwert sinkt.

**Erkennung im Projekt:**

| Bedingung | Anzeige |
|---|---|
| `RAM 0x21 = 4` + Wasser **>** Soll + Leistungsstufe (`0x85`) ≥ 2 | **MODULATION** |
| `RAM 0x21 = 4` + Stufe 1 (Minimum) | **Working** |
| `RAM 0x21 = 7` | **H-OFF / Standby** |

`0x21 = 4` gilt für *Working* **und** *Modulation* (kein eigener Wert). Moduliert wird erst bei Wasser **echt über** Soll — bei Wasser = Soll bleibt „Working" (belegt 19.12.: Soll 65 / Wasser 65,0 → Working, 65,5 → Modulation). Auf Stufe 1 kann der Ofen nicht weiter modulieren → „Working". **H-OFF** kommt erst bei **Soll + Delta T OFF** (wahrscheinlich PG14 / EEPROM `0x0E`) – deshalb bei Wasser 66 / Soll 65 noch MODULATION statt H-OFF.

👉 **Vollständige Hex-Tabelle mit Formeln und allen Technikerparametern: [Hex-Adress-Tabelle · Hex table](Hex-Address-Translation)**
