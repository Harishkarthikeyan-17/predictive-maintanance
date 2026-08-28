# CONVEYOR Predictive Maintenance Platform — Project Log

Final year project. Software-first build, hardware to follow. Electronics sector deliberately weighted as the dominant monitoring domain.

---

## 1. Core Innovation Angle (for report)

Existing CBM systems assume abundant labelled failure data and $50k+ of hardware per machine. Neither is realistic for most machine shops. This platform is physics-informed and retrofit-friendly, built to work without either.

Key differentiators:
1. **No-failure-data problem solved via physics-informed anomaly detection** — train on healthy-only data, use calculated bearing fault frequencies (BPFO/BPFI/BSF/FTF) to tell the model *where* to look, instead of needing labelled failure examples.
2. **Low-cost, retrofit-friendly sensing** — MEMS sensors + ESP32/Pi instead of $2,000/point industrial hardware, works without needing the CONVEYOR controller to expose a network interface.
3. **Explainability layer (SHAP)** — technician gets a reason, not just a confidence score.
4. **Cross-domain fusion with auto-routing** — one system spanning mechanical/electrical/electronics instead of three siloed vendor tools, routes to the correct team automatically.
5. **Electronics-dominant scoping** — deliberate design choice, reflects ECE background and that controller/drive-level failures are the least monitored in small-shop CONVEYOR maintenance today.

---

## 2. Domain Weighting (deliberate design decision)

```python
overall_risk = (0.5 * electronics_score) + (0.3 * mechanical_score) + (0.2 * electrical_score)
```

- Electronics gets the richest feature set (most raw fields → most derived features)
- Electronics gets the tightest anomaly threshold (fires on smaller deviations)
- Electronics wins every ambiguous/tie routing case (e.g. following-error: mechanical OR electronics)
- Electronics gets a more detailed Groq prompt for the technician note; mechanical/electrical get shorter templated notes

State this explicitly in the report as intentional scope, not an accident.

---

## 3. Final Prototype Component List

### Mechanical
- MPU6050 — vibration (I2C)
- IR sensor — position/encoder proxy

### Electrical
- ACS712 20A (JK809 breakout) — current/MCSA
- ADS1115 (16-bit I2C ADC) — needed since ESP32's onboard ADC is noisy/non-linear at low range

### Electronics
- DHT11 — cabinet/ambient temperature + humidity
- ESP32 self-diagnostics (software only) — free heap, WiFi RSSI, uptime, reset reason, loop jitter, reconnect count
- PLC-proxy (software only) — loop timing, error counter
- Comms-bus health (software only) — MQTT retry/disconnect counters

### Actuator (thing being monitored)
- Small servo motor — "spindle" stand-in. Note: moves-to-position rather than continuously spinning, so vibration/current show up as event bursts, not a constant baseline — healthy-data collection should be repeated sweep cycles, not one continuous run.

### Controller
- ESP32 (WROOM-32)

### Set aside — owned but not used in this build
- LM2576 (buck converter) — only needed if powering multiple parts off one 12V source
- MQ2 (gas sensor) — no gas-related failure mode in CONVEYOR monitoring
- PIR sensor — human motion detection, not machine condition

### Parked for "original model" phase (needs real industrial access)
- True acoustic emission sensor + high-speed DAQ
- Inline ISO 4406 oil particle counting
- Modbus-RTU VFD + MAX485 (real drive telemetry — swap in if driving an actual VFD-controlled motor later)
- True PLC native scan-cycle/diagnostic tags (real PLC access)
- True servo IGBT temp / following-error / torque telemetry over fieldbus
- Absolute encoder (EnDat/BiSS-C) diagnostic bits
- Embedded winding temperature
- Megohmmeter insulation resistance testing
- Real E-stop/safety circuit monitoring (needs safety sign-off, never DIY)

---

## 4. Wiring Plan (breadboard, ESP32)

**I2C bus (shared — MPU6050 + ADS1115, different addresses, no conflict)**
- SCL → GPIO22, SDA → GPIO21

**MPU6050**: VCC→3.3V, GND→GND
**ADS1115**: VCC→3.3V, GND→GND
**ACS712**: VCC→5V, GND→GND, OUT→ADS1115 A0
**DHT11**: VCC→3.3V, GND→GND, DATA→GPIO4 (10kΩ pull-up to 3.3V if not onboard)
**IR sensor**: VCC→3.3V, GND→GND, OUT→GPIO5
**Servo**: Signal→GPIO18, VCC→5V (separate supply if it jitters the ESP32), GND→GND

---

## 5. Software Architecture

```
pdm-platform/
├── simulator/       # synthetic sensor data generator (DONE)
│   └── generate_data.py
├── ingestion/        # MQTT subscriber → SQLite (DONE)
│   └── subscriber.py
├── processing/        # feature extraction (DONE)
│   ├── bearing_math.py     # BPFO/BPFI/BSF/FTF calculator
│   └── features.py         # raw readings → feature vectors
├── ai/            # anomaly detection, SHAP (NEXT)
├── routing/         # rule engine, domain routing (TODO)
├── notify/         # Groq technician-note calls, alert delivery (TODO)
├── storage/         # SQLite database
│   └── pdm.db
└── config/         # thresholds, bearing specs, settings
    ├── settings.json
    ├── bearing_specs.json
    ├── mechanical_thresholds.json
    ├── electrical_thresholds.json
    └── electronics_thresholds.json
```

**Data flow**: ESP32/simulator → MQTT (Mosquitto, topics `pdm/mechanical`, `pdm/electrical`, `pdm/electronics`) → subscriber logs raw JSON to SQLite → features.py pulls recent windows and computes summary stats per domain → (next) three separate anomaly models, one per domain, each trained on healthy-only data → SHAP explains flagged features → rule engine routes to department → Groq generates plain-language note → structured alert delivered (Telegram/email, tiered by severity) + logged to work-order table.

**Key design decision**: three separate domain models (not one shared model) — keeps electronics' signal from being diluted by mechanical's naturally noisier vibration data, and lets each domain have its own independently-tuned anomaly threshold.

---

## 6. Environment Setup Notes (Windows-specific gotchas hit so far)

- `python` command not recognized → use `py` instead (Python launcher registered, not `python` on PATH)
- Running a script: `py path\to\script.py` — NOT `py -m path\to\script.py` (`-m` is for installed modules, not file paths)
- Mosquitto installs as a Windows service automatically — don't need to run `mosquitto -v` manually unless debugging; check with `Get-Service -Name mosquitto`
- If running Mosquitto manually for logs: `cd "C:\Program Files\mosquitto"` then `.\mosquitto.exe -v` (not on PATH by default)
- Virtual env activation doesn't persist across terminal windows — re-run `.\venv\Scripts\Activate.ps1` in every new window (or skip venv entirely if installing globally, as has been happening so far)

**To verify DB has real data:**
```powershell
py -c "import sqlite3; conn = sqlite3.connect('storage/pdm.db'); print(conn.execute('SELECT COUNT(*) FROM readings').fetchone()); print(conn.execute('SELECT * FROM readings LIMIT 5').fetchall())"
```

**To run the full pipeline (3 windows needed):**
1. Mosquitto (auto-running as service, or `mosquitto.exe -v` manually)
2. `py ingestion\subscriber.py`
3. `py simulator\generate_data.py`

---

## 7. Code Written So Far

### `processing/bearing_math.py`
Calculates BPFO/BPFI/BSF/FTF from bearing geometry (`config/bearing_specs.json`) + shaft RPM. Standalone module, imported by both simulator and real feature extraction so the formula exists in exactly one place. Run standalone: `py processing\bearing_math.py`.

### `processing/features.py`
Pulls last N raw readings per domain from SQLite, reduces to summary stats (mean/max/std for mechanical & electrical; richer stat set for electronics — this is where the electronics-dominant weighting shows up structurally, more raw fields in → more features out). Run standalone: `py processing\features.py`.

*(Full code for both files, plus `simulator/generate_data.py` and `ingestion/subscriber.py`, is in the chat history — copy from there into these files if rebuilding from scratch.)*

---

## 8. Datasets

**For validating the AI code itself** (not your rig): CWRU Bearing Dataset, NASA IMS Bearing Dataset, PHM Society 2010 Data Challenge, MIMII Dataset (acoustic).

**For the actual deployed model**: your own rig's healthy-operation logs (SQLite, built as the simulator/subscriber run against real sensors) — no public dataset shares your exact bearing/motor/mounting/sensor noise floor. Later, deliberately faulted-bearing runs become your first real fault examples.

---

## 9. Next Steps (in order)

1. Confirm `processing/bearing_math.py` and `processing/features.py` run clean against real accumulated data
2. Build `ai/` — Isolation Forest (or autoencoder) per domain, trained on healthy-only feature vectors
3. Build `routing/` — rule engine mapping flagged features → department, with electronics-favoring tie-breaks
4. Build `notify/` — Groq API calls for technician notes (two-tier: detailed for electronics, templated for others) + Telegram/email delivery
5. Move to hardware — wire the real sensors per the wiring plan above, swap simulator output for real ESP32 firmware publishing to the same MQTT topics/schema (no downstream rewrites needed)
6. make projectlog.md and also .env
7.your AI decision-making is 100% your own code; the LLM is just the last-mile communication step.
Why Groq specifically: it's fast and has a genuinely usable free tier, so you're not paying per alert during development, and it speaks the same request format as OpenAI's API, which is the most widely documented format, so you're not learning something obscure


#TELEGRAM CONFIGURATION:-
{
  "ok": true,
  "result": [
    {
      "update_id": 651421997,
      "message": {
        "message_id": 3,
        "from": {
          "id": 5565029119,
          "is_bot": false,
          "first_name": "Harish",
          "last_name": "Karthikeyan",
          "username": "HarishkarthikeyanM",
          "language_code": "en"
        },
        "chat": {
          "id": 5565029119,
          "first_name": "Harish",
          "last_name": "Karthikeyan",
          "username": "HarishkarthikeyanM",
          "type": "private"
        },
        "date": 1784139456,
        "text": "Hi"
      }
    }
  ]
}