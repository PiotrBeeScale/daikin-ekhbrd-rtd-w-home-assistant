# daikin-ekhbrd-rtd-w-home-assistant
Home Assistant integration for Daikin Altherma HT (EKHBRD + BRC21A) via RTD-W Modbus gateway
# Daikin Altherma HT (EKHBRD + BRC21A54) + RTD-W Integration for Home Assistant

Complete, tested guide and YAML configuration for integrating **Daikin Altherma HT** (`ERRQ016AAV1` + `EKHBRD016ADV17` + `EKHTS200AC` + `BRC21A52/54`) with **Home Assistant** using the **Daikin RTD-W** Modbus gateway (`20670-1.07.14`).

## 1. Hardware & Wiring
- **Gateway:** Daikin RTD-W (firmware `20670-1.07.14`)
- **USB Adapter:** Industrial USB to RS485 converter (FTDI FT232RL)
- **Power Supply for RTD-W:** `15–24V DC` connected to `+V` / `0V` (`Power 15-24VDC` terminal)
- **P1/P2 Bus:** Connected in parallel (`0.75 mm²` unshielded twisted pair) to `P1` and `P2` terminals on `BRC21A52/54` (configured as **MAIN**; RTD-W operates automatically as **SUB**).
- **RS485 Modbus:**
  - RTD-W `DB+` -> Converter `A+`
  - RTD-W `DA-` -> Converter `B-`
  - RTD-W `0V` -> Converter `GND`

## 2. DIP Switch Configuration (`SW1`)
- `SW1.1` – `SW1.7`: **OFF** (Standard Modbus control mode)
- `SW1.8`: **ON** (Sets Modbus Slave ID = `1`, `9600 bps, 8N1`)
- **Status LEDs:** Solid green `LED2` (`Figure 9a`) = OK / P1-P2 connected; blinking `LED3` = active bus communication.

## 3. Important Field Settings Note (`BRC21A52/54`)
Once RTD-W is properly detected as a `SUB` controller on the P1/P2 bus, the main `BRC21` controller dynamically unlocks two additional installer settings:
- **`0-04 = 1`** (confirms active secondary/SUB controller)
- **Group `F`** (extended communication interface parameters)

## 4. Modbus Register Addressing Note (1-based)
In firmware `20670-1.07.14`, Modbus addresses map **1:1** to register numbers without `-1` offset:
- **Holding Registers (Write):**
  - `1` (`H0001`): Leaving Water Temperature (LWT) Heat Setpoint (`25–80 °C`)
  - `4` (`H0004`): Space Heating (`0 = Off`, `1 = On`)
  - `5` (`H0005`): Room Temperature Setpoint (`16–32 °C`, requires room thermostat mode)
  - `6` (`H0006`): DHW Tank Heating (`0 = Off`, `1 = On`)
  - `7` (`H0007`): DHW Booster / Powerful (`1 = Trigger`)
  - `8` (`H0008`): Control Priority (`2 = Local BRC only`, `3 = On Change / HA + BRC`)
  - `9` (`H0009`): Quiet Mode (`0 = Off`, `1 = On`)
  - `10` (`H0010`): Weather-Dependent Curve (`0 = Fixed LWT`, `1 = Weather Curve`)
  - `11` (`H0011`): Weather Curve Shift (`-5 to +5 °C`)
- **Input Registers (Read):**
  - `22` (`I0022`): Error Code (`255` = No Error / OK)
  - `50` (`I0050`): Indoor Room Temp (`scale: 0.01`)
  - `71` (`I0071`): Circulation Pump Status (`0/1`)
  - `72` (`I0072`): Compressor Status (`0/1`)
  - `73` (`I0073`): 3-Way Valve (`0 = Space Heating`, `1 = DHW`)
  - `74` (`I0074`): Backup Heater (`0/1`)
  - `75` (`I0075`): DHW Booster Heater (`0/1`)
  - `76` (`I0076`): Defrost Status (`0/1`)
  - `123` (`I0123`): Leaving Water Temp – LWT (`scale: 0.01`)
  - `131` (`I0131`): Entering Water Temp – EWT (`scale: 0.01`)
  - `132` (`I0132`): DHW Tank Temp (`scale: 0.01`)
  - `133` (`I0133`): Outdoor Ambient Temp (`scale: 0.01`)
