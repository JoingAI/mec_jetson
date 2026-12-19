# Y303 Edge AI Computer

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

# Y303 Edge AI Computer

This manual covers the interfaces, installation, first power-on and maintenance of the Y303 edge AI
computer. Y303 combines the YKit carrier board, a Jetson Orin module and an aluminium enclosure, and
is delivered as a complete unit. For pin-level definitions of the carrier board, see the YKit user
manual (JAI-UM-YKIT).

Illustrations in this edition are industrial design renderings. The appearance, laser markings and
cut-outs of the delivered unit follow the shipping batch; renderings are not an acceptance criterion.

## 1 About This Manual

### 1.1 Scope

Table 1-1 Configurations

| Model | Module | Memory | AI performance (SUPER) |
|---|---|---|---|
| Y303-ON4 | Jetson Orin Nano 4 GB | 4 GB | 34 TOPS |
| Y303-ON8 | Jetson Orin Nano 8 GB | 8 GB | 67 TOPS |
| Y303-NX8 | Jetson Orin NX 8 GB | 8 GB | 117 TOPS |
| Y303-NX16 | Jetson Orin NX 16 GB | 16 GB | 157 TOPS |

### 1.2 Audience

Table 1-2 Readers and suggested chapters

| Reader | Focus | Read |
|---|---|---|
| System integrator | Interface capability, mounting, power conditions | Chapters 3, 4, 5 |
| Field engineer | Bracket fixing, wiring, self-test | Chapters 6, 7 |
| Project owner | Reliability design and its boundaries | Chapter 8, Appendix A |
| Sales and purchasing | Specification wording, configuration differences | Chapter 4, Appendix A |

### 1.3 Conventions

This manual uses three labels for content that needs particular attention:

> [!CAUTION]
> Caution: may cause personal injury or irreversible equipment damage. Disconnect power and confirm site safety before proceeding.

> [!WARNING]
> Warning: may cause malfunction, data loss or acceptance failure. Confirm prerequisites before proceeding.

> [!NOTE]
> Note: supplementary explanation or a cross-reference. The product works without acting on it.

Units and symbols: one half-width space between value and unit (19 V, 3.5 A); temperature ranges are
written `-10 °C ~ +50 °C`; Gbps means bit rate and GB means Byte.

### 1.4 Related Documents

Table 1-3 Related documents

| Document | Purpose | Availability |
|---|---|---|
| YKit user manual (JAI-UM-YKIT) | Carrier pin definitions, flashing, camera bring-up | Same folder |
| Y303 datasheet one-pager (JAI-DS-Y303) | Selection and quotation | Same folder |
| NVIDIA Jetson Orin module datasheet | Module power and thermal limits | NVIDIA website |

## 2 Safety and Compliance

### 2.1 Personal Safety

1. Disconnect DC power before installation or wiring, and wait 30 s for capacitors to discharge.
2. The enclosure is aluminium with deburred edges; gloves are still recommended during disassembly.
3. Do not open the top cover or plug side ribbon cables while powered.
4. On smell, smoke or abnormal heat, disconnect power immediately and evacuate.

### 2.2 Power Safety

The unit is powered through the front DC jack: 5.5 mm outer diameter, 2.5 mm pin, centre positive.

> [!WARNING]
> Warning: use an adapter within 9 V ~ 24 V; 19 V / 3.5 A is recommended. Over-voltage protection acts when the input leaves the specified range, and repeated triggering shortens component life.

> [!CAUTION]
> Caution: never use an adapter of reversed polarity or unknown voltage. Reverse-polarity protection prevents destruction, not surge damage to internal devices.

### 2.3 ESD Protection

Wear a grounded wrist strap when removing the cover, replacing an SSD or plugging ribbon cables.
The enclosure is conductive — touch it first to discharge.

### 2.4 Environment

Operating temperature -10 °C ~ +60 °C, storage -20 °C ~ +70 °C, humidity 5 % ~ 95 % (non-condensing).

Measured on a sample (2026-12): CPU 54 °C and GPU 56 °C at 25 °C ambient under a 38 W full load (Orin NX Super mode); boots at -10 °C and runs continuously.

Keep the top intake and the side exhaust unobstructed, with at least 20 mm clearance. The enclosure
is not waterproof; do not expose it to rain or wash it down.

### 2.5 Certification Status

The product has not yet obtained CE, FCC or RoHS certification. Statements about EMC, safety or
environmental compliance in this manual are design targets, not compliance conclusions. Before
tendering, customs clearance or any customer request for certificates, confirm the current status
with sales.

## 3 Product Overview

### 3.1 Positioning

Y303 fits the YKit carrier and a Jetson Orin module into an aluminium enclosure and exposes only the
most used interfaces: one DC input, HDMI, four USB ports, one GbE port and one Type-C. The 40-pin and
16-pin headers are routed out through latching IDC connectors on the side. A single DC input feeds the
whole unit; cameras and expansion devices are powered internally, so no extra power distribution board
is needed on site.

For an integrator, Y303 is a compute unit that can be wall-mounted, vehicle-mounted or rack-mounted
without designing an enclosure, an air duct or a harness.

### 3.2 Appearance

Figure 3-1 shows the unit: a circular fan intake with laser-marked identity on top, all common
interfaces on the front panel, and ribbon exits plus cooling fins on the side.

![Figure 3-1 Unit appearance (industrial design rendering)](assets/img/device-y303.jpg)

### 3.3 Construction

The enclosure consists of a top cover, main shell, bottom shell, front, rear, left and right panels,
all aluminium: the cover and four side panels are 2.0 mm sheet, laser cut and CNC machined; the main
and bottom shells are extruded aluminium, CNC machined. Everything is sand-blasted, anodised and then
laser marked. Two 1.0 mm stainless brackets fix the unit from below.

Inside, a T2 copper block contacts the module and three flattened 90 mm heat pipes carry heat to the
side fins; a 6015 fan draws air in from the top and exhausts through the side, forming a single
front-to-back duct. A small aluminium block on the inside of the rear cover cools the power device.

Figure 3-2 shows the side view with the ribbon exits and cooling fins.

![Figure 3-2 Side ribbon exits and cooling fins](assets/img/device-y303-side.jpg)

### 3.4 Differences from the YKit Carrier

The unit is not the carrier dropped into a box: all four USB-A ports of the carrier are exposed, the
MIPI connectors stay unopened by default so MIPI cameras are not supported, and the 40-pin / 16-pin
headers are replaced by latching IDC connectors on a ribbon. For direct MIPI cameras, use the YKit carrier.

## 4 Specifications

### 4.1 Main Specifications

Table 4-1 Main specifications

| Item | Specification |
|---|---|
| Module | Jetson Orin Nano 4 GB / 8 GB, Orin NX 8 GB / 16 GB |
| AI performance | 157 / 117 / 67 / 34 TOPS (SUPER mode, INT8) |
| Memory | Follows module, LPDDR5 |
| Storage | 2 × M.2 Key M (x4 + x2; generation follows the module: Orin NX Gen4 16 GT/s / Orin Nano Gen3 8 GT/s) |
| Display | 1 × HDMI 2.0, up to 4K 60 fps |
| USB | 4 × USB 3.2 Type-A + 1 × USB 3 Type-C (recovery) |
| Network | 1 × RJ45 GbE (10/100/1000 Mbps) |
| Expansion | 1 × 40-pin, 1 × 16-pin, latching IDC via ribbon |
| Wireless | WiFi 1 × M.2 Key E (optional) |
| Antenna | 2 × SMA (used with optional WiFi) |
| Operating system | Ubuntu + NVIDIA JetPack SDK (pre-installed) |
| Installation and upgrade | NVIDIA SDK Manager (USB-C or network) |

### 4.2 Power

Table 4-2 Power and protection

| Parameter | Specification | Note |
|---|---|---|
| Input voltage | 9 V ~ 24 V DC | Below 9 V start-up not guaranteed |
| Recommended adapter | 19 V / 3.5 A | Size for actual load when cameras are added |
| Max input current | 3.5 A | Limited by jack and protection circuit |
| Over-voltage | Provided | Re-power after triggering |
| Reverse polarity | Protected | No start, no damage |
| DC jack | 5.5 mm OD / 2.5 mm pin | Centre positive |

The 9 V ~ 24 V range covers two field power systems: 12 V vehicle systems (including the 9 V dip
during cranking) and 24 V industrial systems. There is no buck-boost conversion on the input; the
adapter voltage feeds the carrier power chain directly, so the adapter's ripple and surge capability
set the margin for the whole unit.

### 4.3 Mechanical and Environmental

Table 4-3 Mechanical and environmental

| Parameter | Value | Note |
|---|---|---|
| Dimensions | To be confirmed | Per mechanical drawing |
| Weight | To be confirmed | With module, without adapter |
| Enclosure | 2.0 mm aluminium + extrusion | Sand-blasted, anodised, laser marked |
| Mounting | 2 × stainless brackets | Four-point fixing |
| Operating temperature | -10 °C ~ +60 °C | -10 °C cold boot verified; +60 °C is theoretical, not measured |
| Storage temperature | -20 °C ~ +70 °C | No battery-type accessory |
| Humidity | 5 % ~ 95 % | Non-condensing |
| IP rating | To be confirmed | Not waterproof, no IP test performed |

## 5 Interfaces

### 5.1 Front Panel

Figure 5-1 shows the front panel: DC input, HDMI, two stacked dual USB 3.2 pairs (four ports in total), GbE and Type-C from left to right.

![Figure 5-1 Front panel layout](assets/img/device-y303-front.jpg)

Table 5-1 Front panel interfaces

| Marking | Connector | Function | Note |
|---|---|---|---|
| 9-24V | DC jack | Unit power | Centre positive, 5.5 / 2.5 mm |
| HDMI | HDMI 2.0 | Display out | Up to 4K 60 fps |
| USB3.2 | Type-A ×4 | Peripherals | Two stacked pairs, four ports in total |
| LAN | RJ45 | Gigabit Ethernet | Link and activity LEDs |
| TYPE-C | USB3 Type-C | Debug and recovery | Recovery mode when connected to a host |

### 5.2 Side Expansion Ports

The two long cut-outs shown in Figure 3-2 expose the 40-pin and 16-pin IDC headers on latching
ribbons. The latch mechanically locks the cable, so it resists vibration; release the latch before
unplugging, never pull on the cable.

### 5.3 Indicators

The power LED remains visible from outside after assembly and shows the power state. Network LEDs
are built into the RJ45 connector.

## 6 Installation

### 6.1 Unpacking

Table 6-1 Packing list

| No. | Item | Qty | Note |
|---|---|---|---|
| 1 | Y303 unit | 1 | Model laser-marked on the enclosure |
| 2 | 19 V / 3.5 A adapter | 1 | Per order |
| 3 | Mounting brackets | 2 | Pre-installed |
| 4 | Screw pack | 1 | M2.5 × 6 and others |
| 5 | Quick start card | 1 | Includes default account |

### 6.2 Mounting

1. Choose a flat, ventilated surface away from heat sources and strong vibration.
2. Fix the two brackets to the bottom with the supplied screws at 0.4 N·m.
3. Place the unit on the mounting surface and fix at four points at 0.6 N·m.
4. Confirm the top intake faces up or sideways and is not obstructed.

> [!WARNING]
> Warning: do not mount the unit upside down. The fan would re-ingest hot exhaust air and the module would throttle early.

### 6.3 Wiring

1. With power off, connect HDMI and the network cable.
2. For expansion, release the IDC latch, insert the ribbon fully, then close the latch.
3. Connect the DC adapter last: unit side first, then the outlet.
4. Before power-on, verify the adapter output is within 9 V ~ 24 V and the polarity is correct.

### 6.4 Grounding

The enclosure is aluminium and the four mounting points are conductive to the internal standoffs.
In electrically noisy sites (VFDs, servos, vehicle ignition), ground the enclosure with ≥ 1 mm²
green-yellow wire; ground resistance below 4 Ω.

## 7 First Power-On

### 7.1 Power-On

The unit powers up automatically when DC is applied (the carrier defaults to auto-on). The power LED
lights up and the system finishes booting in about 30 s ~ 60 s.

### 7.2 Default Account

Table 7-1 Factory default account

| Item | Value |
|---|---|
| User | nvidia |
| Password | nvidia |
| Root | `sudo su` (same password) |

> [!WARNING]
> Warning: change the default password at first login. Leaving the factory password on a customer network is the integrator's responsibility.

### 7.3 Power-Off

Shut down from the OS or run `sudo shutdown -h now`, wait for the LED to go out, then unplug the adapter.

### 7.4 Self-Test

Table 7-2 Self-test items

| Item | Method | Pass criterion |
|---|---|---|
| Power | Measure DC plug voltage | 9 V ~ 24 V |
| Module | `cat /proc/device-tree/model` | Reports the Orin model |
| Storage | `lsblk` | NVMe device listed |
| Network | `ip addr show eth0` | IP address obtained |
| Temperature | `cat /sys/class/thermal/thermal_zone0/temp` | Below 65 °C after 10 min idle |
| Fan | Observe top exhaust | Steady airflow, no abnormal noise |

## 8 Reliability Design

This chapter states what Y303 does in power, thermal, structure and connection, and what it does
**not** do. The former can go into a proposal; the latter must not go into a contract.

### 8.1 Power Chain

| Measure | Problem solved |
|---|---|
| 9 V ~ 24 V wide input | One unit for 12 V vehicle and 24 V industrial systems, tolerant of start-up dips |
| Over-voltage protection | Protects downstream on wrong adapters or vehicle load dump |
| Reverse polarity protection | Mis-wired field installation does not destroy the unit |
| Single DC input | One wiring point, fewer mis-connections and loose terminals |
| Dedicated rear-cover aluminium block | Conducts the local hot spot of the power device separately |

### 8.2 Thermal Chain

The T2 copper block contacts the module, three flattened heat pipes carry heat to the side fins, and
a 6015 fan draws air from the top. This chain moves heat **from the die to the outside of the
enclosure**; it does not raise the maximum ambient temperature at which the module can run.

Table 8-1 Measured unit temperatures

| Ambient | Point | Result |
|---|---|---|
| 25 °C, 38 W full load (Orin NX Super) | CPU | 54 °C |
| 25 °C, 38 W full load (Orin NX Super) | GPU | 56 °C |
| -10 °C | Cold boot | Boots and runs continuously |

> [!NOTE]
> Note: the above covers 25 °C at a 38 W full load and -10 °C cold boot with continuous running. +60 °C, thermal cycling and temperature shock have not been measured; +60 °C is theoretical, and sustained load at the extremes needs a follow-up test.

### 8.3 Structure and Mounting

The enclosure is all aluminium: cover, four side panels and extruded shells joined by self-tapping
screws, fixed from below by stainless brackets. Aluminium conducts heat, shields and resists
deformation better than plastics, but the unit is **not waterproof and not dust-tight** (no IP test).

### 8.4 Cables and Connections

The 40-pin and 16-pin signals use latching IDC connectors, so cables are mechanically locked. Internal
harness lengths are cut for the assembly space to avoid long cables swinging under vibration. Fan and
antenna feed lines use dedicated cut-outs and do not run parallel to power wiring.

### 8.5 Design Boundaries

The following are **not validated** and must not appear in customer commitments:

- thermal cycling, temperature shock, random vibration, drop;
- IP rating and salt spray;
- CE / FCC / RoHS certification;
- MTBF and fan life (the fan is a purchased part; life follows the supplier's specification).

Projects that need these results should raise them at kick-off so that unit-level test plans can be
added.

## 9 Maintenance

### 9.1 Cleaning

Every six months, check the top intake and side exhaust. Blow dry compressed air (max 0.2 MPa) from
the exhaust side backwards. Do not wipe the interior with a damp cloth.

### 9.2 Fan Check

After power-on, listen for abnormal noise and confirm steady airflow. If the fan stops, cut power
immediately; do not keep running at full load with a stopped fan.

### 9.3 Repair

Before returning the unit, record the laser-marked model and serial number and export `dmesg` logs.
The unit contains no user-serviceable parts; opening it voids the warranty.

## 10 Troubleshooting

Table 10-1 Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| No power, LED off | Adapter voltage too low or polarity wrong | Measure the DC plug; confirm 9 V ~ 24 V |
| Repeated reboots | Adapter under-rated or cable drop too large | Use a 19 V / 3.5 A adapter |
| Thermal throttling | Intake blocked or fan stopped | Clear the duct, check the fan |
| Side ribbon device not detected | Latch not closed or wrong cable orientation | Power off and reseat the latch |
| LAN LED off | Cable or peer device fault | Swap cable, test direct connection |
| Cannot enter recovery mode | Type-C not connected or wrong key sequence | Follow the flashing steps in the YKit manual |

> [!NOTE]
> Note: both Jetson Orin NX and Orin Nano expose four PCIe controllers and seven lanes. Orin NX is Gen4 (16 GT/s) and Orin Nano is Gen3 (8 GT/s); the generation of the on-board x4 link follows the installed module.
> Source: Jetson Orin NX DS-10712-001 v0.5 §1.11.2; Jetson Orin Nano DS-11105-001 v0.1 §1.10.2.

## Appendix A Warranty and Support

The unit is warranted for one year from purchase. Non-human damage is repaired free of charge within
the warranty period. Opening the enclosure, liquid ingress, over-voltage breakdown and ESD damage are
not covered.

Table A-1 Contact

| Item | Value |
|---|---|
| Company | JoingAI |
| Website | www.joingai.com |
| Support | palin@joingai.com |
| Contact | Mr. Peng, +86 18826474758 |

## Appendix B Revision History

Table B-1 Revision history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12 | First edition, based on the YKit carrier and Y303 enclosure data; illustrations are industrial design renderings |
