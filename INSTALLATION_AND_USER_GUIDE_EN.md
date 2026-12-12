# Daikin Altherma HT (EKHBRD + EERQ) – Adaptive Heating Curve & Diagnostics for Home Assistant

## 1. Prerequisites
1. **Home Assistant** (version 2024.x or newer recommended, supporting Sections-based dashboards).
2. **Dual ESPAltherma Setup:** Two ESP32 modules running ESPAltherma—one connected to the indoor hydrobox (**EKHBRD**) and the other to the outdoor unit (**EERQ**), publishing sensor data to Home Assistant via MQTT.
3. **HACS (Home Assistant Community Store)** with **`Plotly Graph Card`** (`dbuezas/lovelace-plotly-graph-card`) installed.
4. A file editor add-on in Home Assistant (such as **File Editor** or **Studio Code Server**).

---

## 2. Step-by-Step Installation Guide

### Step 1: Enable Packages in Home Assistant
1. Open `/config/configuration.yaml` and ensure the `homeassistant:` section contains the following entry:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. If you do not already have a `/config/packages/` folder, create it in your main configuration directory.
3. Upload the **`daikin_ekhbrd_heatcurve.yaml`** file into `/config/packages/daikin_ekhbrd_heatcurve.yaml`.

### Step 2: Verify ESPAltherma Entity IDs
Go to **Developer Tools -> States** and verify that the following 10 source entities referenced in `daikin_ekhbrd_heatcurve.yaml` match your MQTT setup:
* `sensor.espaltherma_odu_r1toutdoor_air_temp` (Outdoor ambient temperature R1T)
* `sensor.espaltherma_odu_r4t_deicer` (Outdoor evaporator deicer thermistor R4T)
* `sensor.espaltherma_odu_low_pressuret` (Evaporating saturation temp from low-pressure sensor Te)
* `sensor.espaltherma_odu_63_brc1_room_temp_c` (Indoor room temperature from the BRC controller)
* `sensor.espaltherma_odu_leaving_water_temp_hydrobox` (Leaving water temperature / LWT)
* `sensor.espaltherma_odu_inlet_water_temp_hydrobox` (Inlet / return water temperature)
* `sensor.espaltherma_odu_inv_comp_frequencyhz` (Stage 1 R410A inverter compressor frequency)
* `sensor.espaltherma_idu_inv_comp_frequencyhz` (Stage 2 R134a inverter compressor frequency)
* `sensor.espaltherma_odu_e0_3way_valve_dhw` (3-way valve position: `0` = Space Heating, `1` = DHW tank heating)
* `binary_sensor.espaltherma_odu_defrost_operation` (Defrost cycle active status)

### Step 3: Restart Home Assistant & Create the Dashboard
1. Go to **Developer Tools -> YAML**, click **Check Configuration**, and perform a full **Restart** of Home Assistant.
2. Install **`Plotly Graph Card`** via HACS (if not already installed), restart HA, and hard-refresh your browser (`Ctrl + F5`).
3. Create a new dashboard under **Settings -> Dashboards -> Add Dashboard**, open **Raw configuration editor**, paste **`dashboard_daikin_ekhbrd.yaml`**, and click **Save**.

---

## 3. Initial Setup & Calibration on the Dashboard
1. **Copy your current heating curve parameters:** Enter your active BRC controller settings into **`Heatpump_Lo_A [3-00]`**, **`Heatpump_Hi_A [3-01]`**, **`Heatpump_Lo_Ti [3-02]`**, **`Heatpump_Hi_Ti [3-03]`**, **`Heatpump ΔT [A-02]`**, and **`Heatpump_Offset`**.
2. **Set the starting baseline for curve learning:** Enter the exact same values currently used in `[3-02]` and `[3-03]` into the blue **`Auto-Target Lo_Ti [3-02]`** and **`Auto-Target Hi_Ti [3-03]`** tiles.
3. **Set your target indoor temperature:** Enter your desired room temperature in **`Target Room Temp`** (e.g., `20.0 °C`).
4. **Configure Night Setback (optional):** Toggle **`Night Setback`** on, set **`Setback Start`**, and set **`Setback End (+buffer)`** to your scheduled morning wake-up time **plus 1.5 to 2 hours** (to exclude morning warm-up recovery).

---

## 4. Using the Diagnostic Chart, Auto-Learner & R4T Tester

### Navigating the `Plotly Graph Card`
* **Interactive Legend:** Click any series name in the legend above the chart to show or hide it. **`Compressor 1 (Hz)`** and **`Room Temp (BRC)`** start hidden (`legendonly`) by default to keep the primary view uncluttered.
* **Zoom & Reset:** Click and drag with the left mouse button across any area of the chart to zoom in; **double-click** anywhere to reset back to 24 hours.
* **Stepped Logic States (Lower Band):**
  * `Start/Stop (25/20)`: `25` = compressor running, `20` = compressor idle.
  * `Defrost (30=Frost / 26=Timer / 22=Oil / 18=Off)`:
    * `30` = true frost defrost (`R4T min <= -10 °C` in the 10 min prior to start),
    * `26` = intermediate curve or 2-hour sub-zero timer defrost (`R4T min` between `-10 °C` and `0 °C`),
    * `22` = routine 2-minute **Oil Return** cycle (`R4T min > 0 °C`),
    * `18` = normal operation (no defrost).
  * `3-Way Valve DHW (23/16)`: `23` = heating DHW tank, `16` = space heating mode.

### Hands-Free `R4T` Sensor Drift Tester (`R4T Sensor Tester (10m Idle)`)
* Whenever the compressor remains naturally idle (`off`) for at least **10 minutes**, the trigger-based template sensor automatically compares **`R4T (deicer)`** against **`R1T`** (ambient) and **`Low Pressure(T)` (`Te`)**.
* A healthy thermistor shows **`OK (HH:MM): ΔR1T ±X.XK, ΔTe ±X.XK`** (within `±2.0 K`). If aging/moisture causes the thermistor to drift beyond `±2.0 K`, it flags **`DRIFT`**, helping you diagnose premature false defrosts.

### How the Heating Curve Auto-Learner Works
* Every **15 minutes**, the automation verifies steady-state space heating (both compressors `> 15 Hz`, 3-way valve on space heating `0` for `>= 15 min`, no defrost for `>= 10 min`, room temperature in thermal equilibrium within `±0.15 °C/h`, and outside night setback).
* Using the **6-hour outdoor temperature moving average** and room temperature error (`Target Room Temp - Room Temp (BRC)`), it updates **`Auto-Target Lo_Ti [3-02]`** (`T_out < 4 °C`) or **`Auto-Target Hi_Ti [3-03]`** (`T_out >= 4 °C`) via a `95% / 5%` EMA filter. After **3–5 days**, apply the stabilized values to `[3-02]` and `[3-03]` on your Daikin controller.
