> **Live Interactive Teardown Webpage:** https://jstockdale.github.io/h4p25l-teardown/

# Teardown Guide: Amazon `H4P25L` Electronic Display (`STELLA` / `waterton-pvt`)

> **Why this guide exists:** Every primary enclosure screw on the `H4P25L` (`FCC ID: 2A4DH-9293`) is hidden beneath the **white cosmetic matting on the front face** (behind the heavily glued outer black bezel/molding). Do **not** pry or cut into the rear plastic shell seams—follow Steps 1–3 below to open the unit cleanly without damaging the housing.

---

## Quick Specifications

| Property | Confirmed Value |
| :--- | :--- |
| **FCC ID / Model** | `2A4DH-9293` / `H4P25L` (Amazon.com Services LLC) |
| **Main Logic Board** | `STELLA MLB V5.0` (`PN: 30-STEMLB-00`, PCB date code `3126` / Aug 2026) |
| **Software Platform** | `waterton-pvt` (`Board ID: 21E0041400020025`) · **Amazon Vega OS 4.0.0** (Linux `5.4.86`, Weston Wayland) |
| **SoC** | **MediaTek `MT8169`** (6× ARM Cortex-A55, Mali-G52 GPU, Acenna NPU, MDP/VPU) |
| **Memory & Storage** | **2 GiB SK Hynix LPDDR4X** (`3732 MT/s`) · **8 GB eMMC** (`7457 MB`, RPMB active) |
| **Power Management** | **12.0 V DC** input · Dual PMICs: **MediaTek `MT6357`** + **Richtek `RT5150`** (`GM=DC 825`) |
| **Display & Touch** | **FocalTech `FT8201` TDDI** (`800 × 1280` MIPI-DSI @ `504 Mbps`, 8" Fire-tablet-class panel) + **MPS `MP3318`** backlight driver |
| **Wireless** | **GSD `WCT29M1001`** (`MediaTek MT7653BSN` SDIO 3.0) — 1×1 Wi-Fi 5 (`802.11a/b/g/n/ac`) + Bluetooth 5.0 (BR/EDR + BLE) · Dual etched PCB PIFA antennas |
| **Audio** | **TI `TAS5805M`** stereo Class-D amplifier driving stereo speakers (`SPK A` & `SPK B`) |
| **Enclosure Fasteners** | **10× Security Torx (`T8H` / `TR8`)** perimeter screws hidden under front matting |

---

## Tools Required

* **Security Torx `T8H` (`TR8`) screwdriver** (tamper-resistant pin-in-Torx bit)
* **Heat gun or hair dryer** (gentle ~60–70 °C heat for softening adhesive)
* **Thin plastic guitar picks / spudgers** (avoid metal blades near the front display edge)
* **99% isopropyl alcohol (IPA)** *(optional, apply very sparingly away from LCD backlight edges)*
* **Multimeter & `1.8 V` USB-UART adapter** *(optional, for read-only diagnostic port inspection)*

---

## Step-by-Step Non-Destructive Disassembly

### Step 1 & 2 — Heat & Remove Glued Black Frame, Then Lift White Matting

![Step 1 & 2: Glued Black Frame and White Matting](images/01_front_frame_and_matting.png)

1. Unplug the `12 V` wall power adapter completely.
2. **Remove the outer black decorative bezel / picture-frame molding (requires heat):** This molding is heavily glued and very hard to get off. Apply sustained gentle heat (~60–70 °C) around the perimeter and work slowly with sturdy plastic picks/spudgers to release the adhesive. **Be especially careful around the top center edge:** a **two-microphone daughterboard** is attached directly to the bezel/molding and connects via the **6-pin pogo connector** there.
3. **Carefully pry & peel the white cosmetic matting (heat optional):** Once the black outer frame is off, carefully pry the white matting away from the frame and peel it off slowly (heat can help, though it is unnecessary). Keep clear of the inner screen cutout and watch the **6-pin bezel microphone pogo connector** at the top center edge.

---

### Step 3 — Remove All 10 Hidden `T8H` Perimeter Screws

![Step 3: 10x Hidden Security Torx T8H Perimeter Screws](images/02_hidden_perimeter_screws.png)

With the white matting removed, all **10 Security Torx (`T8H`) perimeter screws** are fully exposed in the black front chassis frame:
* **Top row (1–4):** 4 screws flanking the top-center **Ambient Light Sensor (ALS)** cutout and **6-pin bezel microphone pogo connector**.
* **Sides (5 & 10):** 1 screw at mid-right and 1 screw at mid-left.
* **Bottom row (6–9):** 4 screws flanking the twin bottom dock/power contact posts.

Remove all 10 `T8H` screws and keep them organized (note any length differences as you lift them).

---

### Step 4 — Separate the Rear Housing & Map Internal Subsystems

![Step 4: Internal Layout Overview](images/03_internal_overview.png)

Lift the rear housing slowly—**do not yank the halves apart**, as internal FPC ribbons bridge the front display assembly and rear chassis:
1. **Central LCD MIPI-DSI Ribbon:** Runs from the bottom of the Main Logic Board (`MLB`) over the center metal magnetic mount plate down to the 20-pin receptacle on the back of the LCD panel. Unlatch the ZIF connector before fully separating the display.
2. **Daughterboards & Peripherals Visible Inside:**
   * **Bezel-Mounted Microphone Array:** A **2-microphone daughterboard** sits attached to the removable outer black bezel/molding and connects electrically through the 6-pin pogo pins on the `ALS POGO` board.
   * **Top Daughterboard** (above MLB): Connected via short FPC to the top of the MLB (buttons / status LEDs).
   * **Left Daughterboard (`ALS POGO`):** Houses the ambient light sensor and the 6-pin top-edge pogo interface for the bezel microphone array. A passive **`E-SST` UHF RFID** factory tracking sticker sits on the plastic housing right beside it.
   * **Right Daughterboard (`ST/MT DC BD V5.0`, `PN: 31-101772-03`):** Carries the `12.0 V DC` power input beneath the center mount plate.
   * **Stereo Speakers:** **`SPK A`** (top, red/black twisted pair) and **`SPK B`** (bottom, black/white twisted pair) plugged into 2-pin headers on the right edge of the MLB.
   * **Center Magnetic Mount Plate:** Houses twin `N` / `S` neodymium magnets; the rear **3×3 diagnostic flex port** routes beneath this assembly.
   * **Rear Housing Date Code:** Barcode `STELFCMFHYM1` / `26081900556` (August 19, 2026).

---

## Main Logic Board (`STELLA MLB V5.0`) Deep Dive

### Front Side — Compute, Power, Audio & RF Silicon

![Main Logic Board Front Side Component Map](images/04_mlb_front_components.png)

> **EMI Shield Note:** The two silver EMI shields (tall central can and small square can) appear to be **one-piece soldered cans**. Do not pry them—all underlying silicon has been confirmed via boot telemetry without removing either shield.

* **Main EMI Shield (Central Tall Can):**
  * **Gray thermal pad:** **MediaTek `MT8169`** (6× ARM Cortex-A55, Mali-G52 GPU, Acenna NPU) paired with primary PMIC **MediaTek `MT6357`** (`0x5730`).
  * **Pink thermal pad:** **2 GiB SK Hynix LPDDR4X** (`Vendor 6 / Rev 808`, dual-channel, calibrated up to `3732 MT/s`).
* **Small Square EMI Shield (Upper Right):** **8 GB eMMC** (`7457 MB`, `52 MHz`, RPMB active).
* **Unshielded Fenced Regulator Stage (Left of Main Can):** **Richtek `RT5150`** secondary PMIC (marked `GM=DC 825`, 32-pin QFN surrounded by 4 buck inductors).
* **Audio Stage (Far Left):** **TI `TAS5805M`** (`5805`, 28-pin HTSSOP stereo Class-D amp, `I²S` + `I²C`) with four `100` (`10 µH`) output inductors and two `220 µF` electrolytic filter caps.
* **Wireless Module (Middle Right):** **GSD `WCT29M1001`** (**MediaTek `MT7653BSN`** over SDIO 3.0 — 1×1 Wi-Fi 5 + Bluetooth 5.0) feeding two etched **PCB PIFA antennas** along the far-right board edge (`Ant 1` Wi-Fi top, `Ant 0` BT/BLE bottom), complete with inline RF matching networks and soldered test-pigtail pads.
* **Display Connector (Bottom Left):** Wide **`MLB`** MIPI-DSI FPC connector feeding the `FT8201` `800 × 1280` TDDI panel.

---

### Back Side — Headers, Decoupling & Etched PCB Antennas

![Main Logic Board Back Side Features](images/05_mlb_back_features.png)

* **Board Identification:** `STELLA MLB V5.0` · `PN: 30-STEMLB-00` · `HD5 94V-0` (`E253117`) · Date code **`3126`** (Week 31, 2026) · `G6575`.
* **Unpopulated 2×5 (10-Pad) SMD Header:** Fine-pitch rectangular 10-pad footprint with 3 circular test points directly below it, sitting immediately above the SoC backside decoupling array (likely factory JTAG/SWD or debug footprint).
* **SoC Backside Decoupling:** Dense 0201 bypass capacitor cluster inside an unpopulated rear shield fence directly opposite the `MT8169` BGA.
* **Backlight / Power Rail Area (Upper Right):** Switching stage around the **MPS `MP3318`** LED backlight driver (`20.8 kHz` PWM on `disp_pwm_gpio=0x10`).
* **Etched PCB PIFA Antennas (Bottom Edge):** Clear view of the ground-plane keep-out region containing **`Ant 1`** (larger dual-band Wi-Fi PIFA, `3.90 dBi` @ 2.4 GHz / `4.13 dBi` @ 5 GHz) and **`Ant 0`** (smaller meandered Bluetooth/BLE PIFA, `2.77 dBi` @ 2.4 GHz).

---

### Display Panel Rear FPC & MLB Lower-Right Interconnect

![Detail Views: Display Panel Rear FPC and MLB Interconnect](images/07_lcd_and_mlb_interconnect.png)

* **Left (LCD Assembly Rear):** The display panel itself is bonded to the front frame and uses a **20-pin amber FPC receptacle** matching the central black ribbon (`FocalTech FT8201` `800 × 1280` portrait-native TDDI panel, closely resembling an 8" Fire HD tablet display).
* **Right (MLB Lower-Right Corner):** Below the `SPK B` speaker header, the **20-pin `MLB` flex connector** (Pin 1 marked `△`) routes past a **4-pin common-mode choke + ESD protection array** (differential USB `D+`/`D-` filtering) and a `100` (`10 µH`) power inductor, linking the DC power board and rear 3×3 diagnostic flex into the MLB.

---

## Rear 3×3 Diagnostic Flex Port Pinout

Beneath a small peel-off plastic cover on the back of the unit sits a **9-pad (3×3) gold-plated amber Kapton FPC diagnostic port** with top/bottom alignment holes and a right-side keying notch—accessible without opening the enclosure.

![Rear 3x3 Diagnostic Flex Port Canonical Pinout Map](images/06_rear_9pin_flex_pinout.png)

### Measured Electrical Table (Keying Notch on the **RIGHT**)

| Pad | Unpowered Resistance to GND | Powered DC Voltage | Status / Function |
| :--- | :--- | :--- | :--- |
| **`R1C1`** | `22 kΩ` | `1.8 V` | Likely `VDD_1V8` reference rail or pulled-up control line |
| **`R1C2`** | `53 kΩ` | **`12.0 V`** | **Confirmed `VIN (+12 V)`** — full wall-adapter voltage (**do not bridge to adjacent pads!**) |
| **`R1C3`** | `1.12 MΩ` | `1.8 V` | High-Z `1.8 V` control / strap / GPIO |
| **`R2C1`** | `1.12 MΩ` | **`1.8 V` (active)** | **Confirmed `1.8 V UART0 TX`** (`921600 8N1`, brief `115200` start) |
| **`R2C2`** | `0 Ω` | **`0.0 V`** | **Confirmed `GND`** |
| **`R2C3`** | `1.20 MΩ` | `0.0 V` | **Confirmed `USB D-`** (middle-right, matched `1.20 MΩ` pair w/ `R3C3`; high-speed USB confirmed at early boot) |
| **`R3C1`** | `1.12 MΩ` | `1.8 V` | Strong candidate for **`1.8 V UART0 RX`** (paired vertical trace with `R2C1`) |
| **`R3C2`** | `100 kΩ` | `0.0 V` | Likely **USB `VBUS` detect / `USB_ID`** (`100 kΩ` pull-down) |
| **`R3C3`** | `1.20 MΩ` | `0.0 V` | **Confirmed `USB D+`** (bottom-right, matched `1.20 MΩ` pair w/ `R2C3`; high-speed USB confirmed at early boot) |

> **Safe Serial Monitoring Note:** Use a **`1.8 V`-level USB-UART adapter** wired **read-only** (`GND` → `R2C2` or chassis ground, adapter `RXD` → `R2C1`, adapter `TXD` disconnected) at **`921600 8N1`**.

---

## FCC Regulatory & Platform Summary

* **FCC Authorization (`2A4DH-9293`, Granted `2026-09-15`):**
  * Non-modular composite device (`DTS` + `DSS` + `NII`), stationary MPE ≥ `20 cm`.
  * Dual-band 1×1 Wi-Fi 5 (`20 MHz` on 2.4 GHz Ch 1–13; `20/40/80 MHz` on 5 GHz U-NII-1/2A/2C/3 with DFS client) + Bluetooth Classic + BLE 1M/2M PHY, with simultaneous BT + Wi-Fi (`COTX`) across `Ant 0` and `Ant 1`.
  * No Zigbee/Thread, no 900 MHz Sidewalk, no Wi-Fi 6/6E, no mmWave radar.
  * Short-Term Confidentiality on FCC internal/external photos (`STC_intpho`, `STC_extpho`) expires **`2027-03-14`**.
* **Boot & OS Architecture (verified in [`../H4P25L_waterton_boot.log`](H4P25L_waterton_boot.log)):**
  * `BootROM → Preloader/LK (fitboot) → ATF BL31 v1.6 + OP-TEE 3.10 → AArch64 U-Boot 2020.10 → 32-bit ARMv7 Linux 5.4.86 → Amazon Vega OS 4.0.0 (systemd 250.4, Weston Wayland, SMACK LSM, dm-verity)`.
  * Production hardware enforces **RSA-2048-PSS verified boot** (`orpheusboot.secboot_enabled=1`, `prod_device=1`), **eFuse + OP-TEE + eMMC RPMB anti-rollback**, **`DEVAPC` bus/debugsys locking**, and locked U-Boot (`[FOS_FLAGS] uart disabled in locked production devices`).

---

---

## Files in This Repository

* **Interactive Webpage:** [index.html](index.html) (live at https://jstockdale.github.io/h4p25l-teardown/)
* **Annotated Plates:** [`images/`](images/)
* **Clean Serial Boot Log (`921600 8N1`):** [`H4P25L_waterton_boot.log`](H4P25L_waterton_boot.log)
