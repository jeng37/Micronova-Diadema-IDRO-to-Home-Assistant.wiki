# 📏 Pellet-Füllstand · Pellet level (VL53L0X Laser)

## 🇩🇪 Deutsch

Der Pellet-Füllstand wird mit einem **VL53L0X-Laser** gemessen (Time-of-Flight). Der Sensor hängt an einem Neodym-Magneten unter den Gitterstäben mit freier Sicht nach unten.

### 🔌 Schaltung · Verkabelung

![VL53L0X Schaltbild](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/vl53l0x-wiring.png)

Eigener I²C-Bus für den Laser (die Micronova-UART-Pins GPIO22/GPIO26 bleiben frei):

| VL53L0X | ESP32 (Wemos D1 mini 32) |
|---|---|
| VIN / VCC | 3V3 |
| GND | GND |
| SDA | **GPIO19** |
| SCL | **GPIO23** |
| XSHUT | frei |
| INT | frei |

- **I²C:** eigener Bus `laser_i2c`, **50 kHz**, Sensor-Adresse **0x29**.
- **long_range-Modus** (signal_rate_limit 0.1, timing_budget 200 ms) für die volle Tiefe des ~65 cm tiefen Behälters.
- 3er-Median-Bursts, automatischer Rescan / Hot-Plug-Recovery.

### 📐 Kalibrierkurve (Abstand → Füllstand)

Kalibriert am realen Behälter (15.12.2026), zwischen den Stützpunkten linear interpoliert:

| Abstand Laser → Pellets | Füllstand |
|---|---|
| ≥ 61,5 cm | 0 % (leer, real gemessen) |
| 41,75 cm | 25 % |
| 22,0 cm | 50 % |
| 10,0 cm | 90 % |
| ≤ 4,3 cm | 100 % (Sättigung – Überfüllung nicht messbar) |

> Tipp: Der VL53L0X misst zuverlässiger als Ultraschall im staubigen Pelletbehälter. Freie Sicht ist wichtig.

---

## 🇬🇧 English

The pellet level is measured with a **VL53L0X laser** (time-of-flight). The sensor hangs on a neodymium magnet under the grate bars with a clear view downwards.

### 🔌 Wiring

![VL53L0X schematic](https://raw.githubusercontent.com/wiki/jeng37/Micronova-Diadema-IDRO-to-Home-Assistant/img/vl53l0x-wiring.png)

A dedicated I²C bus for the laser (the Micronova UART pins GPIO22/GPIO26 stay free):

| VL53L0X | ESP32 (Wemos D1 mini 32) |
|---|---|
| VIN / VCC | 3V3 |
| GND | GND |
| SDA | **GPIO19** |
| SCL | **GPIO23** |
| XSHUT | free |
| INT | free |

- **I²C:** dedicated bus `laser_i2c`, **50 kHz**, sensor address **0x29**.
- **long_range mode** (signal_rate_limit 0.1, timing_budget 200 ms) to reach the full depth of the ~65 cm deep hopper.
- 3-sample median bursts, automatic rescan / hot-plug recovery.

### 📐 Calibration curve (distance → level)

Calibrated on the real hopper (15 Dec 2026), linearly interpolated between the points:

| Distance laser → pellets | Level |
|---|---|
| ≥ 61.5 cm | 0 % (empty, measured) |
| 41.75 cm | 25 % |
| 22.0 cm | 50 % |
| 10.0 cm | 90 % |
| ≤ 4.3 cm | 100 % (saturation – overfill not measurable) |

> Tip: the VL53L0X reads more reliably than ultrasound in the dusty hopper. A clear line of sight matters.
