# FR02 Robotic Data Acquisition Box

<!-- 本文件由 jai-product-manual 生成，请勿直接编辑；修改母版后重新发布 -->

## 1 Overview

FR02 is an RK3588 computing box for robotic data acquisition. It integrates eight GMSL2 camera inputs, hardware synchronisation and local storage on a carrier of about 136 mm × 85 mm, using a Forlinx FET3588-C SoM.

Compared with an industrial PC plus external capture card, FR02 aggregates eight cameras through two MAX96724 deserialisers into two 4-lane CSI-2 links, shares one FSYNC for exposure alignment, and performs capture, encoding and storage on the same board.

## 2 Interfaces

| Interface | Qty | Notes |
|---|---|---|
| Power input | 1 | XT30, 12 V regulated input |
| GMSL cameras | 8 | 2 × 4-in-1 mini-FAKRA, POC up to 12 V / 500 mA per channel |
| Ethernet | 2 | RJ45 GbE, 1588 / 802.1AS capable |
| USB | 1 | Type-C, 5 Gbps, for debug and export |
| Display | 1 | HDMI, up to 4K30 |
| CAN | 1 | Isolated CAN-FD, 5 Mbps |
| RS485 | 1 | Half-duplex, target ≥ 10 Mbps, to be verified |
| GPIO | 3 | 1 × PPS_IN + 2 × trigger outputs (edges < 500 ns) |
| NVMe | 1 | M.2 M-Key, 2242 |
| Wi-Fi | 1 | M.2 E-Key, 2230 |
| 4G expansion | 1 | FPC to an external module board with its own supply |

## 3 Specifications

| Item | Value |
|---|---|
| Compute | RK3588 (Forlinx FET3588-C), 8 GB LPDDR4X + 64 GB eMMC |
| Cameras | 8 × GMSL2, POC up to 12 V / 500 mA per channel |
| Network | 2 × GbE, PHY supports 1588, 802.1AS and SyncE |
| Storage | On-board eMMC plus M.2 NVMe local recording |
| Power | 12 V DC, approx. 61 ~ 65 W including cameras |
| Carrier size | 136 mm × 85 mm |
| Operating temperature | 0 °C ~ +70 °C (to be verified) |

## Appendix A Glossary

| Term | Full name | Notes |
|---|---|---|
| GMSL2 | Gigabit Multimedia Serial Link 2 | Automotive camera serial link |
| POC | Power over Coax | Power and video on one coaxial cable |
| FSYNC | Frame Sync | Frame synchronisation signal shared by cameras |
| CSI-2 | Camera Serial Interface 2 | MIPI camera serial interface |
