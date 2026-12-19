# YKit Edge AI Carrier Kit

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

# YKit

## 1 About This Manual

This manual describes the interface definition, assembly, first start-up and system configuration of the YKit edge AI computing kit. The manual is written around the carrier board; for the module (Jetson Orin Nano / NX) and the heatsink, refer to the NVIDIA documentation as well.

### 1.1 Scope

This manual applies to the YKit carrier board (PCB silkscreen `YKit`) and the four factory configurations below. The carrier board is identical across the four configurations; only the pre-installed module differs.

Table 1-1 Applicable configurations

| Configuration | Module | Memory | AI performance (SUPER mode) |
|---|---|---|---|
| YKit-ON4 | Jetson Orin Nano 4 GB | 4 GB | 34 TOPS |
| YKit-ON8 | Jetson Orin Nano 8 GB | 8 GB | 67 TOPS |
| YKit-NX8 | Jetson Orin NX 8 GB | 8 GB | 117 TOPS |
| YKit-NX16 | Jetson Orin NX 16 GB | 16 GB | 157 TOPS |

### 1.2 Audience

Table 1-2 Readers and suggested chapters

| Reader | Focus | Suggested reading |
|---|---|---|
| OEM hardware engineer | Dimensions, power, interface levels, assembly | Chapters 4, 5, 7 |
| System integrator | Camera connection, network, expansion header | Chapters 6, 9 |
| Field commissioning engineer | Boot, self-test, flashing, fault handling | Chapters 8, 9, 10 |
| Purchasing and sales | Specification definitions, configuration differences | Chapters 3, 4 and Appendix A |

### 1.3 Documentation conventions

This manual marks content that needs special attention with three labels:

> [!CAUTION]
> Warning: may cause personal injury or irreversible equipment damage. Disconnect power and confirm site safety before proceeding.

> [!WARNING]
> Caution: may cause equipment malfunction, data loss or failed acceptance. Confirm the preconditions before operating.

> [!NOTE]
> Note: supplementary explanation of an operation, or a cross-reference to another chapter. No action is required.

Units and symbols: keep one half-width space between a value and its unit (for example 19 V, 3.5 A); write temperature ranges as `0 °C ~ +35 °C`; Gbps denotes bit rate and GB denotes Byte capacity; pin names and commands use a monospace font.

### 1.4 Related documents

Table 1-3 Related documents

| Document | Purpose | Where to obtain |
|---|---|---|
| NVIDIA Jetson Orin module data sheet | Module power, temperature, mechanical dimensions | NVIDIA website |
| JetPack SDK documentation | System flashing, CUDA / TensorRT | NVIDIA developer site |
| YKit specification sheet (JAI-DS-YKIT) | Selection and quoting | Same directory as this manual |
| YKit firmware package | System recovery and batch flashing | Contact sales |

## 2 Safety and Compliance

### 2.1 Personal safety

1. Wear an ESD garment, ESD gloves or an ESD wrist strap before working.
2. Remove watches, rings and other conductive items before touching the board.
3. Never insert or remove the module, SSD, FPC cable or fan while power is applied.
4. If smoke, an unusual smell or abnormal heat occurs, disconnect power immediately and leave the area.

### 2.2 Power safety

The carrier board is powered through the DC jack (J401), 5.5 mm outer diameter, 2.5 mm centre pin, centre positive.

> [!WARNING]
> Caution: use only an adapter rated 9 V ~ 24 V; 19 V / 3.5 A is recommended. Over-voltage protection acts when the input leaves the specified range; repeated triggering shortens component life.

> [!CAUTION]
> Warning: never use an adapter of reversed polarity or unknown voltage. The reverse-polarity protection only prevents catastrophic failure; it does not guarantee that internal components are immune to surge stress.

### 2.3 ESD protection

The carrier board contains ESD-sensitive devices. Observe the following: keep boards in ESD bags during transport and storage; unpack only in an ESD-safe area; wear a grounded wrist strap before handling; do not move boards in environments prone to static build-up such as synthetic-fibre carpets.

### 2.4 Environmental requirements

Operating temperature 0 °C ~ +35 °C (room temperature), storage temperature -20 °C ~ +70 °C, relative humidity 5 % ~ 95 % (non-condensing). Ensure unobstructed airflow through the fan inlet and outlet, and leave at least 20 mm clearance on all sides.

The carrier board has no enclosure or system-level airflow, so the temperature range is specified for room-temperature use. Wide-temperature or high-load deployments require enclosure, airflow and thermal validation before being committed; refer to the Y303 unit (-10 °C cold boot verified).

### 2.5 Certification status

This product has **not yet obtained** third-party certification such as CE, FCC or RoHS. Statements in this manual concerning electromagnetic compatibility, safety and environmental protection are design targets and do not constitute a compliance conclusion. Before bidding, customs declaration or any customer request for certificates, confirm the current certification progress with sales.

## 3 Product Overview

### 3.1 Positioning

YKit is a 100 mm × 79 mm Jetson Orin carrier board that turns an Orin Nano / NX module into an integrable edge computing unit. It provides the power and thermal interface the module needs, two M.2 storage slots, two CSI camera ports and one standard expansion header, so an OEM can go straight to enclosure and harness design without developing a carrier board.

No enclosure is supplied; the OEM decides the thermal solution. A 4-pin PWM fan header with tachometer feedback is provided and can drive a 5 V fan directly.

Two things separate YKit from a generic Jetson carrier board: **power** and **cameras**.

- **Power**: 9 V ~ 24 V DC wide-range input covering both 12 V and 24 V sites, with over-voltage and reverse-polarity protection, so the system does not need another DC-DC stage.
- **Cameras**: two CSI ports routed to 22-pin FPC; with a GMSL capture board the kit takes 4 GMSL cameras, up to 8 MP each, over coaxial cable up to 33 m; POC delivers up to 800 mA ~ 1 A per channel and 3 A per board, enough to drive high-power RGB-D cameras and LiDAR directly.

### 3.2 YKit GMSL development kit

Combined with a SERDES capture board and GMSL cameras, YKit forms a GMSL development kit that can be verified out of the box. The capture board aggregates multiple GMSL cameras into one MIPI CSI-2 stream and feeds it to the YKit CSI port over an FPC cable; each camera receives both video and power over the coaxial cable, so no separate camera supply is needed. The whole unit has a single DC input.

The kit contains:

- YKit carrier board (with Jetson Orin module, heatsink and DC adapter)
- SERDES capture board: FG12-4CH / FG24-4CH (4 channels), FG96-2CH (2 channels)
- GMSL cameras: monocular, stereo, RGB-D or LiDAR, per order configuration
- Coaxial GMSL harness, FPC cable

Table 3-1 Capture board models and differences

| Model | Deserializer | Channels | GMSL generation | Difference |
|---|---|---|---|---|
| FG12-4CH | MAX96712 | 4 | GMSL2 | Standard 4-channel, general capture |
| FG24-4CH | MAX96724 | 4 | GMSL2 | Supports Tunnel mode, multiplexing several video streams onto one link |
| FG96-2CH | MAX9296 | 2 | GMSL2 | Can be fitted with MAX96792 to upgrade to GMSL3 |

All three capture boards provide the same POC capability: up to 800 mA ~ 1 A per channel (capability limit), with a total board limit of 3 A when several channels run fully loaded, enough to drive high-power RGB-D cameras and LiDAR without separate camera wiring. Supported coaxial cable length is 16 m ~ 33 m; the usable length depends on cable gauge, connector loss and link rate, and any deviation must be calculated against the application note of the respective capture board.

Figure 3-1 shows the typical composition with four cameras: the cameras connect to the capture board over FAKRA coaxial cables, and the capture board feeds CSI-2 to YKit over an FPC cable.

![Figure 3-1 YKit GMSL development kit composition](assets/img/kit-ykit.jpg)

On the camera side the kit is compatible with mainstream GMSL monocular cameras, stereo cameras and LiDAR. Match three things when selecting: the channel count and link rate of the capture board (GMSL2 offers 3 Gbps and 6 Gbps rates), the power and PoC requirement of the camera, and the required trigger and synchronisation method. Long cables or high-resolution cameras beyond the power or rate capability of the capture board require separate calculation.

Choose FG24-4CH for more than four cameras or when Tunnel mode is needed to compress the harness; choose FG96-2CH with MAX96792 for GMSL3 cameras such as high-frame-rate global shutter models.

This combination is used to bring the "camera → capture board → YKit" link up over the shortest path first; once video output and link lock are confirmed, proceed to synchronised capture, model porting and enclosure design. For register configuration, link training and eye-diagram tuning of the capture board, refer to its application note.

### 3.3 System diagram

Figure 3-2 shows the power and interface distribution of the carrier board. The module is mounted on the carrier board through the SODIMM 260 connector (J101), and every external interface is routed out by the carrier board.

![Figure 3-2 System composition and interface distribution](assets/img/arch-ykit.svg)

### 3.4 Configuration and selection

Table 3-2 Selection guidance

| Scenario | Recommended configuration | Note |
|---|---|---|
| Teaching and prototyping | YKit-ON4 | Sufficient compute at the lowest cost |
| Light video analytics | YKit-ON8 | 8 GB memory, one model across several streams |
| Multi-stream video analytics | YKit-NX16 | 16 GB memory supports several models in parallel |
| Vehicle and roadside | YKit-NX8 / NX16 | Requires a 12 V or 24 V supply and a vibration-damped structure |
| Industrial inspection | YKit-NX16 | Requires external light triggering, with a 40-pin header or GMSL capture board |

### 3.5 Key capabilities and limits

Table 3-3 Key capabilities

| Capability | Specification | What it means for the OEM |
|---|---|---|
| Wide-range input | 9 V ~ 24 V DC, over-voltage and reverse-polarity protection | Draw power directly from 12 V or 24 V on site, without an extra DC-DC stage |
| CSI / GMSL expansion | 2 × 22-pin CSI; 4 cameras with a capture board, up to 8 MP each | One unit carries 4 HD cameras, cables up to 33 m |
| Storage expansion | 2 × M.2 Key M (x4 / x2) + 1 × M.2 Key E | System and data disks separated; WiFi / BT optional |
| Expansion headers | 40-pin + 12-pin | Direct connection to HATs, sensors and system control signals |

Limits are stated up front to keep acceptance discussions short:

1. 8 MP is a **resolution ceiling**, not "8 MP at full frame rate". The real limit is set by the link rate (GMSL2 3 Gbps / 6 Gbps) and the channel count of the capture board; size bandwidth as resolution × frame rate × bit depth.
2. 33 m is a **cable-length ceiling**. Thinner cable and higher link rates reduce it; above 20 m, verify the link with an eye diagram.
3. 3 A is the **total board POC budget**, not per channel. Budget total power and thermal when several high-power cameras start together.

Against the Jetson Orin Nano Super Dev Kit, YKit matches function and dimensions, with two deliberate differences:

- **Power input is extended to 9 V ~ 24 V**, covering 12 V / 24 V sites, with over-voltage and reverse-polarity protection.
- **Display uses HDMI 2.0**, up to 4K 60 fps.

## 4 Specifications

### 4.1 Main specifications

Table 4-1 Main specifications

| Item | Specification |
|---|---|
| Processor module | Compatible with Jetson Orin Nano (up to 67 TOPS) and Orin NX (up to 157 TOPS) |
| Memory | Supplied by the module: Orin Nano 4 GB / 8 GB, Orin NX 8 GB / 16 GB LPDDR5 |
| Storage | 2 × M.2 Key M (x4 + x2; generation follows the module: Orin NX Gen4 16 GT/s / Orin Nano Gen3 8 GT/s) |
| Display | 1 × HDMI 2.0, up to 4K 60 fps |
| USB | 4 × USB 3.2 Type-A + 1 × USB 3 Type-C (supports recovery mode) |
| Ethernet | 1 × RJ45 Gigabit (10/100/1000 Mbps) |
| WiFi | 1 × M.2 Key E (optional) |
| Camera | 2 × MIPI CSI-2 22-pin, 0.5 mm pitch |
| Expansion | 1 × 40-pin header; 1 × 12-pin header |
| CAN FD | 1 × 4Pin header (external CAN transceiver required) |
| Fan | 1 × 4-pin PWM, 5 V DC, with tachometer feedback |
| RTC | 1 × 2-pin, 1.25 mm pitch |
| Indicator | Power LED |
| Operating system | Ubuntu + NVIDIA JetPack SDK (pre-installed) |
| Installation and upgrade | NVIDIA SDK Manager (USB-C or network) |

### 4.2 Electrical parameters

Table 4-2 Power and protection

| Parameter | Specification | Note |
|---|---|---|
| Input voltage | 9 V ~ 24 V DC | Operation outside this range is not guaranteed |
| Recommended adapter | 19 V / 3.5 A | Size the peak load according to the module configuration |
| Maximum input current | 3.5 A | Limited by the DC jack and protection circuit |
| Over-voltage protection | Provided | Disconnect and re-apply power after triggering |
| Reverse polarity | Supported | Reverse connection does not power up and does not damage the board |
| DC jack | 5.5 mm outer diameter / 2.5 mm centre pin | Centre positive |

The wide-range input lets the system draw power directly from 12 V or 24 V on site without an extra DC-DC stage; the adapter is for bench and debug use only.

### 4.3 Mechanical and environmental

Table 4-3 Mechanical and environmental

| Parameter | Value | Note |
|---|---|---|
| Carrier board size | 100 mm × 79 mm | Excluding connectors and module |
| Weight | Approx. 0.072 kg | Carrier board only |
| Operating temperature | 0 °C ~ +35 °C | Room temperature; wide range needs enclosure design |
| Storage temperature | -20 °C ~ +70 °C | Excluding battery-type accessories |
| Fan life | 65 000 h | 40 °C ambient, continuous operation |
| Relative humidity | 5 % ~ 95 % | Non-condensing |
| Mounting | Four corner mounting holes | Hole diameter and pitch in the mechanical drawing |

## 5 Interface Layout

### 5.1 Front-side Connectors

Figure 5-1 shows the front side of the carrier board (the module side). Connector numbers follow the PCB silkscreen.

![Figure 5-1 Front-side connector layout](assets/img/device-ykit-front.jpg)

### 5.2 Rear-side Connectors

Figure 5-2 shows the rear side of the carrier board. The M.2 slots, CAN and control headers are concentrated on this side.

![Figure 5-2 Rear-side connector layout](assets/img/device-ykit-back.jpg)

### 5.3 Connector Index

Table 5-1 Connector index

| No. | Type | Function | Side |
|---|---|---|---|
| J101 | SODIMM 260 | Jetson Orin Nano / NX module connector | Front |
| J401 | DC jack | 9 V ~ 24 V power input | Front |
| J599 | HDMI | HDMI 2.0 display output | Front |
| CON500 | USB Type-A ×2 | USB 3.2, stacked dual port | Front |
| CON501 | USB Type-A ×2 | USB 3.2, stacked dual port | Front |
| CON600 | RJ45 | Gigabit Ethernet | Front |
| J501 | USB Type-C | USB 3, supports recovery mode | Front |
| J201 | 22-pin FPC | CSI camera connector 1 (CAM1) | Front |
| J202 | 22-pin FPC | CSI camera connector 0 (CAM0) | Front |
| J603 | 40-pin header | GPIO expansion | Front |
| J602 | 4-pin header | PWM fan | Front |
| J102 | 4Pin header | CAN FD interface (external CAN transceiver required) | Rear |
| J103 | 12-pin header | System control signals | Rear |
| J711 | M.2 Key E | Optional WiFi / BT module, or Key.E SSD | Rear |
| J702 | M.2 Key M | NVMe SSD, PCIe x2 | Rear |
| J703 | M.2 Key M | NVMe SSD, PCIe x4 (recommended as system drive) | Rear |
| J100 | 2-pin header | RTC backup battery | Rear |

## 6 Interface Definitions

This chapter gives the pin definition of each connector. Pin types: O = output, I = input, B = bidirectional, P = power, G = ground.

### 6.1 Power Connector J401

Table 6-1 Power pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| Centre pin | VDD_IN (+) | P | DC positive input, 9 V ~ 24 V |
| Shell | GND (−) | G | Power ground |

### 6.2 12-Pin Control Connector J103

Table 6-2 12-pin pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | POWER_BTN | I | Power button, active low |
| 2 | GND | G | Ground |
| 3 | FORCE_RECOVERY | I | Short to GND to enter recovery mode |
| 4 | GND | G | Ground |
| 5 | SYS_RESET | I | System reset, active low |
| 6 | GND | G | Ground |
| 7 | AUTO_ON | — | Short to pin 8 to select push-button power-on |
| 8 | GND | G | Ground |
| 9 | UART1_TXD | O | Debug UART transmit |
| 10 | UART1_RXD | I | Debug UART receive |
| 11 | LED_+ | O | 3.3 V indicator positive |
| 12 | LED_− | G | Indicator negative |

The power-on mode is set by pins 7 and 8: shorted means push-button power-on (short press for 1 s to power on, long press for 5 s to power off); not shorted means auto power-on, and the unit starts as soon as power is applied.

### 6.3 40-Pin Expansion Header J603

Table 6-3 40-pin pins

| Pin | Signal | SoC pin | Type | Description |
|---|---|---|---|---|
| 1 | 3.3 V | — | P | 3.3 V power output |
| 2 | 5.0 V | — | P | 5 V power output |
| 3 | I2C1_SDA | PDD.02 | B | Internal 2.2 kΩ pull-up |
| 4 | 5.0 V | — | P | 5 V power output |
| 5 | I2C1_SCL | PDD.01 | O | Internal 2.2 kΩ pull-up |
| 6 | GND | — | G | Ground |
| 7 | GPIO09 | PAC.06 | B | General-purpose IO |
| 8 | UART1_TXD | PR.02 | O | UART transmit |
| 9 | GND | — | G | Ground |
| 10 | UART1_RXD | PR.03 | I | UART receive |
| 11 | UART1_RTS | PR.04 | B | UART flow control |
| 12 | I2S0_SCLK | PH.07 | O | I2S bit clock |
| 13 | SPI1_SCK | PY.00 | B | SPI1 clock |
| 14 | GND | — | G | Ground |
| 15 | GPIO12 | PN.01 | B | General-purpose IO |
| 16 | SPI1_CS1 | PY.04 | B | SPI1 chip select 1 |
| 17 | 3.3 V | — | P | 3.3 V power output |
| 18 | SPI1_CS0 | PZ.06 | B | SPI1 chip select 0 |
| 19 | SPI0_MOSI | PZ.05 | B | SPI0 master out, slave in |
| 20 | GND | — | G | Ground |
| 21 | SPI0_MISO | PZ.04 | B | SPI0 master in, slave out |
| 22 | SPI1_MISO | PY.01 | B | SPI1 master in, slave out |
| 23 | SPI0_SCK | PZ.03 | O | SPI0 clock |
| 24 | SPI0_CS0 | PZ.06 | O | SPI0 chip select 0 |
| 25 | GND | — | G | Ground |
| 26 | SPI0_CS1 | PZ.07 | O | SPI0 chip select 1 |
| 27 | ID_I2C_SDA | PDD.00 | B | HAT ID EEPROM, 2.2 kΩ pull-up |
| 28 | ID_I2C_SCL | PCC.07 | O | HAT ID EEPROM, 2.2 kΩ pull-up |
| 29 | GPIO01 | PQ.05 | B | General-purpose IO |
| 30 | GND | — | G | Ground |
| 31 | GPIO11 | PA.06 | O | General-purpose IO |
| 32 | GPIO07 | PG.06 | B | General-purpose IO |
| 33 | GPIO13 | PH.00 | B | General-purpose IO |
| 34 | GND | — | G | Ground |
| 35 | I2S0_FS | PI.02 | O | I2S frame sync |
| 36 | UART1_CTS | PR.05 | I | UART flow control |
| 37 | SPI1_MOSI | PY.02 | B | SPI1 master out, slave in |
| 38 | I2S0_SDIN | PI.01 | I | I2S data input |
| 39 | GND | — | G | Ground |
| 40 | I2S0_SDOUT | PI.00 | O | I2S data output |

All signals are 3.3 V level. Pins connected directly to the SoC can sink and source at most ±2 mA; add a buffer when driving relays or long cables. Pin mux changes take effect after a reboot:

```bash
sudo /opt/nvidia/jetson-io/jetson-io.py
```

GPIO sample code is located in `/usr/share/doc/jetson-gpio-common/samples`.

### 6.4 CSI Camera Connectors J201 / J202

J201 is CAM1 and supports x2 or x4 lanes when used alone; J202 is CAM0 and supports x2 lanes. Both are 22-pin, 0.5 mm pitch FPC connectors.

Table 6-4 J201 (CAM1) pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | 3.3 V | P | Camera power |
| 2 | CAM1_I2C_SDA | B | I2C data, 2.2 kΩ pull-up on the module side |
| 3 | CAM1_I2C_SCL | O | I2C clock |
| 4 | GND | G | Ground |
| 5 | CAM1_MCLK | O | Master clock, 1.8 V |
| 6 | CAM1_PWDN_LS | O | Power-down control, 1.8 V |
| 7 | GND | G | Ground |
| 8 | CSI3_D1_P | I | Data lane 1 positive |
| 9 | CSI3_D1_N | I | Data lane 1 negative |
| 10 | GND | G | Ground |
| 11 | CSI3_D0_P | I | Data lane 0 positive |
| 12 | CSI3_D0_N | I | Data lane 0 negative |
| 13 | GND | G | Ground |
| 14 | CSI2_CLK_P | I | Clock positive |
| 15 | CSI2_CLK_N | I | Clock negative |
| 16 | GND | G | Ground |
| 17 | CSI2_D1_P | I | Data lane 1 positive |
| 18 | CSI2_D1_N | I | Data lane 1 negative |
| 19 | GND | G | Ground |
| 20 | CSI2_D0_P | I | Data lane 0 positive |
| 21 | CSI2_D0_N | I | Data lane 0 negative |
| 22 | GND | G | Ground |

Table 6-5 J202 (CAM0) pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | 3.3 V | P | Camera power |
| 2 | CAM0_I2C_SDA | B | I2C data, 2.2 kΩ pull-up on the module side |
| 3 | CAM0_I2C_SCL | O | I2C clock |
| 4 | GND | G | Ground |
| 5 | CAM0_MCLK | O | Master clock, 1.8 V |
| 6 | CAM0_PWDN | O | Power-down control, 1.8 V |
| 7 | GND | G | Ground |
| 8 | CSI0_D1_P | I | Data lane 1 positive |
| 9 | CSI0_D1_N | I | Data lane 1 negative |
| 10 | GND | G | Ground |
| 11 | CSI0_D0_P | I | Data lane 0 positive |
| 12 | CSI0_D0_N | I | Data lane 0 negative |
| 13 | GND | G | Ground |
| 14 | CSI1_CLK_P | I | Clock positive |
| 15 | CSI1_CLK_N | I | Clock negative |
| 16 | GND | G | Ground |
| 17 | CSI1_D1_P | I | Data lane 1 positive |
| 18 | CSI1_D1_N | I | Data lane 1 negative |
| 19 | GND | G | Ground |
| 20 | CSI1_D0_P | I | Data lane 0 positive |
| 21 | CSI1_D0_N | I | Data lane 0 negative |
| 22 | GND | G | Ground |

> [!CAUTION]
> Warning: before inserting the FPC, verify the pin order and the orientation of the gold contacts. Reversed pin order shorts VCC to ground and can destroy both the camera module and the carrier board.

### 6.5 CAN Connector J102

Table 6-6 CAN pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | VDD_3V3 | P | 3.3 V output for an external transceiver |
| 2 | GND | G | Ground |
| 3 | CAN_RX | I | CAN receive, 3.3 V level |
| 4 | CAN_TX | O | CAN transmit, 3.3 V level |

J102 is a CAN FD interface; the 4Pin header only exposes the SoC-side signals and contains no transceiver. An external CAN transceiver (such as the TJA1051) is required for use, and the corresponding `can` node must be enabled in the device tree.

### 6.6 Fan Connector J602

Table 6-7 Fan pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | GND | G | Ground |
| 2 | VDD_5V_FAN | P | 5 V fan supply |
| 3 | FAN_TACH | I | Tachometer feedback pulse |
| 4 | FAN_PWM | O | PWM speed control, open-drain, 3.3 V level |

### 6.7 RTC Battery Connector J100

Table 6-8 RTC pins

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | GND | G | Ground |
| 2 | BAT | P | RTC supply, 1.8 V ~ 3.3 V |

### 6.8 Standard Connectors

Table 6-9 Standard connector summary

| Connector | Standard | Description |
|---|---|---|
| J599 HDMI | HDMI 2.0 | 19-pin standard socket, supports 4K 60 fps output |
| J501 USB Type-C | USB 3 | Supports host, device and recovery mode |
| CON500 / CON501 | USB 3.2 Gen1 | 4 × Type-A, expanded through an on-board hub |
| CON600 RJ45 | 1000BASE-T | With link and activity indicators |
| J702 / J703 | PCIe x2 / x4 (NX Gen4 / Nano Gen3) | M.2 Key M 2280, NVMe protocol only |
| J711 | PCIe / USB | M.2 Key E 2230, optional WiFi/BT module or Key.E SSD |

The pins of standard connectors follow their respective specifications (HDMI 2.0, USB 3.2, IEEE 802.3ab, PCIe) and are not listed pin by pin in this manual; when building a harness or adapter board, use the specification text as the reference.

## 7 Assembly and Wiring

> [!CAUTION]
> Warning: disconnect power and wait until the power indicator goes out before installing or removing any hardware.

### 7.1 Installing the Jetson Module

1. Confirm that the carrier board is powered off and the DC adapter is disconnected.
2. Insert the module into the SODIMM 260 connector J101 at an angle of about 30°.
3. Press the module down until the latches on both sides lock, and check that the gold contacts are fully seated.
4. Fit the heatsink, confirm that it makes contact with the module die, and tighten the screws in a diagonal order.

### 7.2 Installing an M.2 SSD

1. After powering off, locate J703 (x4) or J702 (x2).
2. Insert the NVMe SSD into the slot at an angle of about 30°.
3. Press it down and secure the tail end with a screw.

> [!WARNING]
> Caution: only NVMe SSDs are supported; M.2 drives using the SATA protocol are not recognised. Installing the system drive in J703 (x4 lanes) is recommended.

### 7.3 Installing a WiFi Module (optional)

1. After powering off, insert the module into J711 (Key E) at an angle of about 30°.
2. Secure the tail end of the module with a screw.
3. Snap the antenna onto the IPEX connector on the module, and route the antenna cable away from the fan and the power supply.

### 7.4 Connecting a CSI Camera

1. After powering off, confirm that the gold contacts of the FPC cable match the orientation of the connector latch.
2. Insert the cable fully into J201 (CAM1) or J202 (CAM0).
3. Close the latch and tug the cable gently to confirm that it does not come out.

For multi-camera setups, a GMSL capture board can be added and connected through the same CSI connector via an FPC adapter; see Figure 3-1.

### 7.5 Checks Before Power-On

1. Use a multimeter to confirm the DC plug polarity and that the voltage is between 9 V ~ 24 V.
2. Confirm that the module latches are locked and the SSD screw is secured.
3. Confirm that the fan turns freely and that the intake and exhaust vents are unobstructed.
4. Confirm that the state of pins 7 and 8 of the 12-pin connector matches the intended power-on mode.

## 8 First Boot

### 8.1 Power On

1. Connect the DC adapter; the power indicator lights up.
2. In button-power mode, press and hold POWER (J103 pin 1) for at least 1 s.
3. Wait 30 s ~ 60 s for the system to finish booting.

### 8.2 Default Account

Table 8-1 Factory default account

| Item | Value |
|---|---|
| Username | nvidia |
| Password | nvidia |
| Root access | `sudo su` (same password) |
| Operating system | Ubuntu + NVIDIA JetPack SDK |

> [!WARNING]
> Caution: change the default password at first login. Using the factory password after the unit is connected to a customer network is the integrator's responsibility.

### 8.3 Power Off

Press and hold POWER for at least 1 s for a normal shutdown, or run in a terminal:

```bash
sudo shutdown -h now
```

> [!CAUTION]
> Warning: disconnecting power while the system is running can corrupt the file system. Confirm that shutdown has completed before removing power.

### 8.4 Power-On Self-Test

Table 8-2 Self-test items

| Item | Method | Pass criteria |
|---|---|---|
| Power | Measure the input voltage at J401 | 9 V ~ 24 V |
| Module detection | `cat /proc/device-tree/model` | Reports the matching Orin model |
| Storage | `lsblk` | NVMe device detected |
| Network | `ip addr show eth0` | IP address obtained |
| Camera | `ls /dev/video*` | At least one device node |
| Temperature | `cat /sys/class/thermal/thermal_zone0/temp` | Below 65 °C within 10 min at idle |

## 9 System Configuration

### 9.1 Network Configuration

Connect the wired network to a switch with a standard RJ45 cable. Connector indicators: a blinking green LED means link activity, a solid yellow LED means the gigabit link is up.

Table 9-1 Network commands

| Function | Command |
|---|---|
| List all interfaces | `ip a` |
| Show Ethernet status | `ethtool eth0` |
| Show address | `ip addr show eth0` |
| Connectivity test | `ping www.joingai.com` |

With the optional WiFi module fitted, connect from the command line:

```bash
sudo nmcli dev wifi connect "SSID" password "YOUR_PASSWORD"
```

### 9.2 Camera Configuration

1. Confirm the device node: `ls /dev/video*`.
2. Use `v4l2-ctl --list-devices` to confirm the mapping between cameras and CSI channels.
3. Capture one frame to verify the link:

```bash
v4l2-ctl -d /dev/video0 --set-fmt-video=width=1920,height=1080,pixelformat=YUYV --stream-mmap --stream-count=1 --stream-to=frame.raw
```

When a GMSL capture board is used, load the matching driver and device tree overlay as described in the capture board documentation, then verify with the steps above.

### 9.3 Thermal and Fan

The carrier board drives a 4-pin PWM fan (5 V DC) to provide forced air cooling for the module and key components; fitting a heatsink at the same time is recommended. Fan life is rated at 65 000 h at 40 °C ambient under continuous operation; higher ambient temperatures shorten it, so deployments under sustained full load should plan replacement every 3 to 5 years.

Table 9-2 Temperature monitoring commands

| Function | Command |
|---|---|
| CPU temperature | `cat /sys/class/thermal/thermal_zone0/temp` |
| GPU temperature | `cat /sys/class/thermal/thermal_zone1/temp` |
| Fan PWM | `cat /sys/devices/platform/pwm-fan/hwmon/hwmon*/pwm1` |
| Overall status | `tegrastats` |

Temperature values are in millidegrees Celsius; divide by 1000 to get °C.

> [!WARNING]
> Caution: power off and inspect immediately if the fan rattles or stops. Without forced air cooling the module throttles quickly, and prolonged operation at high temperature shortens component life.

### 9.4 System Recovery and Flashing

Preparation: an Ubuntu 20.04 / 22.04 host, a USB Type-C data cable, and the matching firmware package or NVIDIA SDK Manager.

Enter recovery mode:

1. Connect J501 to the host with the Type-C cable.
2. Short FORCE_RECOVERY (J103 pin 3) to GND, then apply power.
3. Confirm on the host that the device is detected:

```bash
lsusb | grep -i nvidia
```

Flash by either method: use SDK Manager and follow the wizard for a clean system install, or extract the firmware package and run the flashing script as described in its Readme. After flashing, remove the short between pins 3 and 4 and power cycle.

## 10 Troubleshooting

Table 10-1 Fault reference

| Symptom | Likely cause | Action |
|---|---|---|
| No response at power-on, no indicators | Adapter voltage too low or wrong polarity | Measure the input at J401; confirm 9 V ~ 24 V |
| Button power-on does not respond | Pins 7 and 8 already shorted but the press is too short | Hold for at least 1 s; check the button circuit |
| System reboots repeatedly | Insufficient supply power or excessive cable drop | Use a 19 V / 3.5 A adapter and shorten the cable |
| SSD not detected | Poor slot contact or a non-NVMe drive | Reseat and secure the drive; confirm it is NVMe |
| No camera image | Wrong FPC pin order or orientation | Power off, verify the pin order, reseat the latch |
| No link LED on the Ethernet port | Faulty cable or peer device | Try another cable in a direct connection; check `ethtool eth0` |
| Thermal throttling | Blocked airflow path or a stopped fan | Clear the airflow path; check fan power and the PWM value |
| Flashing tool cannot find the device | Not in recovery mode | Short pins 3 and 4 again, power up, recheck with `lsusb` |

## 11 Command Quick Reference

Table 11-1 Common commands

| Purpose | Command |
|---|---|
| Show module model | `cat /proc/device-tree/model` |
| Show system release | `cat /etc/nv_tegra_release` |
| Show JetPack version | `dpkg -l \| grep nvidia-jetpack` |
| Show disks | `lsblk` |
| Show temperature | `cat /sys/class/thermal/thermal_zone0/temp` |
| Show power mode | `nvpmodel -q` |
| Set maximum performance | `sudo nvpmodel -m 0` |
| List cameras | `v4l2-ctl --list-devices` |
| Reboot | `sudo reboot` |
| Shut down | `sudo shutdown -h now` |

> [!NOTE]
> Note: both Jetson Orin NX and Orin Nano expose four PCIe controllers and seven lanes. Orin NX is Gen4 (16 GT/s) and Orin Nano is Gen3 (8 GT/s); the generation of the on-board x4 link follows the installed module.
> Source: Jetson Orin NX DS-10712-001 v0.5 §1.11.2; Jetson Orin Nano DS-11105-001 v0.1 §1.10.2.

## Appendix A Warranty and Support

The unit and carrier board carry a one-year warranty from the date of purchase. Failures not caused by misuse are repaired free of charge during the warranty period. Opening the enclosure, liquid ingress, overvoltage breakdown and ESD damage are not covered.

Table A-1 Contact information

| Item | Value |
|---|---|
| Company | JoingAI |
| Website | www.joingai.com |
| Technical support | palin@joingai.com |
| Contact | Mr. Peng, 18826474758 |

Before returning a unit, prepare: model and serial number, the fault symptom and reproduction steps, `dmesg` logs and a `tegrastats` screenshot.

## Appendix B Revision History

Table B-1 Revision history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12 | Rebuilt layout and conventions from the Y303 Orin Kit User Manual V1.0; unified terminology and figure/table numbering |
| 1.1.0 | 2026-12 | Section 3.2 reworked into the YKit GMSL Development Kit; new kit photo |
| 1.2.0 | 2026-12 | New studio cover photo; kit photo in 3.2 replaced with kit-ykit.jpg; added capture board models and camera compatibility scope |
| 1.3.0 | 2026-12 | Section 3.2 adds capture board chip comparison table and PoC power scope |
| 1.4.0 | 2026-12 | Added Orin Nano 4 GB configuration; PoC adds current, cable length and total current limits |
| 1.5.0 | 2026-12 | Updated operating/storage temperature, added fan life and certification status; promoted to release |
| 1.5.1 | 2026-12 | Carrier board silkscreen name corrected to YKit |
