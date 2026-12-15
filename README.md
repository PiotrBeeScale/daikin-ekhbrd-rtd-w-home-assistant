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

### Step 2: Find Your USB-to-RS485 Serial Port Path

#### Optional: Proxmox VE USB Passthrough
If you are running Home Assistant OS (HAOS) as a virtual machine on **Proxmox VE** (especially alongside an existing Zigbee USB dongle):
1. Plug the USB-to-RS485 adapter into your Proxmox host.
2. Open the Proxmox web UI (`https://<proxmox-ip>:8006`), select your Home Assistant VM in the left sidebar, and go to **Hardware**.
3. Click **Add → USB Device**.
4. Select **Use USB Vendor/Device ID** and choose your converter from the dropdown list (e.g. `0403:6001 Future Technology Devices International... FT232` or `WCH CH343`). *(Passing through by Vendor/Device ID ensures the RS485 adapter never conflicts with a Zigbee stick across reboots).*
5. Make sure the **USB3** checkbox is **unchecked**, click **Add**, and restart your Home Assistant VM.

#### Finding the Persistent Port Path in Home Assistant
1. In Home Assistant, go to **Settings → System → Hardware → All Hardware**.
2. Search for `FTDI` (or `USB`), expand the device details, and copy the full persistent path from the **`ID`** field, e.g.:
   ```text
   /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0
   ```
   *(Avoid using short `/dev/ttyUSB0` paths, as they can swap numbers with other USB devices on reboot).*


## 3. Important Field Settings Note (`BRC21A54`)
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
  - `11` (`H0011`): Weather Curve Shift (`-5 to +5 °C`)- **Input Registers (Read):**
  - `22` (`I0022`): Error Code (`255` = No Error / OK)
  - `50` (`I0050`): Indoor Room Temp (`scale: 0.01`)
  - `71` (`I0071`): Circulation Pump Status (`0 = Off`, `1 = On`)
  - `72` (`I0072`): Compressor Status (`0 = Off`, `1 = On`)
  - `74` (`I0074`): DHW Disinfection (`0 = Off`, `1 = Active`)
  - `75` (`I0075`): Setback Mode (`0 = Off`, `1 = Active`)
  - `76` (`I0076`): Defrost Status (`0 = Off`, `1 = Busy`)
  - `77` (`I0077`): DHW Reheat *(Note: on EKHBRD models, `I0077` may remain `1` continuously due to protocol mapping differences; use `I0078` and `I0072` to reliably track active DHW and compressor cycles)*
  - `78` (`I0078`): DHW Storage / Booster (`0 = Not busy`, `1 = Busy`)
  - `123` (`I0123`): Leaving Water Temp – LWT (`scale: 0.01`)
  - `131` (`I0131`): Entering Water Temp – EWT (`scale: 0.01`)
  - `132` (`I0132`): DHW Tank Temp (`scale: 0.01`)
  - `133` (`I0133`): Outdoor Ambient Temp (`scale: 0.01`)

## 5. Home Assistant Installation Guide

### Step 1: Enable `packages` in Home Assistant
If you haven't enabled packages yet, open your `configuration.yaml` (using **File Editor** or **Studio Code Server**) and add the following lines under the `homeassistant:` section:

```yaml
homeassistant:
  packages: !include_dir_named packages
```
Create a folder named `packages` inside your `/config/` directory if it doesn't exist yet.

### Step 2: Find Your USB-to-RS485 Serial Port Path
1. Plug your USB-to-RS485 adapter into your Home Assistant host (if running under Proxmox VE, pass through the USB device via **Hardware → Add → USB Device → Use USB Vendor/Device ID**).
2. In Home Assistant, go to **Settings → System → Hardware → All Hardware**.
3. Search for `FTDI` (or `USB`), expand the device details, and copy the full persistent path from the **`ID`** field, e.g.:
   ```text
   /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0
   ```

### Step 3: Add the Package Configuration
1. Copy the [`packages/daikin_rtd_w.yaml`](packages/daikin_rtd_w.yaml) file from this repository into your `/config/packages/` folder.
2. Replace the `port:` value on line 4 with your own `/dev/serial/by-id/...` path copied in Step 2.
3. Go to **Developer Tools → YAML → Check Configuration** and click **Restart** to fully initialize the Modbus hub, `input_number` helpers, and automations.

### Step 4: Add the Dashboard View
1. Go to your Home Assistant Dashboard and click the **Edit Dashboard** (pencil icon) in the top right corner.
2. Click the three dots menu (`⋮`) → **Raw configuration editor**.
3. Copy the contents of [`dashboard_daikin.yaml`](dashboard_daikin.yaml) and paste it into your dashboard configuration (if you already have existing views, paste starting from `- title: Daikin` at the bottom of your `views:` list).
4. Click **Save**.

### Step 5: First-Time Control Activation
On your newly created **Daikin** dashboard tab:
1. Turn **ON** the **Control Priority (ON=HA+BRC, OFF=BRC Only)** switch (writes `3` to `H0008`) so Home Assistant and the BRC21 wall controller can both adjust settings.
2. If you want to control the Leaving Water Temperature (LWT) directly (`25–80 °C`), make sure **Weather-Dependent Curve** is turned **OFF** (`H0010 = 0`).
