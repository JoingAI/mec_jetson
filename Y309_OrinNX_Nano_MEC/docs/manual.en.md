# Y309 Edge AI Computing Unit

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

# Y309

## 1 About This Manual

This manual describes the interface definitions, installation, first boot and system configuration of the Y309 edge AI computing unit. The manual addresses the unit as a whole; for general operations of the SoM (Jetson Orin NX / Orin Nano) and JetPack, refer to the NVIDIA documentation as well.

### 1.1 Scope

This manual applies to the Y309 unit. Configurations differ only in the SoM model and memory capacity; the enclosure, interfaces and mounting are identical.

Table 1-1 Applicable configurations

| Configuration | SoM | Memory | AI performance (SUPER mode) |
|---|---|---|---|
| Y309-NX16 | Jetson Orin NX 16 GB | 16 GB | 157 TOPS |
| Y309-NX8 | Jetson Orin NX 8 GB | 8 GB | 117 TOPS |
| Y309-ON8 | Jetson Orin Nano 8 GB | 8 GB | 67 TOPS |
| Y309-ON4 | Jetson Orin Nano 4 GB | 4 GB | 34 TOPS |

The figures above are the SoM specifications published by NVIDIA (INT8 sparse). Measured values of the complete unit depend on thermal conditions and power mode; refer to the test report shipped with the unit.

### 1.2 Audience

Table 1-2 Readers and suggested chapters

| Reader | Focus | Suggested reading |
|---|---|---|
| Robotics integrator | Dimensions, power, camera connection, industrial IO | Chapters 3, 4, 6 |
| Autonomous driving data-acquisition engineer | GMSL cameras, trigger and synchronization, PTP | Chapters 5, 6 |
| Field installation engineer | Wiring, power-up, self-test, troubleshooting | Chapters 4, 9 |
| Purchasing and pre-sales | Configuration differences, parameter definitions, ordering | Chapters 2, 10 and Appendix B |

### 1.3 Documentation conventions

This manual uses three labels to mark content that needs particular attention:

> [!CAUTION]
> Warning: may cause personal injury or irreversible equipment damage. Disconnect power and confirm site safety before proceeding.

> [!WARNING]
> Caution: may cause malfunction, data loss or failed acceptance. Confirm the preconditions before proceeding.

> [!NOTE]
> Note: supplementary explanation or cross-reference. No action required.

Units and symbols: keep one half-width space between value and unit (for example 12 V, 800 mA); write temperature ranges as `-20 °C ~ +55 °C`; Gbps denotes bit rate and GB denotes Byte capacity; commands and register names use a monospace font.

### 1.4 Related documents

Table 1-3 Related documents

| Document ID | Title | Purpose |
|---|---|---|
| JAI-DS-Y309 | Y309 specification sheet | Selection and quoting |
| JAI-AN-Y309-GMSL | GMSL camera integration note | Camera selection and link tuning |
| JAI-AN-Y309-PTP | PTP time synchronization application note | Multi-unit time alignment and acceptance |
| — | NVIDIA Jetson Linux Developer Guide | Flashing, device tree and drivers |

## 2 Product Overview

### 2.1 Positioning

Y309 is an edge AI computing unit for robotics, low-speed autonomous driving and roadside perception. It integrates a Jetson Orin NX / Orin Nano SoM, 8 GMSL2 camera inputs, 4 independent Gigabit Ethernet ports and isolated industrial IO in a single all-metal enclosure, ships with Ubuntu and JetPack preinstalled, and runs as soon as power is applied.

The unit uses a wide input range and a bottom mounting bracket, so it can be fixed to a vehicle body, a robot arm base or a roadside cabinet. Cameras, network and industrial IO all face the front, so wiring does not require opening the enclosure.

### 2.2 System diagram

Figure 2-1 shows the unit composition and data flow. Cameras and sensors enter through GMSL2, Gigabit Ethernet and isolated IO; inference results are reported to the platform over 4G/5G, WiFi or Ethernet.

![Figure 2-1 System composition and data flow](assets/img/arch-y309.svg)

### 2.3 Configurations and selection

Choose the task type first, then the SoM: multi-stream parallel inference calls for Orin NX 16 GB; a single model with few cameras calls for Orin Nano 8 GB. Table 2-1 lists recommended configurations for common combinations.

Table 2-1 Selection guidance

| Scenario | Cameras | Model size | Recommended configuration | Note |
|---|---|---|---|---|
| Robot vision | 4 | Single model | Y309-ON8 | About 30 % compute headroom |
| Low-speed autonomous vehicle | 8 | Two models in parallel | Y309-NX16 | 8 × 1080p30 decoded simultaneously |
| V2X roadside | 2 ~ 4 | Detection + tracking | Y309-NX8 | Use CAN when an external radar is required |
| Data acquisition and replay | 8 | No inference | Y309-ON4 | Storage and bandwidth dominate |

### 2.4 Typical applications

- Robot vision and control: 8 cameras cover surround and manipulation views; isolated CAN connects directly to the chassis and the robot arm.
- Low-speed autonomous driving: multi-camera synchronized capture; PTP aligns the time base with the vehicle domain controller.
- V2X roadside perception: 4 network ports connect cameras, radar and the backhaul link; isolated IO drives traffic lights and barriers.
- Delivery robots and unmanned vessels: the wide input range suits battery supply, 4G/5G provides backhaul, and the body bracket mounts directly.

## 3 Hardware

### 3.1 Unit and interface layout

Y309 is an all-metal box-type unit: the top face carries the air intake and fan, the front face carries cameras, Ethernet, USB and display interfaces, the right side carries a 12-pin Phoenix terminal, and the side face carries 4 SMA antenna sockets. Figure 3-1 shows the unit appearance.

![Figure 3-1 Unit appearance (front interfaces and top fan)](assets/img/device-y309.jpg)

Figure 3-2 maps the front and side interface numbers, which correspond one-to-one to Table 3-1. On site, read the enclosure silkscreen first, then match the number; do not rely on position alone.

![Figure 3-2 Unit interface number reference](assets/img/io-y309.jpg)

### 3.2 Interface overview

Table 3-1 External interfaces

| No. | Label | Connector | Function | Note |
|---|---|---|---|---|
| 1 | `9V-36V` | 4-pin power terminal | Main power input | 12 V ~ 36 V DC, 3 A or more recommended |
| 2 | `PWR` / `WAN` | Indicators | Power / run status | See Table 3-8 |
| 3 | `LAN1` ~ `LAN4` | RJ45 | Gigabit Ethernet | Intel I210, PTP capable |
| 4 | `HDMI` | HDMI Type-A | Display output | 2.0, up to 4K 60 fps |
| 5 | `FLASH` | Type-C | System download | USB2.0, USB3.2 HOST compatible |
| 6 | `DEBUG` | Type-C | Debug console | USB2.0, 115200 8N1 |
| 7 | `TYPE-C` ×3 | Type-C | USB peripherals | USB3.2 / USB2.0, 5 V / 2 A |
| 8 | `AUDIO` | 3.5 mm | Audio output and MIC | Speaker output, MIC input supported |
| 9 | `CAM1` ~ `CAM8` | FAKRA coax | GMSL2 cameras | POC 800 mA, trigger input supported |
| 10 | Phoenix terminal | 12-pin, 3.5 mm | Isolated IO | RS485 ×2, CAN ×2, DI ×4, DO ×4 |
| 11 | `SMA` ×4 | SMA, outer thread inner bore | Antennas | Shared by 4G / 5G / WiFi |
| 12 | `RST` / `REC` | Buttons | Reset / recovery | Inside enclosure openings, requires a pin tool |

### 3.3 Power input

The unit is fed through the 4-pin power terminal and accepts 12 V ~ 36 V DC with reverse-polarity and overvoltage protection built in. Reverse polarity leaves the unit inoperative but undamaged; when the input exceeds the clamp voltage, the protection circuit cuts the output.

Table 3-2 Power specifications

| Parameter | Specification | Note |
|---|---|---|
| Input voltage | 12 V ~ 36 V DC | Continuous operating range |
| Recommended current | 3 A or more | Excluding cameras and USB peripherals |
| Protection | Reverse polarity, overvoltage cutoff | Self-recovering |
| Power-on | Auto power-on when powered | Software shutdown supported, MCU controlled |

Use copper conductors of 0.75 mm² or larger for the power cable; for runs longer than 3 m, select 1.5 mm² to reduce line loss and voltage drop.

### 3.4 USB and display

Table 3-3 USB and display interfaces

| Interface | Type | Purpose | Note |
|---|---|---|---|
| `FLASH` | Type-C | System flashing | Connect the host after entering Recovery |
| `DEBUG` | Type-C | Debug console | System logs and login |
| `TYPE-C` ×3 | Type-C | External keyboard, USB drive, camera | 5 V / 2 A per port |
| `HDMI` | HDMI 2.0 | Display output | Up to 4K 60 fps, vertical socket |

### 3.5 GMSL camera interfaces

The 8 FAKRA right-angle connectors support GMSL1 / GMSL2 cameras, provide 800 mA through POC inductors, accept external trigger input, and support coaxial cables up to 15 m. Output resolutions include 720p, 1080p, 4K and 8M.

Table 3-4 Camera channels and device nodes

| Physical port | Device node | Physical port | Device node |
|---|---|---|---|
| CAM1 | `/dev/video0` | CAM5 | `/dev/video4` |
| CAM2 | `/dev/video1` | CAM6 | `/dev/video5` |
| CAM3 | `/dev/video2` | CAM7 | `/dev/video6` |
| CAM4 | `/dev/video3` | CAM8 | `/dev/video7` |

Table 3-5 FAKRA connector pin definition

| Pin | Signal | Note |
|---|---|---|
| 1 | S | GMSL serial signal (coax center conductor) |
| 2 | GND1 | Coax shield |
| 3 ~ 5 | GND2 ~ GND4 | Ground |

> [!CAUTION]
> Warning: the camera interfaces do not support hot plugging. Power off before connecting or disconnecting; otherwise the POC supply circuit or the camera may be damaged.

### 3.6 Phoenix terminal (RS485 / CAN / DI / DO)

The 12-pin Phoenix terminal (KF2EDGR-3.5-12P) provides isolated RS485 ×2, isolated CAN ×2, isolated DI ×4 and isolated DO ×4. The CAN transceiver is a CA-IS3050G, the RS485 transceiver is an ISO3088, and the isolated supply is a B0505S. Pin numbering follows the product silkscreen.

Table 3-6 Phoenix terminal signal groups

| Signal group | Signals | Note |
|---|---|---|
| CAN ×2 | CAN0_H / CAN0_L, CAN1_H / CAN1_L | Isolated CAN bus |
| RS485 ×2 | RS485_1A / RS485_1B, RS485_2A / RS485_2B | Isolated RS485 |
| Digital input | DI1 ~ DI4 | Isolated input, common anode |
| Digital output | DO1 ~ DO4 + COM | Isolated output, external supply required |
| Isolated supply | VCC_5V_ISO / VCC_3V3 | Supply for external devices |
| Isolated ground | GND_ISO | Reference ground on the isolated side |

### 3.7 M.2 expansion, SIM and antennas

Table 3-7 M.2 / SIM / antennas

| Interface | Specification | Purpose | Note |
|---|---|---|---|
| M.2 Key M | PCIe x4 NVMe | Solid-state drive | 2230 / 2242 supported |
| M.2 Key E | PCIe + USB | WiFi 5/6/7 | Optional |
| M.2 Key B | USB3.0 | 4G / 5G module | Optional |
| Nano SIM | Push-pull slot | Cellular uplink | Hot swap not supported |
| SMA ×4 | Outer thread inner bore | Antennas | Shared by 4G/5G and WiFi |

> [!WARNING]
> Caution: the Nano SIM slot does not support hot swap. Power off before inserting or removing a SIM card; otherwise the slot or the module may be damaged.

### 3.8 Indicators and buttons

Table 3-8 Indicators and buttons

| Label | Type | State | Meaning |
|---|---|---|---|
| `PWR` | Green LED | Solid | Input power normal |
| `WAN` | Yellow LED | Solid | System booted |
| `WAN` | Yellow LED | Blinking | 4G/5G dialing or data traffic |
| `RST` | Button | Press | Hardware reset, unit reboots |
| `REC` | Button | Hold while powering on | Enter Recovery mode |

### 3.9 Dimensions, mounting and thermal

The unit measures approximately 160 mm × 105 mm × 75 mm; the PCBA is a 135 mm × 82 mm × 56.5 mm two-board stack. A mounting bracket is supplied at the bottom so the unit can be fixed to a flat surface with M4 screws.

During installation keep at least 20 mm of clearance above the top fan intake and around the exhaust; do not wrap the unit in foam or a sealed enclosure. The enclosure is aluminium extrusion; use M4 × 8 mm screws at 1.2 N·m so they do not press on the internal boards.

Table 3-9 Mechanical and environmental

| Parameter | Value | Note |
|---|---|---|
| Unit dimensions | Approx. 160 mm × 105 mm × 75 mm | Excluding antennas and cables |
| PCBA dimensions | 135 mm × 82 mm × 56.5 mm | Two-board stack |
| Mounting | Bottom bracket, M4 screws | 4 holes |
| Operating temperature | -20 °C ~ +55 °C | Unit level, airflow required |
| Storage humidity | 5 % ~ 95 % RH | Non-condensing |

### 3.10 Panel silkscreen reference

On site you read the enclosure silkscreen, not the function names used in this manual. Table 3-10 aligns the two; the silkscreen text is copied verbatim from Figure 3-2.

Table 3-10 Panel silkscreen versus function

| Silkscreen | Function | Section |
|---|---|---|
| `9V-36V` | DC power input terminal | 3.3 |
| `PWR` `WAN` | Power indicator / run status indicator | 3.8 |
| `LAN1` ~ `LAN4` | Four Gigabit Ethernet ports | 5.1 |
| `HDMI` | Display output | 3.4 |
| `FLASH` `DEBUG` | Flashing port / debug port | 3.4, 8.1 |
| `TYPE-C` ×3 | USB3.2 peripheral ports | 3.4 |
| `AUDIO` | Headphone / MIC | 5.6 |
| `CAM1` ~ `CAM8` | GMSL2 camera channels | 3.5 |
| `RST` `REC` | Reset / recovery buttons | 3.8, 8.1 |
| Phoenix terminal | Isolated IO | 3.6 |

> [!WARNING]
> Caution: the enclosure silkscreen reads `9V-36V`, while the manual and the specification state 12 V ~ 36 V DC. The unit can start below 12 V, but camera POC and peripheral supply may be insufficient; engineering selection uses 12 V as the lower limit.

## 4 Getting Started

### 4.1 Packing list

Table 4-1 Packing list

| No. | Item | Qty | Note |
|---|---|---|---|
| 1 | Y309 unit | 1 | Model on the enclosure label |
| 2 | Power terminal | 1 | Pre-installed |
| 3 | Mounting bracket and M4 screws | 1 set | 4 screws |
| 4 | Antennas | Per configuration | 4G/5G/WiFi |
| 5 | Certificate of conformity | 1 | Serial number and build date |

### 4.2 Installation and wiring

1. Disconnect power and confirm the `PWR` indicator is off.
2. Fix the bottom bracket with M4 screws at 1.2 N·m.
3. Connect the GMSL cameras and tighten the FAKRA connectors until they click.
4. Connect `LAN1` ~ `LAN4`, separating management and service networks per the addressing plan.
5. Connect `FLASH` or `DEBUG` to the commissioning host when required.
6. Connect the power cable, negative first then positive, verify polarity, then apply power.

> [!CAUTION]
> Warning: reversed power polarity triggers protection and the unit will not run; repeated reversal may damage the protection circuit. Verify terminal polarity with a multimeter before plugging in the power connector.

### 4.3 Power-up and first boot

1. After power-up `PWR` turns solid, and about 40 s later `WAN` turns solid, indicating the system has booted.
2. Connect a monitor through `HDMI`, or log in through the `DEBUG` serial console.
3. Default account and password are on the quick start card shipped with the unit; change them immediately after the first login.
4. Configure network and time before connecting cameras and application software.

```bash
# Serial console login (DEBUG port, 115200 8N1)
sudo screen /dev/ttyUSB0 115200

# Check the system and JetPack version
cat /etc/nv_tegra_release
```

### 4.4 Power-on self-test

Table 4-2 Self-test items

| Item | Method | Pass criteria |
|---|---|---|
| Power | Read the input voltage | 12 V ~ 36 V |
| Temperature | `tegrastats` | Below 65 °C after 30 min at idle |
| Cameras | `v4l2-ctl --list-devices` | All 8 device nodes present |
| Ethernet | `ethtool eth0` | Link up at 1000 Mb/s |
| Storage | `df -h` | More than 20 % free on the root partition |
| Fan | Observe the speed | Varies with temperature, never stops |

## 5 Configuration and Use

### 5.1 Network configuration

The four RJ45 ports are extended through Intel I210 controllers. Each port is independent and can be assigned its own IP address and subnet; they do not share bandwidth.

```bash
ip -br addr
sudo nmcli con mod "Wired connection 1" ipv4.addresses 192.168.1.10/24
sudo nmcli con mod "Wired connection 1" ipv4.method manual
sudo nmcli con up "Wired connection 1"
```

Verify bandwidth and packet loss with iperf3; test jitter and loss rate in UDP mode.

```bash
iperf3 -s                       # the peer acts as the server
iperf3 -c 192.168.1.100 -t 60   # uplink
iperf3 -c 192.168.1.100 -t 60 -R # downlink
iperf3 -u -c 192.168.1.100 -b 900M -t 20  # jitter and packet loss
```

### 5.2 PTP time synchronization

All four I210 ports support IEEE 1588v2 hardware timestamping, so packets are time-stamped without occupying the CPU; together with `ptp4l` and `phc2sys` this achieves microsecond-level alignment.

```bash
ethtool -T eth0                 # confirm hardware timestamp capability
sudo ptp4l -i eth0 -m -s        # slave clock mode
sudo phc2sys -s eth0 -c CLOCK_REALTIME -m -w
```

Acceptance criteria: `ptp4l` runs continuously for 30 min and stays in SLAVE state; the master offset converges and remains stable; the sys offset reported by `phc2sys` stays stable. Actual accuracy depends on the switch, cabling and network load, and is subject to on-site measurement.

> [!NOTE]
> Note: the PTP network must have a grandmaster clock. For a standalone test, connect two Y309 units back to back, with one acting as master and the other as the slave under test.

### 5.3 GMSL camera connection

The cameras are V4L2 based. After connection, map them to device nodes according to Table 3-4. For a quick check, capture with GStreamer:

```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! \
  "video/x-raw,format=UYVY,width=1920,height=1080" ! \
  videoconvert ! fpsdisplaysink video-sink=xvimagesink sync=false
```

For 8M (3840 × 2160), 5M (2880 × 1860) and 1M (1280 × 720) cameras, substitute the corresponding resolution. Triggering supports manual and external modes: without an external signal the camera free-runs at the configured frame rate; once an external trigger is connected, it outputs one frame per trigger edge.

### 5.4 4G / 5G and WiFi

The 4G module (Quectel EC20 in this example) dials through `ppp0`. After inserting the module and a Nano SIM, select Mobile Broadband in the desktop network settings to establish the connection.

The 5G module (Quectel RM500U-CN in this example) uses the vendor dial-up tool and supports automatic redial after a link drop.

```bash
unzip Quectel_QConnectManager_Linux_V1.6.4.zip
cd Quectel_QConnectManager_Linux_V1.6.4 && make
sudo ./quectel-CM
```

The WiFi module is connected through M.2 Key E; select the hotspot in the desktop network settings and enter the passphrase.

### 5.5 Isolated IO

RS485, CAN and DI/DO are all isolated. The isolated-side ground is `GND_ISO`; do not short it to the chassis ground.

```bash
# RS485: configure the baud rate and send/receive
sudo stty -F /dev/ttyTHS1 115200 cs8 -parenb -cstopb -echo
echo "test" | sudo tee /dev/ttyTHS1
sudo cat /dev/ttyTHS1

# CAN: 1 Mbps arbitration phase / 2 Mbps data phase, CAN FD enabled
sudo modprobe can can-raw can-dev mttcan
sudo ip link set can0 up type can bitrate 1000000 dbitrate 2000000 restart-ms 1000 fd on
candump can0 &
cansend can0 123#11223344

# DI / DO: accessed through sysfs
echo 100 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio100/direction
echo 1 > /sys/class/gpio/gpio100/value
```

The actual GPIO numbers depend on the device tree and on what the system exports; do not copy the numbers used in the examples.

### 5.6 Fan, RTC and audio

The fan is a 4-pin PWM type powered at 5 V by default, with speed regulated automatically by temperature; switch to 12 V supply when higher airflow is required. The RTC uses a 2303 coin cell fitted in the reversed orientation and keeps system time across power loss.

Audio is a 3.5 mm combo jack supporting headphone output and MIC input; after plugging in, select the corresponding device in the system sound settings.

### 5.7 M.2 SSD and root filesystem migration

M.2 Key M supports PCIe x4 NVMe in 2230 / 2242 form factors, and can serve as a data disk or be migrated to hold the root filesystem. After migration the kernel and DTB still boot from eMMC while the root filesystem resides on the SSD.

```bash
# 1. Confirm the SSD is detected
lsblk

# 2. Migrate the root filesystem (third-party script; back up before running)
git clone https://github.com/jetsonhacks/rootOnNVMe.git
cd rootOnNVMe && ./copy-rootfs-SSD.sh && ./setup-service.sh
sudo reboot

# 3. Verify that the root partition resides on the SSD
df -h /
```

> [!WARNING]
> Caution: root filesystem migration is a third-party solution. Back up important data before running it; if migration fails, recover the unit by reflashing through Recovery mode.

## 6 Integration

### 6.1 Interface and protocol overview

Table 6-1 Integration interfaces

| Interface | Protocol / standard | Purpose | Note |
|---|---|---|---|
| GMSL2 | GMSL1 / GMSL2 | Camera video | Up to 15 m coax |
| Ethernet | IEEE 802.3 | Service traffic | 4 independent ports |
| PTP | IEEE 1588v2 | Time synchronization | Hardware timestamp |
| CAN | CAN 2.0 / CAN FD | Chassis and sensors | Isolated |
| RS485 | Half duplex | Industrial devices | Isolated |
| DI / DO | Dry contact | Signal acquisition and control | Isolated |

### 6.2 Camera trigger and synchronization

The cameras support free-run and external-trigger modes. For multi-camera synchronization the trigger signal is generated by an external source or inside the unit, and all cameras share the same trigger edge; the exposure start is determined by that edge, and readout time does not count as synchronization error.

Table 6-2 Trigger modes

| Mode | Signal source | Typical use | Note |
|---|---|---|---|
| Free run | Camera internal | Single camera, non-synchronized | Output at the configured frame rate |
| External trigger | External PWM / unit IO | Multi-camera synchronization | One frame per trigger edge |

### 6.3 Isolated IO electrical specifications

Table 6-3 Isolated IO electrical parameters

| Item | Parameter | Note |
|---|---|---|
| DI input level | High 5 V ~ 24 V | Common anode |
| DO output | Open drain, external supply required | Add an external flyback diode |
| Isolation withstand voltage | Per device specification | Refer to the B0505S and transceiver datasheets |
| Isolated-side ground | `GND_ISO` | Must not be shorted to chassis ground |

### 6.4 Development environment

The unit ships with Ubuntu and JetPack preinstalled, including CUDA, cuDNN, TensorRT and DeepStream. Development can be done on the unit itself, or cross-compiled on an x86 host and then deployed.

```bash
# Show installed component versions
dpkg -l | grep -E "nvidia-|tensorrt|cuda"
python3 -c "import tensorrt; print(tensorrt.__version__)"
```

## 7 Typical Solutions

### 7.1 Robot vision and control

Of the eight cameras, four cover surround-view obstacle avoidance and four cover the manipulation field of view; inference results are sent to the chassis and the robotic arm over isolated CAN. Group the cameras by purpose on separate subnets and carry control commands on a dedicated VLAN.

### 7.2 V2X roadside perception

A roadside cabinet usually has a single AC feed. Fit a 12 V backup battery and enable power-loss event reporting on the platform side. Connect the four Ethernet ports to the cameras, the radar, the backhaul link and local commissioning respectively, so that a broadcast storm cannot affect service traffic.

## 8 Maintenance and Upgrades

### 8.1 Firmware and Flashing

Y309 is flashed through the `FLASH` port. Put the unit into Recovery mode first:

1. Disconnect power and connect the `FLASH` port to an Ubuntu host with a Type-C cable.
2. Hold the `REC` button down, then apply power.
3. Keep holding for at least 3 s and run `lsusb` on the host; an NVIDIA device appearing means Recovery mode is active.

```bash
lsusb | grep -i nvidia
```

In Recovery mode the system does not boot and the serial console produces no debug output. Ask sales for the firmware package and flashing script; follow the instructions inside the package.

### 8.2 Logs and Diagnostics

System logs and kernel logs live in `/var/log/syslog` and `dmesg` respectively. When a camera link misbehaves, check the GMSL and I2C errors in the kernel log first.

```bash
dmesg | grep -iE "gmsl|i2c|csi"
journalctl -u nvargus-daemon -n 100
```

### 8.3 Warranty and RMA

The unit carries a one-year warranty from the date of manufacture. Export the logs and record the serial number before returning a unit; there are no user-serviceable parts inside, and opening the enclosure voids the warranty. See Appendix C for the full terms.

## 9 Troubleshooting

Table 9-1 Fault reference

| Symptom | Likely cause | Action |
|---|---|---|
| No response on power-up | Reverse polarity or insufficient voltage | Measure the terminal voltage, confirm 12 V ~ 36 V |
| System keeps rebooting | Power supply too weak or excessive line loss | Use a supply rated above 3 A and thicker wiring |
| No camera image | Link not locked | Check the FAKRA connector and inspect link status with `dmesg` |
| Camera drops intermittently | Cable too long or poor shielding | Shorten to within 15 m, use shielded coax |
| Network port dead | Subnet conflict or link down | Check the link with `ethtool`, separate the subnets |
| PTP never reaches SLAVE | No grandmaster on the network | Add a grandmaster or test two units back to back |
| 4G/5G cannot dial | SIM not seated or module not detected | Power off and reseat the SIM, check the module with `lsusb` |
| Fan not spinning | Temperature below threshold or supply fault | Check PWM duty cycle and the 5 V rail |
| Thermal throttling | Blocked airflow path | Clean the intake, keep clearance on all sides |

## 10 Specifications

### 10.1 Main specifications

Table 10-1 Main specifications

| Item | Specification |
|---|---|
| SoM | Jetson Orin NX / Orin Nano |
| AI performance | 157 / 117 / 67 / 34 TOPS (module dependent) |
| Memory | 4 GB / 8 GB / 16 GB LPDDR5 (module dependent) |
| Storage | M.2 Key M 2230 / 2242, PCIe x4 NVMe |
| Camera | 8 × GMSL FAKRA, POC 800 mA, trigger supported |
| Network | 4 × RJ45 GbE, Intel I210, PTP supported |
| Wireless | M.2 Key E (WiFi 5/6/7), M.2 Key B (4G/5G) |
| Industrial IO | Isolated RS485 ×2, CAN ×2, DI ×4, DO ×4 |
| USB | 3 × Type-C 3.2, 1 × download, 1 × debug |
| Display | HDMI 2.0, up to 4K 60 fps |
| Audio | 3.5 mm headphone / mic |
| Operating system | Ubuntu + JetPack (pre-installed) |

### 10.2 Electrical parameters

Table 10-2 Electrical parameters

| Parameter | Value | Note |
|---|---|---|
| Input voltage | 12 V ~ 36 V DC | Continuous operation |
| Recommended current | Above 3 A | Excluding peripherals |
| Protection | Reverse polarity, overvoltage cutoff | Self-recovering |
| Camera power | 800 mA per port | POC |

### 10.3 Mechanical and environmental

Table 10-3 Mechanical and environmental

| Parameter | Value |
|---|---|
| Unit dimensions | Approx. 160 mm × 105 mm × 75 mm |
| PCBA dimensions | 135 mm × 82 mm × 56.5 mm |
| Operating temperature | -20 °C ~ +55 °C |
| Storage humidity | 5 % ~ 95 % RH, non-condensing |
| Cooling | 4-pin PWM fan, 5 V default |
| Mounting | Bottom bracket, M4 screws |

## Appendix A Glossary

Table A-1 Glossary

| Term | Full name | Note |
|---|---|---|
| GMSL | Gigabit Multimedia Serial Link | Automotive video serial link |
| POC | Power over Coax | Power delivery over the coaxial cable |
| PTP | Precision Time Protocol | IEEE 1588 precise time protocol |
| FAKRA | Fachkreis Automobil | Automotive coaxial connector standard |
| DI / DO | Digital Input / Output | Digital input / output |

## Appendix B Ordering Information

Table B-1 Ordering information

| Model | Description | Standard accessories |
|---|---|---|
| Y309-NX | Orin NX SoM configuration, 8 GB / 16 GB optional | Power terminal, bracket, antennas by configuration |
| Y309-Nano | Orin Nano SoM configuration, 4 GB / 8 GB optional | Same as above |

## Appendix C Safety and Compliance

Read this chapter before use. The unit must be installed and maintained by qualified personnel.

> [!CAUTION]
> Warning: there are no user-serviceable parts inside. Opening the enclosure, modifying wiring or replacing the SoM must be performed by authorised personnel, otherwise the warranty is void.

Table C-1 Safety requirements

| Item | Requirement |
|---|---|
| Personal safety | Wear ESD protective clothing and a wrist strap; remove jewellery and watches before work |
| Power safety | Use a power adapter that meets the specification; the power input must be properly grounded |
| ESD | Ship and store in ESD protective bags; work only in an ESD-safe area |
| Environment | Avoid condensation, dust and corrosive gases; ensure ventilation |
| Fire | Evacuate and raise the alarm immediately; never re-enter a burning area |

Warranty terms:

- One-year warranty from the date of manufacture; non-human-caused failures are repaired free of charge during the warranty period.
- Paid repair service is available after the warranty expires.
- Not covered by the warranty: improper installation or use, operation beyond rated load, unauthorised modification of circuits or software, overvoltage or undervoltage, reversed polarity, ESD damage, mechanical crushing or dropping, and natural disasters.

## Appendix D Revision History

Table D-1 Revision history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12 | First release, restructured from application note V1.0 and datasheet V1.1 |
