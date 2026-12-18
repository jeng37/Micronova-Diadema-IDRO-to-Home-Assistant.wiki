# 🔧 Technikermenü · Technician menu

[![Technikermenü – Kopf, A0/UART, Status & Schreibvoraussetzungen](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)

## 🇩🇪 Deutsch

Das **🔧 TECHNIKERMENÜ** im Web-UI bildet die komplette Menüstruktur aus dem Extraflame-Technikerhandbuch (Code **A0**) ab: PG, PF, PI, PC, PE, PA sowie die IDRO-Menüs PH und PP.

**Lesen**
- Jedes RAM/EEPROM-Byte live, voller 512-Register-Scan, EEPROM-Refresh (~30 s) – auch im Betrieb.
- RAM- und EEPROM-Scan **getrennt** auslösbar, Ergebnis im Copy/Paste-Popup.

[![Menüparameter – bestätigte Parameter, VERÄNDERT/ORIGINAL](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-2-parameter.png)](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-2-parameter.png)

**Schreiben (nur EEPROM, mit Absicherungen)**
- Schreibfreigabe-Schalter am ESP (nach 10 min automatisch AUS), EEPROM-Backup Pflicht.
- Wertebereich pro Parameter, Tipp-Bestätigung für Werk-/Verbrennungsparameter.
- „Erwarteter Alt-Wert"-Prüfung, **Rücklese-Verifikation** nach jedem Write, Journal mit Undo.
- RAM-Writes gesperrt; serieller Port gesperrt, damit der ESP seinen Bus nie kappt.

**Zuordnungs-Assistent:** Einen Wert am Display ändern → Rescan → die geänderte EEPROM-Adresse erscheint → zuordnen.

**Backups:** ORIGINAL (einmalig, schreibgeschützt) + AKTUELL (automatisch), Verlauf, „Alles auf Original zurückspielen".

[![Backups, Ofen-Dump & Firmware, Registerscan](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-3-scan.png)](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-3-scan.png)

---

## 🇬🇧 English

The **🔧 TECHNICIAN MENU** in the web UI mirrors the full menu structure from the Extraflame technician manual (code **A0**): PG, PF, PI, PC, PE, PA plus the IDRO-only menus PH and PP.

**Read**
- Any RAM/EEPROM byte live, full 512-register scan, EEPROM refresh (~30 s) – also while running.
- RAM and EEPROM scan can be triggered **separately**, result in a copy/paste pop-up.

**Write (EEPROM only, with safeguards)**
- Write-enable switch on the ESP (auto-off after 10 min), EEPROM backup required.
- Value range per parameter, typed confirmation for factory/combustion parameters.
- "Expected old value" check, **read-back verification** after every write, journal with undo.
- RAM writes blocked; serial port blocked so the ESP can never cut its own bus.

**Mapping assistant:** change one value on the display → rescan → the changed EEPROM address appears → assign it.

**Backups:** ORIGINAL (once, read-only) + AKTUELL (automatic), history, "restore everything to original".
