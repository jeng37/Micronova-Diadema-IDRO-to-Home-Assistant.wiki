# ⚙️ Installation

**Verzeichnis-Aufbau · Directory layout** — in `/config/esphome/` bleiben nur die zwei Geräte-YAMLs im Root, alles andere liegt in `packages/`:

```
/config/esphome/
├── micronova-esp32.yaml        (Ofen) · js_include: packages/scanner-popup-v8-techniker.js
├── ladepumpe.yaml              (ESP8266, LDR-Pumpenerkennung)
├── secrets.yaml
├── components/                 (micronova, micronova_uart2)
└── packages/
    ├── micronova.yaml · wochenplan.yaml · techniker.yaml · techniker_sysinfo.h · system-logging.yaml
    └── scanner-popup-v8-techniker.js · ladepumpe-status*.js

/config/packages/               ← Home-Assistant-Packages (NICHT esphome!)
└── micronova_backup_ha.yaml · puffer_pumpe_helper.yaml
```

## 🇩🇪 Deutsch

**ESPHome (ESP32 + ESP8266-LDR)**
1. Inhalt von `esphome-v14/` nach `/config/esphome/` kopieren (Aufbau wie oben, inkl. `components/` und `packages/`).
2. `secrets.yaml` aus `esphome-v14/secrets.yaml.example` erstellen und ausfüllen (WLAN, OTA, MQTT …).
3. In ESPHome kompilieren/flashen: `micronova-esp32.yaml` (Ofen) **und** `ladepumpe.yaml` (ESP8266, LDR-Pumpenerkennung).

**THR316D (Tasmota)**
4. Befehle aus `puffer-thr316d/tasmota_console_setup.txt` in die Tasmota-Konsole.

**Home Assistant**
5. Dashboard `homeassistant/dashboards/heizungs-steuerung.yaml` übernehmen, Helfer `homeassistant/puffer_pumpe_helper.yaml` nach `/config/packages/` legen.

**Buderus (optional):** separat die Firmware [dewenni/ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271) einrichten.

### 💾 EEPROM-Backups in Home Assistant

`micronova_backup_ha.yaml` ist ein **HA-Package** (`shell_command` + `command_line`), **kein** ESPHome-Package. Es sichert das Ofen-EEPROM nach `/config/esphome/micronova_backup/` und spielt es dem ESP beim Booten wieder ein.

1. `homeassistant/packages/micronova_backup_ha.yaml` nach **`/config/packages/`** kopieren (HA-Package-Ordner — **nicht** `/config/esphome/`, sonst findet HA es nicht). Mit `homeassistant: packages: !include_dir_named packages` lädt es automatisch; sonst `micronova_backup: !include packages/micronova_backup_ha.yaml` ergänzen. **HA neu starten.**
   - Kontrolle: *Entwicklerwerkzeuge → Aktionen* → `shell_command.micronova_backup_speichern` muss erscheinen.
2. **Einstellungen → Geräte & Dienste → ESPHome → (dein Micronova-ESP32) → Konfigurieren** → „**Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen**" aktivieren.
3. Web-UI → **🔧 TECHNIKERMENÜ** → **🔄 Werte aktualisieren**, dann **„AKTUELL jetzt in HA sichern"**. Dabei entsteht der Ordner `/config/esphome/micronova_backup/` — er kommt beim **ersten Backup**, nicht beim Neustart. `AKTUELL` sichert danach nach jeder Änderung automatisch (plus Verlauf).
4. Einmalig **ORIGINAL**: **„ORIGINAL-Backup erstellen"**. Hat der ESP schon eins (Meldung *„ORIGINAL existiert bereits"*), stattdessen **„Original-Datei herunterladen"**, in eine 512-Zeichen-`Diadema_ORIGINAL_EEPROM.hex` wandeln, nach `/config/esphome/micronova_backup/` legen und `chmod 444`. Bei einem kompletten Neu-Flash stellt der ESP das Original daraus wieder her.

---

## 🇬🇧 English

**ESPHome (ESP32 + ESP8266 LDR)**
1. Copy `esphome-v14/` into `/config/esphome/` (layout as above, incl. `components/` and `packages/`).
2. Create `secrets.yaml` from `esphome-v14/secrets.yaml.example` and fill it in (Wi-Fi, OTA, MQTT …).
3. Compile/flash in ESPHome: `micronova-esp32.yaml` (stove) **and** `ladepumpe.yaml` (ESP8266, LDR pump detection).

**THR316D (Tasmota)**
4. Paste the commands from `puffer-thr316d/tasmota_console_setup.txt` into the Tasmota console.

**Home Assistant**
5. Import the dashboard `homeassistant/dashboards/heizungs-steuerung.yaml`; put the helpers `homeassistant/puffer_pumpe_helper.yaml` into `/config/packages/`.

**Buderus (optional):** set up [dewenni/ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271) separately.

### 💾 EEPROM backups in Home Assistant

`micronova_backup_ha.yaml` is a **Home Assistant package** (`shell_command` + `command_line`), **not** an ESPHome package. It stores the stove EEPROM to `/config/esphome/micronova_backup/` and feeds it back to the ESP on boot.

1. Copy `homeassistant/packages/micronova_backup_ha.yaml` to **`/config/packages/`** (the HA packages folder — **not** `/config/esphome/`, or HA will not find it). With `homeassistant: packages: !include_dir_named packages` it loads automatically; otherwise add `micronova_backup: !include packages/micronova_backup_ha.yaml`. **Restart HA.**
   - Check: *Developer Tools → Actions* → `shell_command.micronova_backup_speichern` must appear.
2. **Settings → Devices & Services → ESPHome → (your Micronova ESP32) → Configure** → enable **“Allow the device to perform Home Assistant actions”**.
3. Web UI → **🔧 TECHNIKERMENÜ** → **🔄 refresh values**, then **“AKTUELL jetzt in HA sichern”** (save current to HA). This creates `/config/esphome/micronova_backup/` — the folder appears on the **first backup**, not on restart. `AKTUELL` then saves automatically after every change (plus history).
4. One-time **ORIGINAL**: click **“ORIGINAL-Backup erstellen”**. If the ESP already holds one (message *“ORIGINAL exists”*), click **“Original-Datei herunterladen”** instead, convert it to a 512-char `Diadema_ORIGINAL_EEPROM.hex`, place it in `/config/esphome/micronova_backup/` and `chmod 444` it. On a full re-flash the ESP restores the original from this file.
