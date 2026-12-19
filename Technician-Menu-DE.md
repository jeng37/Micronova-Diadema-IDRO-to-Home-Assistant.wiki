# 🔧 Technikermenü · Technician menu

[🇬🇧 English](Technician-Menu) · 🇩🇪 **Deutsch**

[![Technikermenü – Kopf, A0/UART, Status & Schreibvoraussetzungen](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)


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
