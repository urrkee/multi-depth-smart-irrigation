# Multi-Depth Smart Irrigation

**English** | [Srpski](README.sr.md)

A prototype that measures soil moisture at three depths and automatically switches a pump or valve on and off through a relay. The measurements and the controls can be viewed on a dashboard.

> Status: early stage, under active development. The firmware framework and the dashboard stack are not yet decided.

---

## Table of contents

1. [Architecture](#1-architecture)
2. [Hardware and lab setup](#2-hardware-and-lab-setup)
3. [Control logic](#3-control-logic)
4. [Repository structure](#4-repository-structure)
5. [Team](#5-team)
6. [Contributing](#6-contributing)

---

## 1. Architecture

```
 [3x soil moisture sensors]   [DHT22 (optional)]
             \                      /
              \                    /
               +----> ESP32 <-----+
                        |
          +-------------+--------------+
          |                            |
   Relay module                   Wi-Fi / MQTT
          |                            |
   Pump / solenoid valve       MQTT broker (Mosquitto)
   (separate power supply)             |
                              Backend + dashboard
```

| Layer | Component |
|---|---|
| **Sensors** | 3 capacitive soil moisture sensors (shallow, middle, deep). Optional: a DHT22 for air temperature and humidity. |
| **Controller** | An ESP32 reads the sensors, runs the control logic and sends data over Wi-Fi. |
| **Actuator** | A relay module drives a small 5–12 V pump or a solenoid valve. The pump has its own power supply, separate from the ESP32. |
| **Communication** | MQTT, through a Mosquitto broker. |
| **Backend and dashboard** | *To be decided.* It should show charts for each depth, the pump status, and a manual on/off switch. |

### Candidate tech stack (not decided yet)

| Option | Components | Notes |
|---|---|---|
| A | Node-RED + InfluxDB + Grafana | Flexible and modular. Each part does one job. |
| B | ThingsBoard (Community Edition) | An all-in-one IoT platform with built-in dashboards and device management. |

All the candidates are free and open source.

---

## 2. Hardware and lab setup

### Sensor placement

| Layer | Lab (pot or tube, ~30 cm) | Field (approx.) |
|---|---|---|
| Shallow | ~5 cm | ~10 cm |
| Middle (root zone) | ~15 cm | ~30 cm |
| Deep | ~25 cm | ~60 cm |

### Wiring notes

- Connect the sensors to **ADC1 pins (GPIO 32–39)**. **ADC2 does not work while Wi-Fi is on.**
- Use a **relay with an optocoupler**.
- If you drive a solenoid valve, add a **flyback diode**.
- Optional: a **flow sensor (YF-S201)** to measure how much water is used.

---

## 3. Control logic

This is the core of the project.

### Calibration
For each sensor, record the raw reading in **dry soil** and in **fully soaked soil**. Then convert the raw values to **percentages** (0–100%).

### Switching rules

| Event | Condition |
|---|---|
| **Pump ON** | The middle layer (root zone) drops below the **lower threshold**, e.g. **35%** |
| **Pump OFF** | The middle layer reaches the **upper threshold**, e.g. **60%**, **or** the **deep layer starts rising** |

- A rising deep layer means water is passing below the roots and being wasted.
- The **hysteresis** between the two thresholds stops the pump from rapidly switching on and off.

### Pulsed irrigation
Water is given in pulses, e.g. **20–30 s of water, then a 2–3 min pause**. Water soaks into soil slowly. Without pauses, the sensors react too late and the soil gets overwatered.

### Safety
- A **maximum irrigation duration** per cycle.
- **Sensor failure mode:** if a reading is invalid (0 or the maximum value), **the pump turns off**.

### Shallow layer
The shallow sensor gives an **early warning**. It also lets us **compare** this system against one that uses only a single sensor.

---

## 4. Repository structure

```
firmware/   ESP32 code (sensors, calibration, control logic)
backend/    MQTT broker, data storage and dashboard configuration
hardware/   Wiring diagrams, pinout, photos of the lab setup
docs/       Calibration data, measurements, reports
```

> The folders are created as work on each part begins.

---

## 5. Team

| Name | GitHub | Role |
|---|---|---|
| | | |
| | | |
| | | |
| | | |

---

## 6. Contributing

- Don't commit directly to `main`. Create a branch for each feature (e.g. `feature/sensor-calibration`) and open a **pull request**.
- At least one other team member reviews the pull request before it is merged.
- Track tasks in **GitHub Issues** and on the project board.
