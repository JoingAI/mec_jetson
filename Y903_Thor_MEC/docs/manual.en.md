# Y903 Edge AI Computing Unit

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

# Y903

## 1 About This Manual

This manual describes how to install, wire, configure and maintain the Y903 edge AI computing unit (hereafter "Y903"). The Y903 consists of a Jetson Thor module, a Thor carrier board and an aluminium enclosure, and targets autonomous driving, industrial AGV, robotics and roadside perception applications.

This document corresponds to the **V1.1 carrier board prototype**. The interfaces and structure of the V1.0 prototype are obsolete; do not build to the V1.0 panel drawing or harness. The closure status of V1.0 open issues in V1.1 is given in Appendix E.

### 1.1 Scope

The Y903 comes in two configurations on the same carrier board platform. Apart from the module, memory and compute performance, the interfaces and structure are identical.

Table 1-1 Applicable configurations

| Model | Module | Memory | AI performance (FP4) | Module power mode | CAN FD |
|---|---|---|---|---|---|
| Y903-T5000 | Jetson Thor T5000 | 128 GB LPDDR5X | 2070 TFLOPS | 70 / 90 / 120 W, MAXN | 4 ports |
| Y903-T4000 | Jetson Thor T4000 | 64 GB LPDDR5X | 1200 TFLOPS | 70 W, MAXN | 2 ports (MCU side) |

### 1.2 Audience

Table 1-2 Readers and suggested chapters

| Reader | Focus | Suggested reading |
|---|---|---|
| Structural and electrical engineers | Dimensions, mounting, power and harness | Chapters 3, 4 |
| Camera and algorithm engineers | GMSL connection, trigger and time synchronization | Chapters 5, 6 |
| On-site installers | Power-up sequence, ACC logic, self-test | Chapter 4 |
| Operations staff | Fan, logs, upgrades and troubleshooting | Chapters 8, 9 |

### 1.3 Documentation conventions

> [!NOTE]
> Note: this manual uses three labels: warning / caution / note. A warning concerns personal or equipment safety, a caution concerns function and data, and a note is supplementary explanation.

Units: one half-width space between value and unit (12 V, 130 W); temperature written as `-20 °C ~ +55 °C`; Gbps for bit rates and GB for capacity.

### 1.4 Related documents

Table 1-3 Related documents

| Document ID | Title | Purpose |
|---|---|---|
| JAI-DS-Y903 | Y903 specification sheet | Selection and quoting |
| JAI-AN-Y903-CAM | GMSL2 camera integration note | Camera selection and link tuning |
| JAI-AN-Y903-TIME | Time synchronization application note | PPS / PTP / GPS configuration |

## 2 Product Overview

### 2.1 Positioning

The Y903 is a domain-controller unit for vehicle and roadside deployment. It performs multi-camera ingest, real-time inference and vehicle-bus integration in a single device, converting raw video into structured results to cut backhaul bandwidth and shorten response time.

The unit uses an aluminium enclosure with active air cooling and operates from -20 °C to +55 °C, so it can be installed in a vehicle trunk, a roadside cabinet or inside industrial equipment.

### 2.2 System diagram

Figure 2-1 shows the input/output relationships. Camera and sensor data enter over GMSL2, automotive Ethernet and CAN; inference results are reported over 10GbE/1GbE, and actuators can be driven directly through isolated GPIO.

![Figure 2-1 Y903 system composition and data flow](assets/img/arch-y903.svg)

### 2.3 Model selection

Select the compute tier first, then the number of cameras and the network form. T5000 and T4000 share the carrier board, so a change of module does not affect the mechanical parts or the harness.

Table 2-1 Selection guidance

| Scenario | Cameras | Compute need | Recommended configuration | Note |
|---|---|---|---|---|
| Low-speed autonomous vehicle | 8 ~ 12 | Multi-model parallel | Y903-T5000 | Requires the 120 W power mode |
| Industrial AGV | 4 ~ 8 | Single model, multiple streams | Y903-T4000 | 70 W mode is sufficient |
| Roadside perception | 4 ~ 12 | Detection + tracking | Y903-T5000 | 10GbE backhaul |
| Data acquisition | 12 | Low compute, high bandwidth | Y903-T4000 | Local NVMe storage |

### 2.4 Typical applications

- Low-speed autonomous vehicle: 12 surround-view cameras and LiDAR captured in synchronization, detection and tracking performed on board.
- Industrial AGV: 4 cameras plus CAN chassis integration, task-level scheduling performed locally.
- Roadside perception: multi-camera and radar fusion, structured results sent over 10GbE.
- Data-acquisition vehicle: 12 channels of raw GMSL2 data written to NVMe for offline training.

## 3 Hardware

### 3.1 Unit layout

The unit has two layers: the upper layer is the Thor carrier board (Molex 699-pin connector, core I/O and power), and the lower layer is the MCU board (STM32H743, CAN FD and vehicle buses). The two layers are clamped at the four corners with M2.5 standoffs.

> [!NOTE]
> Note: the V1.1 panel cut-out and silkscreen drawings are not yet released. The interface counts in this chapter follow the "interface design" section of the specification; the mechanical table still carries the V1.0 description, and the differences are listed in Appendix E-3.

Figure 3-1 shows the V1.0 prototype: front panel on the left, rear panel on the right. It is provided to show connector positions; the V1.1 panel differs (one HDMI, two USB-C, no USB-A, 10GbE moved to an IX connector) - use the table in 3.2 as the reference.

![Figure 3-1 V1.0 prototype, front panel (left) and rear panel (right)](assets/img/io-y903-panels.jpg)

### 3.2 Interface definition

Table 3-1 Panel interfaces

| Area | Interface | Qty | Note |
|---|---|---|---|
| Main interface side | 10GbE | 1 | MGBE0, Hirose IX industrial connector |
| Main interface side | 1GbE RJ45 | 4 | WX1860AL4, PTP capable, PoE optional |
| Main interface side | HDMI 2.0b | 1 | Vertical standard connector, up to 4K 60 fps |
| Main interface side | USB 3.2 Gen2 Type-C | 2 | Vertical 28-pin, data and debug |
| Main interface side | Power | 1 | Molex 430450600, 2PWR + 2GND + 1ACC |
| Vehicle side | GMSL2 FAKRA | 12 | 3 groups of 4 channels |
| Vehicle side | Automotive Ethernet HSD | 4 | Optional configuration |
| Vehicle side | CAN FD terminal | 4 | T5000: SOC 2 + MCU 2; T4000: MCU 2 |
| Debug side | Debug serial port | 1 | CH342 to USB-C, ttyACM0, 115200 8N1 |
| Debug side | Button | 3 | Power / Recovery / Reset |

Table 3-2 Power connector definition (Molex 430450600)

| Pin | Definition | Note |
|---|---|---|
| 1 | PWR | Main supply positive |
| 2 | PWR | Main supply positive (parallel) |
| 3 | GND | Power ground |
| 4 | GND | Power ground (parallel) |
| 5 | ACC | Ignition / enable signal, active high |

### 3.3 Indicators

Table 3-3 Indicator states

| Indicator | Color | State | Meaning |
|---|---|---|---|
| PWR | Green | Solid | Main supply OK |
| PWR | Green | Blinking | Input undervoltage or ACC not enabled |
| SYS | Blue | Solid | Boot complete |
| SYS | Blue | Slow blink | Booting or upgrading |
| NET | Green | Blinking | Traffic on the port |
| ERR | Red | Solid | Self-test failed, see Chapter 9 |

### 3.4 Dimensions and mounting

The unit measures 220 mm × 136 mm × 80 mm (L × W × H) and has four M4 through-holes on the bottom, supporting DIN rail, wall mount and bracket mounting. Leave 30 mm clearance at both the air inlet and the outlet; the airflow path is front intake and side exhaust.

### 3.5 Thermal dissipation

Cooling is active: two 6030 PWM fans intake and one 4010 PWM fan exhaust, running at 5000 rpm, with noise below 45 dB at 1 m under full load. The Thor module contacts a copper-base heatsink through thermal interface material; the contact surface flatness must be 0.05 mm.

## 4 Getting Started

### 4.1 Packing list

Table 4-1 Packing list

| No. | Item | Qty | Note |
|---|---|---|---|
| 1 | Y903 unit | 1 | Model on the label |
| 2 | Power harness | 1 | Mates with Molex 430450600 |
| 3 | M4 × 12 screws | 4 | Hex socket |
| 4 | Quick start card | 1 | Default account and first login |
| 5 | Certificate of conformity | 1 | Serial number and build date |

### 4.2 Installation and wiring

1. Disconnect vehicle power and confirm the PWR indicator is off.
2. Mount the unit per 3.4 at 1.2 N·m.
3. Connect the GMSL2 cameras and tighten the FAKRA connectors until they click.
4. Connect the 10GbE and 1GbE cables; the IX connector and RJ45 are not interchangeable.
5. Connect the CAN FD and automotive Ethernet harnesses.
6. Connect power and ACC: GND first, then PWR, then ACC.
7. Check the harness for shorts before applying power.

> [!WARNING]
> Caution: the power connector is 2PWR + 2GND + 1ACC and is not compatible with the V1.0 3PWR + 3GND layout. Using a V1.0 harness will disable ACC or backfeed the supply.

### 4.3 Power-up and first login

1. With ACC high, PWR turns solid and SYS blinks slowly.
2. Boot takes about 60 s; SYS solid means boot is complete.
3. Log in over the debug serial port (ttyACM0, 115200 8N1) or the display output.
4. Change the default password at first login, and set the hostname and time zone.

```bash
sudo picocom -b 115200 /dev/ttyACM0
```

### 4.4 Self-test

Table 4-2 Self-test items

| Item | Method | Pass criteria |
|---|---|---|
| Supply | Read input voltage | 9 V ~ 54 V (V1.1 prototype limited per Appendix E-2) |
| Temperature | Read junction and case temperature | Junction below 100 °C after 30 min at full load |
| Camera | `gmsl_status` | All 12 channels locked |
| 10GbE | Read link rate | See Appendix E-1; not accepted on the prototype |
| 1GbE | `ethtool ethX` | All 4 ports at 1000 Mb/s |
| Storage | `df -h` | More than 20 % free |

## 5 Configuration and Use

### 5.1 System and JetPack

The unit ships with NVIDIA JetPack 7.x (Thor only). Before upgrading, confirm that the target version matches the module model; the BSPs for T5000 and T4000 are not interchangeable.

### 5.2 Network configuration

The 10GbE port is MGBE0, uses a Hirose IX connector, and does not support Wake-on-LAN. The 1GbE ports are four WX1860 controllers with PTP hardware clock support; PoE is an optional module (requires a separate board and thermal solution).

```bash
ip link show
sudo ethtool eth0 | grep Speed
```

### 5.3 Camera connection

The 12 GMSL2 channels are deserialized by three MAX96712 devices, and I2C is expanded to four buses through a TCA9546. The cameras accept TSC and MCU synchronization inputs; multi-camera synchronization accuracy is subject to measurement.

### 5.4 CAN and serial ports

CAN FD runs at up to 5 Mbps. On T5000, two ports are on the SoC side and two on the MCU side, four in total; T4000 has only the two MCU-side ports. Serial ports are RS485 × 1 on the SoC side, plus RS485 × 2 and RS232 × 1 on the MCU side.

### 5.5 Isolated GPIO

The isolated IO provides two inputs and two outputs, with a selectable 3.3 V / 5 V level. Compared with V1.0, ACC and MCU_PPS2 have been removed and replaced by 5 V and 12 V power outputs.

### 5.6 Time synchronization

The unit supports one PPS input and one PPS output (driven by the MCU), and PTP / gPTP network time synchronization. Positioning is GPS-based with optional dual-band RTK (U-Blox F9K); in RTK mode the accuracy is better than 1 cm (open sky).

### 5.7 Power modes and fan

Table 5-1 Power modes

| Module | Mode | Module power | Applicable conditions |
|---|---|---|---|
| T5000 | 70 W | 70 W | Normal temperature, medium load |
| T5000 | 90 W | 90 W | Typical full load |
| T5000 | 120 W | 120 W | High-load inference, forced air cooling required |
| T5000 | MAXN | Up to 130 W | Short-term peaks, not recommended long term |
| T4000 | 70 W | 70 W | Default mode |
| T4000 | MAXN | Up to 90 W | Peak inference |

Fan speed adjusts automatically with junction temperature: the fan runs at full speed above 90 °C junction temperature, and thermal throttling is triggered above 105 °C.

## 6 Integration

### 6.1 Storage

M.2 Key M 2280 supports PCIe Gen5 x4 NVMe through the module's PCIe C5 controller (x4 mode; per the NVIDIA datasheet, C5 is available only when C4 is unused). It can serve as the system drive or a data drive; a separate partition is recommended for data.

### 6.2 Wireless and cellular

M.2 Key E 2230 supports WiFi 6/7 and BT 5.2; M.2 Key B 3052 supports 4G/5G modules, with a Nano SIM socket and eSIM support.

### 6.3 IMU and secure element

The board carries a Bosch BMI088 IMU on I2C, plus an SOP8 secure element used for licensing and identity authentication.

### 6.4 Development interfaces

Table 6-1 Development interfaces

| Interface | Form | Description |
|---|---|---|
| MCU debug | CH342 to USB-C | ttyACM0, 115200 8N1 |
| MCU and Thor | SPI + UART + GPIO | SPI uses a dedicated protocol |
| MCU upgrade | ST-LINK J136 header | Next to the board-edge locating hole |
| System debug | Ethernet + SSH | Root remote login is disabled by default |

## 7 Typical solutions

### 7.1 Multi-camera perception

The 12 cameras are connected over GMSL2 and decoded by the Thor hardware decoder; inference threads pull frames round-robin. Assign cameras of the same scene to one inference instance to reduce model switching overhead.

### 7.2 Vehicle-road cooperation

In a roadside cabinet deployment, the 10GbE port connects to the roadside switch and the 1GbE ports to the local commissioning network. The GPS module provides PPS and UTC time, and the unit acts as a regional time source for downstream devices.

## 8 Maintenance and Upgrades

### 8.1 JetPack Upgrade

Back up the NVMe data before upgrading and confirm that the BSP matches the module model. The upgrade takes about 20 min, and power must not be interrupted during the process.

### 8.2 MCU Firmware Upgrade

The MCU firmware is upgraded through ST-LINK (J136) or the on-board CH342 serial port. After the upgrade, re-verify the CAN and GPIO functions.

### 8.3 Logs and Diagnostics

System logs are retained for 7 days and application logs for 30 days. The diagnostic bundle contains logs, configuration and hardware status; account information is redacted before export.

### 8.4 RMA

Export a diagnostic bundle and record the serial number before returning a unit. The unit contains no user-serviceable parts; opening the enclosure voids the warranty.

## 9 Troubleshooting

Table 9-1 Fault reference

| Symptom | Likely cause | Action |
|---|---|---|
| PWR off | Power polarity reversed or ACC not enabled | Measure the terminal voltage and confirm ACC is high |
| SYS blinking slowly | System image corrupted | Re-flash JetPack |
| No camera image | GMSL link not locked | Check the FAKRA connector and camera power |
| 10GbE port link training fails | MGBE path not accepted yet (Appendix E-1) | Verify through the GbE port and wait for the fix |
| GbE port packet loss | Cable or peer negotiation problem | Replace the cable, confirm 1000 Mb/s full duplex |
| Fan stays at high speed | Junction temperature too high or airflow blocked | Clean the air intake and confirm the ambient temperature |
| Thermal throttling | Ambient above 55 °C or poor heatsink contact | Improve airflow and check the thermal interface material |

## 10 Specifications

### 10.1 Electrical and Environmental

Table 10-1 Electrical and environmental parameters

| Parameter | Min | Typical | Max | Unit |
|---|---:|---:|---:|---|
| Input voltage | 9 | 24 | 54 | V DC |
| Unit power consumption | 60 | 90 | 140 | W |
| Operating temperature | -20 | 25 | 55 | °C |
| Storage temperature | -40 | — | 85 | °C |
| Relative humidity | 5 | — | 95 | % (non-condensing) |

> [!WARNING]
> Caution: the input-stage devices of the V1.1 prototype have not been redesigned for higher voltage, and 48 V and 54 V operating conditions have not been verified. Restrict use according to Appendix E-2 until mass production.

### 10.2 Mechanical

Table 10-2 Mechanical parameters

| Parameter | Value | Note |
|---|---|---|
| Dimensions | 220 mm × 136 mm × 80 mm | Excluding connectors and antennas |
| Enclosure | Aluminium alloy 6063-T5, 2 ~ 3 mm | Black anodised |
| Mounting | 4 × M4 through holes | Bottom mounting, rail or wall |
| Ingress protection | IP40 (carrier board) / IP54 (unit target) | Target value for the unit |
| Weight | approx. 2.8 kg | Including heatsink, excluding harness |

### 10.3 Certification Status

Table 10-3 Certification status

| Item | Standard | Status |
|---|---|---|
| EMC | EN 55032 Class A | Under test |
| ESD | IEC 61000-4-2 Level 4 | Under test |
| Hazardous substances | RoHS 2.0 | Compliant |
| Transport | ISTA 2A | Under test |

## Appendix A Glossary

Table A-1 Terms

| Term | Full name | Note |
|---|---|---|
| GMSL2 | Gigabit Multimedia Serial Link 2 | Automotive video serial link |
| TSC | Time Stamp Counter | Camera timestamp counter |
| MGBE | Multi-Gigabit Ethernet | Multi-gigabit Ethernet built into the Thor module |
| RTK | Real-Time Kinematic | Carrier-phase differential positioning |
| PoE | Power over Ethernet | Power over Ethernet |

## Appendix B Ordering Information

Table B-1 Ordering information

| Model | Configuration | Standard accessories |
|---|---|---|
| Y903-T5000 | Thor T5000 / 128 GB | Power harness, M4 screws, quick start card |
| Y903-T4000 | Thor T4000 / 64 GB | Same as above |

## Appendix C Safety and Compliance

Installation, use and maintenance of the unit must be performed by qualified personnel. Hot-plugging the GMSL2 and power connectors may damage the interface circuits; always disconnect power before working on them.

The heatsink and enclosure reach high temperatures during operation; disconnect power and let the unit cool before touching it. Dispose of the unit according to local electronic waste regulations.

## Appendix D Revision History

Table D-1 Revision history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-11 | First release, for the V1.0 prototype |
| 1.1.0 | 2026-12 | Interfaces updated per V1.1: HDMI 2→1, USB 4→2 (vertical Type-C), power connector changed to Molex 430450600, PPS OUT 2→1, CAN FD split by model; Appendix E added |

## Appendix E Known Limitations of the Prototype (V1.1)

> [!WARNING]
> Caution: this appendix lists items that are not yet closed for the V1.1 prototype. Until an item is closed, do not promise the corresponding capability to customers and do not use it in bid responses.

Table E-1 Open items

| No. | Item | Status | External wording | Owner |
|---|---|---|---|---|
| E-1 | 10GbE link | The only 10GbE path is MGBE/AQR113C; link training failed in V1.0 testing and has not been verified on V1.1 | Do not promise 10G availability; write only "10GbE port (link training under verification)" | Hardware |
| E-2 | Input voltage rating | Specified 9 V ~ 54 V, but the input TVS and DC-DC are unchanged and there is no margin above 48 V | Use in 12 V / 24 V systems; 48 V systems pending redesign | Hardware |
| E-3 | Panel and structure | The mechanical table still specifies 2 × 10GbE and USB-A × 2, which does not match the interface design | Chapter 3 of this manual prevails; the mechanical drawing is pending | Mechanical |
| E-4 | SIM card slot interference | Pin interference between the SIM and the T card was recorded in V1.0, and no layout change is seen in V1.1 | Confirm before using both cards at the same time | Hardware |
| E-5 | CAN FD split | T5000 has 4 channels; T4000 has only 2 on the MCU side | Annotate per model; do not make a blanket promise | Product |
| E-6 | 30Pin connector pitch | Declared as 1.25 mm; the two model versions share the same part, and the actual pitch is to be confirmed | Confirm before harness prototyping | Hardware |
