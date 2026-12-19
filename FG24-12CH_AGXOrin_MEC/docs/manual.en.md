# FG24-12CH Twelve-Channel GMSL Deserializer Board

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

## 1 About This Manual

This manual describes the installation, power-up, link bring-up and maintenance of FG24-12CH. It applies to the current hardware revision and the shipped software package. Host-side Jetson configuration is also governed by NVIDIA documentation.

### 1.1 Scope

This manual covers FG24-12CH, with board marking FG_12CH, for Jetson AGX Orin Devkit. The board provides 12 GMSL camera inputs with 2 × ADI MAX9296A + 2 × ADI MAX96724.

Table 1-1 Applicable model and revision

| Item | Value |
|---|---|
| Model | FG24-12CH |
| Board marking | FG_12CH |
| Host platform | Jetson AGX Orin Devkit |
| Camera channels | 12 GMSL2/1 |
| MIPI output | 4 × 4-lane MIPI CSI-2 v1.3 (16 lanes total) |

### 1.2 Intended Readers

Table 1-2 Readers and recommended chapters

| Reader | Focus | Chapters |
|---|---|---|
| Hardware engineer | Power, connectors, mounting, harness | 2, 4, 7 |
| System integrator | Host interface, drivers, device nodes, sync | 5, 6, 7 |
| Field engineer | Power-up checks, link status, troubleshooting | 5, 6, 9 |
| Sales and procurement | Specifications, model differences | 3, 10 and Appendix B |

### 1.3 Conventions

The manual uses three labels:

> [!CAUTION]
> Warning: can cause personal injury or irreversible equipment damage. Disconnect power and confirm site safety before proceeding.

> [!WARNING]
> Caution: can cause abnormal operation, data loss or acceptance failure. Confirm prerequisites before proceeding.

> [!NOTE]
> Note: additional explanation or cross-reference. Skipping it does not affect operation.

Units: a half-width space is used between a value and its unit (12 V, 4 A); temperature is written as -20 °C ~ +50 °C; Gbps means bit/s and GB means Byte; pin names and commands use monospace.

### 1.4 Related Documents

Table 1-3 Related documents

| Document | Purpose | Source |
|---|---|---|
| FG24-12CH datasheet (JAI-DS-FG24-12CH) | Selection and quotation | Same directory as this manual |
| NVIDIA Jetson Orin datasheet (DS-10712-001 / DS-11105-001) | Host interface and module limits | NVIDIA website |
| Host BSP and camera driver guide | Device tree, drivers, device nodes | Host software package |
| Camera module datasheet | Power, cable and trigger timing | Camera vendor |

## 2 Safety and Compliance

### 2.1 Personal and ESD Safety

1. Wear ESD-safe clothing, gloves or a wrist strap before handling the board.
2. Remove watches, rings and other conductive objects.
3. Do not plug or unplug FAKRA coax, 22-pin ZIF or 120-pin connectors while powered.
4. Disconnect external power and leave the area if smoke, odor or abnormal heat occurs.

### 2.2 Power and PoC Safety

The board is powered from an external DC supply, 12 V ~ 24 V DC, 4 A max. Camera power is provided by the onboard PoC circuit; PoC output: 12 V @ 1 A max (confirm version with sales). PoC current is a supply capability limit, not the actual camera consumption. Size the system supply for camera modules, cable length and the number of active channels.

> [!WARNING]
> Caution: do not exceed 24 V and do not use a non-shipped power cable without confirming pinout. PoC output is only for compatible GMSL cameras; do not short it or connect non-PoC equipment.

> [!CAUTION]
> Warning: do not hot-plug camera coax. Inrush current can damage the PoC branch or camera connector.

Table 2-1 Safety labels

| Label | Meaning | Typical use |
|---|---|---|
| Warning | Possible equipment damage or personal injury | Hot-plug, wrong supply |
| Caution | Abnormal operation or acceptance failure | Long cable, poor ground, over-temperature |
| Note | Additional information | Node naming, log location |

### 2.3 Environment and Thermal

The operating temperature is -20 °C ~ +50 °C, with 5 % ~ 95 % relative humidity (non-condensing). Keep airflow around the board and avoid blocking components with enclosures, harnesses or heatsinks. Long-term operation at high temperature reduces the life of the deserializer and PoC devices.

Table 2-2 Environment and power limits

| Item | Limit |
|---|---|
| Operating temperature | -20 °C ~ +50 °C |
| Relative humidity | 5 % ~ 95 %, non-condensing |
| Input voltage | 12 V ~ 24 V DC |
| PoC load | Within 12 V @ 1 A max (confirm version with sales) |

### 2.4 Certification and Compliance

EMC, safety and environmental statements in this manual are design targets, not third-party certification conclusions. For tenders, customs or customer certificate requests, confirm the current model, batch and certificate validity with sales. Do not claim CE, FCC, RoHS or REACH compliance without a written certificate.

## 3 Product Overview

### 3.1 Positioning

FG24-12CH is a GMSL deserializer board that brings camera video, control and power from remote GMSL modules into a Jetson host. This model targets 12-camera AGX Orin platforms. It has twelve single-ended FAKRA ports and a 12 V PoC supply rated up to 12 V @ 1 A; verify camera power and cable drop in the target system.

### 3.2 System Architecture

The system connection is shown in Figure 3-1. Each camera connects through a 50 ohm coaxial cable and FAKRA connector to the deserializer. The deserializer converts video to MIPI CSI-2 for the Jetson host. An external supply powers both the board and the PoC circuit.

![Figure 3-1 System architecture](assets/img/arch-gmsl.svg)

### 3.3 Key Features

Table 3-1 Key features

| No. | Feature | Description |
|---|---|---|
| 1 | 12-ch | Twelve GMSL2 camera inputs, backward compatible with GMSL1 rates. |
| 2 | Modules | Supports 100+ RGB and RGBD GMSL modules. |
| 3 | Tunnel | Tunnel mode forwards original CSI-2 packets and CRC. |
| 4 | 120-pin | 120-pin connector carries four 4-lane CSI-2 groups. |
| 5 | AGX TSC | External trigger, AGX TSC trigger and timestamp capture. |
| 6 | 33 m | Up to 33 m reach with RG58 coax. |

### 3.4 Typical Applications

Table 3-2 Typical applications

| Scenario | Typical use | Considerations |
|---|---|---|
| Robotics | Multi-camera surround, depth and RGB | Harness length, sync, PoC power |
| Unmanned vehicles | Surround and cabin monitoring | Wide input, connector locking, mounting |
| Unmanned vessels | Long-distance video capture | Cable protection, humidity, grounding |
| Security | Multi-camera host aggregation | Device nodes, frame rate, bandwidth |

### 3.5 Model Differences and Limits

- This model targets Jetson AGX Orin Devkit; do not use it on another host without checking connectors, CSI lanes and drivers.
- An external 12 V ~ 24 V DC supply is required for camera PoC. Connecting only the host connector does not power the cameras.
- The usable camera count is limited by host CSI ports, deserializer configuration and the software compatibility list.
- GMSL2 and GMSL1 cameras are supported; rate and resolution depend on the camera module and driver configuration.
- Supports 100+ RGB and RGBD GMSL camera modules and up to 33 m reach with RG58 coax.
- AGX Orin models support AGX TSC trigger and timestamp capture with the matching BSP / driver release.
- Supports GMSL Tunnel (CSI-2 forwarding) mode; serializer and deserializer must use the same mode.


## 4 Hardware

### 4.1 Board Layout

Figure 4-1 shows the board layout. Connectors, power and trigger headers are at the board edge. Confirm the silkscreen before connecting coax.

![Figure 4-1 FG24-12CH board top view](assets/img/device-fg24-12ch.jpg)

### 4.2 Interfaces and Silkscreen

Table 4-1 Connector locations and functions

| Marking | Function | Connector and notes |
|---|---|---|
| J1 | 电源输入 | 4-pin，12 V ~ 24 V DC |
| J2 ~ J13 | GMSL 相机输入 | 12 × 单端立式 FAKRA，CAM0 ~ CAM11 |
| J15 | 外部触发与同步 | 2 × 3P，MAX1 ~ MAX4 CSI_SYNC |
| J14 | 主机高密接口 | 120-pin 高密度连接器，4 × 4-Lane |

### 4.3 Power Input

The power input is 12 V ~ 24 V DC, 4 A max. Align Pin 1 with the board marking and verify polarity and voltage with a multimeter before connecting.

Table 4-2 Power input pins

| Pin | Signal |
|---|---|
| 1 | 12 V ~ 24 V; 2: GND; 3: 12 V ~ 24 V; 4: GND |

### 4.4 Trigger and Synchronization

The external trigger header is J15, 2 × 3P, with 1.8 V GPIO levels. Use it for multi-camera exposure sync or external event marking. Leave unused pins open.

Table 4-3 Trigger header pins

| Pin | Signal |
|---|---|
| 1 | MAX3_CSI_SYNC |
| 2 | MAX4_CSI_SYNC |
| 3 | MAX1_CSI_SYNC |
| 4 | MAX2_CSI_SYNC |
| 5 | MAX_ALL_CAM_SYNC_C |
| 6 | GND |

AGX Orin models also accept an AGX TSC trigger in addition to the external trigger input and capture a timestamp associated with each camera frame. Availability depends on the host BSP / driver release; confirm the complete version before integration.

### 4.5 Channel Mapping

Table 4-4 Camera channel mapping

| Camera | FAKRA marking | Deserializer port |
|---|---|---|
| CAM0 | J8 | MAX1_SIOA |
| CAM1 | J9 | MAX1_SIOB |
| CAM2 | J10 | MAX1_SIOC |
| CAM3 | J11 | MAX1_SIOD |
| CAM4 | J2 | MAX3_SIOA |
| CAM5 | J3 | MAX3_SIOB |
| CAM6 | J4 | MAX3_SIOC |
| CAM7 | J5 | MAX3_SIOD |
| CAM8 | J12 | MAX4_SIOA |
| CAM9 | J13 | MAX4_SIOB |
| CAM10 | J6 | MAX4_SIOC |
| CAM11 | J7 | MAX4_SIOD |

Channel numbers follow the board marking and driver configuration. A single camera may expose multiple video nodes (for example depth and RGB); use the actual enumeration.

### 4.6 PoC and Cabling

Table 4-5 PoC and cabling

| Item | Description |
|---|---|
| PoC output | 12 V @ 1 A max (confirm version with sales) |
| Power control | Software switch in the host driver; connect coax while unpowered |
| Coax | 50 ohm, FAKRA according to the camera side |
| Cable length | 16 m general use; up to 33 m with RG58 coax (subject to validation) |
| Protection | Avoid sharp bends and keep away from heat and moving parts |

### 4.7 Mounting and Thermal

1. Secure the board through the mounting holes; prevent metal parts from shorting the PCB bottom.
2. Keep at least 20 mm clearance around the board for natural convection; validate sealed enclosures at temperature.
3. Leave a bend radius for FAKRA cables so cable weight does not load the connector.
4. Ground the system as required; do not use the board mounting holes as the only high-current return path for cameras.

## 5 Quick Start

### 5.1 Unpacking

Table 5-1 Package contents

| Item | Qty | Notes |
|---|---|---|
| GMSL deserializer board | 1 | Board marking FG_12CH |
| Documentation | 1 set | Datasheet and user manual |
| ESD bag | 1 | For transport and storage |
| Power and coax cables | By configuration | Per ordering information and packing list |

### 5.2 Prerequisites

- The host has the JetPack / L4T release and BSP matching the module.
- The host CSI interface and camera driver for 4 × 4-lane MIPI CSI-2 v1.3 (16 lanes total) are enabled.
- The external supply is 12 V ~ 24 V and can deliver 12 V ~ 24 V DC, 4 A max.
- Camera modules and cables meet the GMSL link requirements and connectors are locked.

### 5.3 Wiring and Power-Up

1. Disconnect external power and confirm board and host are unpowered.
2. Install the board on the matching host connector; seat and lock the 120-pin connector or confirm Pin 1 on the 22-pin ZIF cable.
3. Connect the FAKRA coax; confirm the latch by a light pull.
4. Connect the external 12 V ~ 24 V DC supply but keep PoC off.
5. Power the host, wait for boot, enable PoC from the driver, then check link status.

### 5.4 Minimum Verification

Log in to the host and run:

```bash
# List video nodes
ls -l /dev/video*
# List V4L2 devices
v4l2-ctl --list-devices
# Inspect the media graph
media-ctl -p -d /dev/media0
# Inspect driver logs
dmesg | grep -Ei 'max96712|max96724|max9296|max96792|gmsl'
```

Pass criteria: video nodes match the connected cameras; the media graph shows CSI-to-camera links; dmesg has no probe, link-lock or CSI errors.

### 5.5 First-Power Failure Checks

Table 5-2 First-power checks

| Symptom | First check | Action |
|---|---|---|
| No video nodes | Board detection, driver load | Check connectors, dmesg and BSP |
| Camera has no power | External supply, PoC switch, cable | Measure PoC output and camera load |
| Nodes present but no image | Camera model, rate, device tree | Check compatibility list and link settings |
| Only some cameras | Channel mapping, PoC current | Test channels one by one and record Lock / Err |

## 6 Configuration and Use

### 6.1 Host Software

The host requires the matching JetPack / L4T release, kernel GMSL driver and camera configuration. FG24-12CH has no standalone application firmware; deserializer settings come from the host driver and device tree. Check the camera compatibility list and this manual before upgrading the BSP.

### 6.2 Device Enumeration

Table 6-1 Common device checks and commands

| Check | Command | Expected |
|---|---|---|
| Video nodes | `ls -l /dev/video*` | Node count matches camera configuration |
| V4L2 devices | `v4l2-ctl --list-devices` | Camera device appears |
| Media graph | `media-ctl -p -d /dev/media0` | CSI-to-camera links are complete |
| Kernel log | `dmesg` | No probe failures |

### 6.3 Driver and Device Tree

The device tree must describe host CSI ports, deserializer nodes, I2C buses, reset and power-down pins. Node names and properties vary by BSP; back up before editing and stay aligned with the shipped software package. Do not copy device-tree fragments from another board.

### 6.4 Multi-Camera Synchronization

Feed the external sync signal into the trigger header in Table 4-3 at 1.8 V GPIO levels. The source must have adequate drive strength; use shielded cable in noisy or long runs and match the series resistor at the source. Timing follows the camera module and host GPIO configuration.

AGX Orin models can select AGX TSC as the trigger source in addition to an external trigger. After enabling it, read the V4L2 frame timestamp on the host and record the TSC count to verify synchronization. Trigger source, polarity and timestamp enable are configured by the host driver.

### 6.5 PoC Control

Power-up order: host, driver load, PoC on, link check. Power down in reverse order. Do not repeatedly enable PoC with no camera or a shorted cable. If the driver or system log reports PoC protection, disconnect power and inspect the cable first.

### 6.6 Camera Compatibility

Table 6-2 Validated image sensors

| Vendor | Models |
|---|---|
| Sony | ISX019 / IMX390 / ISX021 / ISX031 / IMX490 / IMX728 |
| Onsemi | AR0233 / AR0820 / AR0144 / AR0147 |
| OmniVision | OX01FC / OV2311 / OV2775 / OX03C / OX08BC / OX05BC |

This model supports 100+ RGB and RGBD GMSL camera modules. Compatibility depends on the actual camera firmware, lens, cable and host software release. Table 6-2 lists validated sensor leads, not a guarantee for every module combination.

## 7 Integration

### 7.1 Host Interface

The host interface is 1 × 120-pin high-density (4 × 4-lane); MIPI output is 4 × 4-lane MIPI CSI-2 v1.3 (16 lanes total). Connector pinout, CSI port mapping and lane count must match the host devkit and board configuration.

AGX Orin models can also use AGX TSC as the synchronization trigger source and capture frame timestamps through the host driver.

This model supports Pixel and Tunnel (CSI-2 forwarding) modes. The serializer and deserializer must be configured to the same mode. Tunnel mode preserves the original CSI-2 header, trailer and CRC and does not perform pixel-format conversion.

### 7.2 Cables and Connectors

Table 7-1 Cables and connectors

| Item | Recommendation |
|---|---|
| Camera cable | 50 ohm coax; FAKRA connector latched |
| Host cable | 22-pin ZIF or 120-pin high-density; confirm Pin 1 |
| Power cable | 12 V ~ 24 V DC, current capacity per 12 V ~ 24 V DC, 4 A max |
| Cable fixing | Use ties or clips; avoid pulling on connectors |

### 7.3 Multi-Camera Synchronization

Sync requires three conditions: the camera supports external trigger; the trigger meets 1.8 V; and the driver is configured for the trigger source and exposure timing. Verify the trigger with an oscilloscope before enabling sync, rather than judging from images.

AGX Orin models can also use AGX TSC as the synchronization trigger source and capture frame timestamps through the host driver.

### 7.4 Bandwidth Calculation

Estimate raw pixel bandwidth as:

```
Channel bandwidth = width × height × frame rate × bits per pixel
Total bandwidth = channel bandwidth × camera count
```

For four 1920 × 1080, 30 fps, 12-bit cameras:

```
4 × 1920 × 1080 × 30 × 12 ≈ 2.99 Gbit/s
```

This is raw pixel bandwidth and excludes CSI protocol overhead. Keep total bandwidth below the available host CSI bandwidth with at least 20 % margin, and check lane rate and cable length.

### 7.5 Integration Checklist

- Host BSP, driver and camera module versions match.
- CSI lanes, I2C buses and device-tree nodes match the board.
- Each camera has a distinct, identifiable video node.
- PoC voltage matches the camera and total current stays within the supply.
- Trigger level and timing are verified for multi-camera sync.
- Mounting, grounding, thermal design and cable bend radius are checked.

## 8 Maintenance and Upgrade

### 8.1 Version Management

Record the board marking, host BSP, camera driver and camera module versions. FG24-12CH has no standalone application firmware; deserializer configuration ships with the host BSP and camera driver. Back up the device tree and camera configuration before upgrading, and repeat Section 5.4 afterward.

### 8.2 Logs and Diagnostics

Keep dmesg, media-link output and device-node lists. For link issues, also record camera model, cable length, supply voltage, PoC state and trigger configuration.

### 8.3 Maintenance and Cleaning

Table 8-1 Maintenance intervals

| Interval | Item | Criterion |
|---|---|---|
| Before installation | Appearance, connectors, mounting holes | No damage or short; screws tight |
| Every 3 months | Cables, mounting, thermal | No looseness, damage or dust blockage |
| After each upgrade | Device nodes, link, frame rate | Meets Section 5.4 criteria |
| After repair | All channels | Every camera channel produces video |

Disconnect power before cleaning. Use dry compressed air or an ESD brush; do not spray liquid cleaner on the board.

### 8.4 RMA

For RMA, provide model, board marking, symptom, reproduction steps, host BSP version and camera model. Pack the board in an ESD bag with the failure description and steps already tried.

## 9 Troubleshooting

### 9.1 Layered Sequence

Follow power, connector, link lock, driver enumeration, then CSI and application. Change one variable at a time and record Lock / Err status and log changes.

### 9.2 Common Failures

Table 9-1 Troubleshooting

| Symptom | Possible cause | Action |
|---|---|---|
| No camera device | Board not detected, driver not loaded | Check connectors, dmesg and BSP |
| No PoC voltage | External supply off, PoC off | Measure input and PoC; check software switch |
| One channel has no image | Coax, camera or channel mapping | Swap cable and camera, test per channel |
| Repeated link-lock failures | Long cable, loose connector, low power | Shorten cable; check PoC drop and current |
| Cameras drop under load | Aggregate bandwidth or power limit | Reduce frame rate / resolution; check supply and CSI bandwidth |
| Trigger has no effect | Level, pin or driver configuration | Measure trigger; check Table 4-3 |
| TSC trigger has no effect | TSC trigger source not enabled in BSP / driver | Check host BSP, driver trigger source and timestamp enable |
| No image in Tunnel mode | Serializer and deserializer modes differ | Set both ends to Pixel or Tunnel mode |
| Corrupted image | Shielding, ground or lane setting | Check cable, ground and MIPI configuration |
| Failure after warm-up | Insufficient cooling | Increase airflow; remove obstructions |

### 9.3 Information to Provide

Include board model and marking, camera model, cable length, input voltage, PoC state, dmesg, media-ctl -p output, trigger configuration and photos.

## 10 Specifications

### 10.1 Electrical

Table 10-1 Electrical specifications

| Item | Value |
|---|---|
| Input voltage | 12 V ~ 24 V DC |
| Input current | Per 12 V ~ 24 V DC, 4 A max |
| PoC output | 12 V @ 1 A max (confirm version with sales) |
| Trigger level | 1.8 V |
| Supply protection | Onboard over-voltage, over-current and short-circuit protection |

### 10.2 Link and Video

Table 10-2 Link specifications

| Item | Value |
|---|---|
| Deserializer | 2 × ADI MAX9296A + 2 × ADI MAX96724 |
| Camera inputs | 12 GMSL2/1; 100+ RGB / RGBD modules |
| Long reach | Up to 33 m (RG58 coax) |

| Host interface | 1 × 120-pin high-density (4 × 4-lane) |
| MIPI output | 4 × 4-lane MIPI CSI-2 v1.3 (16 lanes total) |
| Camera connector | 12 × single-ended vertical FAKRA |
| Trigger connector | J15, 2 × 3P |
| Trigger and timestamp | External trigger / AGX TSC / timestamp capture |
| Transfer mode | Pixel / Tunnel (CSI-2 forwarding) |

### 10.3 Mechanical and Environment

Table 10-3 Mechanical and environmental specifications

| Item | Value |
|---|---|
| Dimensions | 104 mm × 74 mm (PCB) |
| Weight | 50 g |
| Operating temperature | -20 °C ~ +50 °C |
| Relative humidity | 5 % ~ 95 %, non-condensing |

### 10.4 Certification and Limits

Certification status follows the shipped documents and certificates confirmed by sales. Electrical, mechanical and temperature values are design limits, not an acceptance conclusion for a specific enclosure. Validate operation outside the temperature, input-voltage or PoC limits.

## Appendix A Glossary

Table A-1 Glossary

| Term | Meaning |
|---|---|
| GMSL | Gigabit Multimedia Serial Link for camera video, control and power |
| Deserializer | Converts a GMSL serial link to MIPI CSI-2 |
| Serializer | Converts camera image, control and status to a GMSL link |
| PoC | Power over Coax; data and power on one coaxial cable |
| FAKRA | Automotive coaxial connector with mechanical latching |
| V4L2 | Linux video capture driver framework |
| MIPI CSI-2 | Host-side camera serial interface protocol |
| Trigger | External signal controlling camera exposure or capture timing |
| TSC | Time Stamp Counter, a counter signal used by AGX Orin for camera trigger and timestamp capture |
| Tunnel mode | GMSL CSI-2 forwarding mode that preserves the original header, trailer and CRC without pixel conversion |

## Appendix B Ordering Information

Table B-1 Ordering information

| Model | Description |
|---|---|
| FG24-12CH | Twelve-channel GMSL deserializer board with single-ended FAKRA inputs |

Cables, power adapters and camera modules are ordered per project. The packing list in the contract prevails.

## Appendix C Revision History

Table C-1 Revision history

| Version | Date | Change |
|---|---|---|
| V1.5.0 | 2026-12 | Operating temperature unified to -20 °C ~ +50 °C; input power unified to 12 V ~ 24 V DC; PoC output remains model-specific |
| V1.4.0 | 2026-12 | product names and board markings stripped of version suffixes; datasheet unified to V1.0.0 |
| V1.3.0 | 2026-12 | Renamed to FG24-12CH; Added Tunnel mode support; Added 33 m (RG58) reach and 100+ RGB / RGBD module support |
| V1.2.1 | 2026-12 | Corrected serializer model names to MAX96705 / MAX96701 |
| V1.2.0 | 2026-12 | PoC output changed to 12 V @ 1 A max; AGX Orin models add AGX TSC trigger and timestamp capture |
| V1.1.0 | 2026-12 | Unified PoC output to 12 V across all models |
| V1.0.0 | 2026-12 | Rebuilt to the JAI product-document standard |
