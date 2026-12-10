---
title: Lexus rx450h sensorset 2026.L
# permalink: /wiki/2026.L/
icon: material/car
---

Vehicle: Lexus rx450h 

<figure markdown="span">
  ![Image](https://jkk-research.github.io/latest/assets/images_common/vehcile_lexus01.png){ width="80%" }
  <figcaption>Lexus</figcaption>
</figure>


## Sensors

|Type|Name|Pieces| ROS2 driver |
|---|---|---|---|
|LIDAR|Ouster OS2-64|1|[ouster-ros](https://github.com/ouster-lidar/ouster-ros)|
|LIDAR|Ouster OS0-32|2|[ouster-ros](https://github.com/ouster-lidar/ouster-ros)|
|LIDAR|Luminar Iris|1|[luminar-ros](https://github.com/packwidth/luminar_ros2_driver)|
|Camera|Stereolabs ZED2i|1|[zed-ros](https://github.com/stereolabs/zed-ros2-wrapper)|
|Camera| TierIV C2|2|[usb-cam](https://github.com/ros-drivers/usb_cam)|
|DevCamera| Comma.ai Comma 4|1|[openpilot-ros](https://github.com/jkk-research/openpilot_ros2_bridge)|
|RADAR| Bosch Radar Gen 6|5|bosch-radar-ros |
|GPS|Novatel PwrPak7 Dual GNSS Antenna|1| [novatel_oem7_driver](https://github.com/novatel/novatel_oem7_driver) |
|IMU| Microstrain LORD IMU|1| [microstrain_inertial](https://github.com/LORD-MicroStrain/microstrain_inertial) |


### Sensor interfaces
 
| IP address | Sensor | Role |
|---|---|---|
| `192.168.10.12` | NovAtel PwrPak7 | GNSS/INS, RTK |
| `192.168.10.20` | Ouster OS2-64 | LiDAR, centre (roof) |
| `192.168.10.21` | Ouster OS0-32 | LiDAR, right |
| `192.168.10.23` | Ouster OS0-32 | LiDAR, left |
| `192.168.10.26` | comma 4 | openpilot device (ROS 2 bridge) |
 

| Sensor | Interface |
|---|---|
| Luminar Iris LiDAR | Ethernet, VLAN 11 (192.168.11.151) |
| Stereolabs ZED 2i stereo camera | USB |
| 2× Tier IV C2 camera | USB |
| MicroStrain IMU | USB |
| 5× Bosch radar | CAN-FD |

## Dimensions

- [Lexus autonomous FOV2 PDF](img/Lexus_autonomous_fov2.pdf)

![svg](img/Lexus_autonomous_fov2.svg)


<iframe width="560" height="315" src="https://www.youtube.com/embed/FmAkOa9vDyY?si=1MDCRIBAIX-M5OMR" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Measured mass and centre of gravity
 
The wheel loads were measured on wheel scales with the vehicle in its research configuration, sensors included. All other values below are calculated from these wheel loads.
 
 
### Wheel loads
 
| Wheel | Left | Right |
|---|---|---|
| Front | 620 kg | 619 kg |
| Rear | 512 kg | 474 kg |
 
### Derived parameters
 
| Parameter | Value |
|---|---|
| Total mass | 2225 kg |
| Front axle load | 1239 kg (55.7 %) |
| Rear axle load | 986 kg (44.3 %) |
| Left / right side load | 1132 kg / 1093 kg (50.9 % / 49.1 %) |
| Wheelbase | 2789.0 mm |
| Track width | 1636.0 mm |
| CoG distance from front axle (*l<sub>f</sub>*) | 1235.9 mm |
| CoG distance from rear axle (*l<sub>r</sub>*) | 1553.1 mm |
| CoG lateral position from right wheels | 832.3 mm (≈ 14 mm left of the centreline) |
| CoG height above ground | 716.3 mm |
 
!!! note
    *l<sub>f</sub>* and *l<sub>r</sub>* are the values to use in single-track (bicycle) models and in the Autoware `vehicle_info` / controller parameters.

## Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/y674pP_cA4I?si=GraHiJz4wQ0xcFpL" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>