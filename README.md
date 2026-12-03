<div align="center">

![Qatar Speeder Team — WRO Future Engineers Banner](docs/images/banner.png)

# 🏎️ WRO Future Engineers — Qatar Speeder Team (QST)

### Autonomous Self-Driving Vehicle Powered by Raspberry Pi 4/5, 360° ToF LiDAR, PiRacer Pro, ROS 2 & DonkeyCar

[![Competition](https://img.shields.io/badge/Competition-WRO%20Future%20Engineers-EF4444?style=for-the-badge)](#)
[![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-7C3AED?style=for-the-badge&logo=ros&logoColor=white)](https://docs.ros.org/en/jazzy/)
[![Raspberry Pi](https://img.shields.io/badge/Compute-Raspberry%20Pi%204%2F5-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)
[![Supervisor](https://img.shields.io/badge/Supervisor-Dr.%20Mohammed%20Salameh-0EA5E9?style=for-the-badge)](https://github.com/momar82)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=for-the-badge)](LICENSE)

[Overview](#-project-overview) • [Autonomy Pipeline](#-autonomous-driving-pipeline) • [Hardware](#-hardware-specifications) • [Software Stack](#-software--setup-roadmap) • [Repository](#-repository-structure) • [License](#-team--license)

</div>

---

## 🚗 Project Overview

Welcome to the official repository of **Qatar Speeder Team (QST)** for the **World Robot Olympiad (WRO) Future Engineers Challenge**!

Our autonomous self-driving vehicle perceives a dynamic competition circuit in real time — fusing **360° ToF LiDAR ranging** and **AI camera vision** to detect traffic signs/pillars, avoid obstacles, plan racing lines, and complete laps without human intervention.

---

## 🗺️ Autonomous Driving Pipeline

```mermaid
flowchart LR
    subgraph SENS["Perception Sensors"]
        LIDAR["📡 T-MINI-Plus 360° ToF LiDAR<br/>(12m Range Scan)"]
        CAM["📷 RPi AI Camera<br/>(Color Pillar & Lane Vision)"]
    end

    subgraph COMP["Compute — Raspberry Pi 4 / 5"]
        PERC["👁️ Obstacle & Sign Detection<br/>(OpenCV / AI Vision)"]
        PLAN["🧭 Path Planner & Control<br/>(ROS 2 Jazzy / DonkeyCar)"]
    end

    subgraph ACT["Actuation — PiRacer Pro"]
        STEER["🎯 Steering Servo"]
        DRIVE["⚡ DC Drive Motor<br/>(4× 18650 8.4V Pack)"]
    end

    LIDAR --> PLAN
    CAM --> PERC --> PLAN
    PLAN --> STEER
    PLAN --> DRIVE
```

---

## 🔧 Hardware Specifications

| Subsystem | Component |
|---|---|
| **Main Compute** | **Raspberry Pi 4 Model B (8 GB)** / upgraded to **Raspberry Pi 5 (8 GB / 16 GB)** + 128 GB microSD |
| **Chassis & Motor Hat** | **Waveshare PiRacer Pro AI Kit** ([Wiki](https://www.waveshare.com/wiki/PiRacer_Pro_AI_Kit)) |
| **LiDAR** | **T-MINI-Plus 360° ToF LiDAR Scanner** (12 m ranging) |
| **Vision** | **Raspberry Pi Camera / Raspberry Pi AI Camera** |
| **Power** | **4× 18650 Li-ion Battery Pack** + 8.4 V Charger |

---

## 🖥️ Software & Setup Roadmap

We explore and benchmark two complementary autonomous-driving stacks:

### Stack A — Ubuntu 24.04 + ROS 2 Jazzy (Raspberry Pi 5, 8 GB)
- Install Ubuntu 24.04 Server/Desktop on Raspberry Pi 5
- Follow the [Official ROS 2 Jazzy Ubuntu Installation Guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- Integrate LiDAR scan publisher, vision node, and PiRacer Pro Ackermann controller

### Stack B — Raspberry Pi OS 64-bit + DonkeyCar API (Raspberry Pi 5, 16 GB + AI Camera)
- Flash 64-bit Raspberry Pi OS and configure the Raspberry Pi AI Camera
- Follow the [Official DonkeyCar Raspberry Pi Setup Guide](https://docs.donkeycar.com/guide/robot_sbc/setup_raspberry_pi/)

---

## 📂 Repository Structure

```text
QSTSS_WRO2024/
├── docs/images/banner.png    # Project hero banner
├── WRO2024/
│   ├── Design/               # Vehicle CAD, mechanical photos & design docs
│   ├── Hardware/             # Hardware wiring & electrical notes
│   ├── NRO/                  # National Robot Olympiad media & documentation
│   ├── docs/tutorial/        # Setup tutorials
│   └── src/                  # Autonomous driving & motor control source code
└── LICENSE                   # GNU General Public License v3.0
```

---

## 👥 Team & License

- **Team Supervisor**: **Dr. Mohammed Salameh** — GitHub [@momar82](https://github.com/momar82) · 📧 `m.omar82@gmail.com`
- **License**: Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
