---
title: Nissan Leaf Sensorset 
# permalink: /wiki/2026.L/
icon: material/car
---



Vehicle: Nissan Leaf 1.gen

<figure markdown="span">
  ![Image](https://jkk-research.github.io/latest/assets/images_common/vehcile_leaf01.png){ width="80%" }
  <figcaption>Nissan Leaf</figcaption>
</figure>

Sensors:

|Type|Name|Pieces| ROS2 driver |
|---|---|---|---|
|LIDAR|Ouster OS1-64|1|[ouster-ros](https://github.com/ouster-lidar/ouster-ros)|
|Camera| TierIV C2|1|[usb-cam](https://github.com/ros-drivers/usb_cam)
|GPS|Novatel PwrPak7 Dual GNSS Antenna|1| [novatel_oem7_driver](https://github.com/novatel/novatel_oem7_driver) |
|GPS| SwiftNav Duro |1| [duro_gps_driver](https://github.com/szenergy/duro_gps_driver) |
|GPS| Fixposition Vision-RTK 2|1| [fixposition_ros_driver](https://github.com/fixposition/fixposition_driver)|

IP addresses:

|IP address|Device|
|---|---|
|`192.168.11.1`|ZTE router|
|`192.168.11.2`|MikroTik switch|
|`192.168.11.5`|Neousys|
|`192.168.11.22`|NI cRIO|
|`192.168.11.108`|Ouster|
|`192.168.11.110`|Novatel|
|`192.168.11.112`|Duro|
|`192.168.11.124`|Fixposition|

<figure markdown="span">
  ![Image](https://jkk-research.github.io/latest/assets/images_common/nissan_leaf_sensor_set.png){ width="100%" }
  <figcaption>Nissan Leaf Sensor Set - Dimensions and Layout</figcaption>
</figure>

<iframe width="560" height="315" src="https://www.youtube.com/embed/9eFqsei1J70?si=Y9rnsmGnoiofxhiz" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Our Nissan Leaf is a battery-electric research vehicle used for CAN datalogging, battery / energy-consumption studies and autonomous-driving development (drive-by-wire, ROS 2 / Autoware). It is also the real-world counterpart of the CARLA digital twin used in the [AITONOMY](https://go.sze.hu/aitonomy) project.

!!! info "Model year"
    The vehicle is an **AZE0-generation** Leaf (2013–2017, built in Sunderland, UK) with the **24 kWh** battery pack.

## Battery

| Parameter | Value |
|---|---|
| Chemistry | Li-ion |
| Nominal capacity | 24 kWh |
| Usable capacity | ~21–22 kWh |
| Number of cells | 192 |
| Module configuration | 2S2P |
| Pack configuration | 96S2P |
| Cell capacity | 33.1 Ah |
| Pack capacity | ~66.2 Ah (2P × 33.1 Ah) |
| Nominal pack voltage | 360 V |

!!! note
    The battery revision within AZE0 is most likely AZE0-1 (late 2013 onwards, longer-life cells, still 24 kWh). For modelling purposes, the relevant information is the AZE0 24 kWh, 96S2P pack. The exact revision can be confirmed from the label on the service (safety) disconnect without disassembly.

## Vehicle

| Parameter | Value |
|---|---|
| Drive | Front-wheel drive, electric motor |
| Max. power | 80 kW (107 HP) |
| Max. torque | 254 Nm |
| Transmission | Two-stage reduction gear |
| Top speed | 144 km/h |
| 0–100 km/h | 11.5 s |
| Length / width / height | 4445 / 1770 / 1550 mm |
| Mass (measured) | 1596.5 kg |
| Wheelbase | 2700 mm |
| Track (front / rear) | 1540 / 1535 mm |
| Weight distribution (front / rear) | 55.2 / 44.8 % |
| Weight distribution (left / right) | 50.5 / 49.5 % |
| Tyres | 205/55 R16 |
| Suspension (front / rear) | MacPherson / torsion beam |
| Brakes | Disc brakes, ABS |
| Power steering | Electric (EPS) |

### Measured parameters

The following values were measured in-house (JKK and the SZE vehicle diagnostics lab). Wheel loads were measured with Intercomp wireless scales.

| Parameter | Value |
|---|---|
| Total mass | 1596.5 kg (incl. driver and equipment) |
| Wheel loads (left front / right front) | 463.0 / 417.5 kg |
| Wheel loads (left rear / right rear) | 343.0 / 373.0 kg |
| Axle loads (front / rear) | 880.5 / 716.0 kg (55.2 / 44.8 %) |
| Cross weight (RF + LR) | 47.6 % |
| Centre of gravity from front axle | 1210.9 mm (from axle loads) |
| Centre of gravity from rear axle | 1489.1 mm (from axle loads) |
| Centre of gravity height (curb mass) | 433.2 mm (before rebuild, to be re-measured) |
| Centre of gravity height (2 × 80 kg in front seats) | 438.5 mm (before rebuild, to be re-measured) |
| Measured front track | 1537.5 mm |

Steering characteristic (measured with TECO 814 wheel alignment equipment, average of left and right wheel):

| Steering wheel angle [°] | −360 | −270 | −180 | −90 | 0 | 90 | 180 | 270 | 360 |
|---|---|---|---|---|---|---|---|---|---|
| Road wheel angle [°] | −19.83 | −14.61 | −9.67 | −4.70 | 0.00 | 4.68 | 9.74 | 14.80 | 20.04 |

This corresponds to a steering ratio of roughly 18:1.

## CAN data

The vehicle's **EV-CAN** and **CAR-CAN** buses are tapped via the OBD connector and decoded with our own extended DBC database (`EV-can_AZE0_KP_SZTAKI_Leaf.dbc`). It goes well beyond the standard OBD-II PIDs.

### Battery-related signals

| Group | Signals |
|---|---|
| Pack level | `LB_Total_Voltage` (V), `LB_Current` (A), `LB_SOC` (%), `LB_Charge_Power_Limit`, `LB_Discharge_Power_Limit` (kW) |
| Capacity / ageing | `LB_Capacity_Deterioration_Rate` (%), `LB_Remain_Capacity_GIDS`, `LB_Full_Capacity_for_QC`, `LB_Remain_Capacity_for_QC` (Wh), `BatteryStateOfHealth` (%), `BatteryGIDS` |
| Cell statistics | `LB_HistData_Cell_Voltage_MIN / MAX / AVG` (mV) |
| Temperatures | `BatteryPackTemperature`, `LB_Temperature_Segment_For_Dash`, `LB_HistData_Temperature_MIN / MAX / AVG`, `MotorTemperature`, `IGBTTemperature`, `InverterComBoardTemp`, `OutsideAmbientTemperature` |

!!! warning "Limitations and open questions"
    - **No individual cell voltages** are broadcast on the bus, only pack-wide min / max / average.
    - `LB_Usable_SOC` is heavily quantised (dashboard value); use `LB_SOC` instead.
    - `MuxedCapacityAndSOH` is unverified; do not rely on it.
    - `0x5C0` (`LB_HistData_*`) is multiplexed. The cell voltage and temperature values decoded so far are not consistent, so the scaling and offset (likely −40 °C for temperatures) are still being verified.
    - `LB_HistData_Degr_IntRes_Coeff` is a relative indicator (%), not an internal resistance in Ω.
    - Wh fields are energy, not Ah capacity. The GID-to-Wh conversion is specific to the vehicle and the DBC version.