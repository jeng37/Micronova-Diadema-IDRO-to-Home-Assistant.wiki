# 🔧 Technikermenü · Technician menu

🇬🇧 **English** · [🇩🇪 Deutsch](Technician-Menu-DE)

[![Technikermenü – Kopf, A0/UART, Status & Schreibvoraussetzungen](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/techniker-1-kopf.png)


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
