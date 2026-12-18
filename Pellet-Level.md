# 📏 Pellet-Füllstand · Pellet level (VL53L0X Laser)

## 🇩🇪 Deutsch

Der Pellet-Füllstand wird mit einem **VL53L0X-Laser** gemessen (Time-of-Flight). Der Sensor hängt an einem Neodym-Magneten unter den Gitterstäben mit freier Sicht nach unten.

- **long_range-Modus** (signal_rate_limit 0.1, timing_budget 200 ms) für die volle Tiefe des ~65 cm tiefen Behälters.
- Kalibrierkurve (Abstand → %), 3er-Median-Bursts, automatischer Rescan / Hot-Plug-Recovery.
- Leer = 0 %, voll = 100 %.

> Tipp: Der VL53L0X misst zuverlässiger als Ultraschall im staubigen Pelletbehälter. Freie Sicht ist wichtig.

---

## 🇬🇧 English

The pellet level is measured with a **VL53L0X laser** (time-of-flight). The sensor hangs on a neodymium magnet under the grate bars with a clear view downwards.

- **long_range mode** (signal_rate_limit 0.1, timing_budget 200 ms) to reach the full depth of the ~65 cm deep hopper.
- Calibration curve (distance → %), 3-sample median bursts, automatic rescan / hot-plug recovery.
- Empty = 0 %, full = 100 %.

> Tip: the VL53L0X reads more reliably than ultrasound in the dusty hopper. A clear line of sight matters.
