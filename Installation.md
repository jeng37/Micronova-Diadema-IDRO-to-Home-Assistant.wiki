# ⚙️ Installation

## 🇩🇪 Deutsch

**ESPHome (ESP32 + ESP8266-LDR)**
1. Inhalt von `esphome-v14/` nach `/config/esphome/` kopieren (inkl. `components/` und `packages/`).
2. `secrets.yaml` aus `esphome-v14/secrets.yaml.example` erstellen und ausfüllen (WLAN, OTA, MQTT …).
3. In ESPHome kompilieren/flashen: `micronova-esp32.yaml` (Ofen) **und** `ladepumpe.yaml` (ESP8266, LDR-Pumpenerkennung).

**THR316D (Tasmota)**
4. Befehle aus `puffer-thr316d/tasmota_console_setup.txt` in die Tasmota-Konsole.

**Home Assistant**
5. `homeassistant/micronova_backup.yaml` + `homeassistant/puffer_pumpe_helper.yaml` einbinden (packages/configuration.yaml), HA neu starten, in der ESPHome-Integration „Home-Assistant-Aktionen erlauben" aktivieren.
6. Dashboard: `homeassistant/dashboards/heizungs-steuerung.yaml` übernehmen.
7. Web-UI öffnen → 🔧 TECHNIKERMENÜ → **Werte aktualisieren** → einmalig **ORIGINAL-Backup** erstellen.

**Buderus (optional):** separat die Firmware [dewenni/ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271) einrichten.

---

## 🇬🇧 English

**ESPHome (ESP32 + ESP8266 LDR)**
1. Copy the contents of `esphome-v14/` to `/config/esphome/` (incl. `components/` and `packages/`).
2. Create `secrets.yaml` from `esphome-v14/secrets.yaml.example` and fill it in (Wi-Fi, OTA, MQTT …).
3. Compile/flash in ESPHome: `micronova-esp32.yaml` (stove) **and** `ladepumpe.yaml` (ESP8266, LDR pump detection).

**THR316D (Tasmota)**
4. Paste the commands from `puffer-thr316d/tasmota_console_setup.txt` into the Tasmota console.

**Home Assistant**
5. Include `homeassistant/micronova_backup.yaml` + `homeassistant/puffer_pumpe_helper.yaml` (packages/configuration.yaml), restart HA, enable "Allow Home Assistant actions" in the ESPHome integration.
6. Dashboard: import `homeassistant/dashboards/heizungs-steuerung.yaml`.
7. Open the web UI → 🔧 TECHNICIAN MENU → **refresh values** → create the one-time **ORIGINAL backup**.

**Buderus (optional):** set up [dewenni/ESP_Buderus_KM271](https://github.com/dewenni/ESP_Buderus_KM271) separately.
