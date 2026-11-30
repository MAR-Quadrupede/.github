<div align="center">

# M.A.R. — Multi-legged Autonomous Robot

**Quadruped Robotics Platform with Active 3D Perception, On-Edge AI, LoRa Dual-Transport and Microservices Architecture**

---

*A high-performance autonomous locomotion system inspired by biomechanical engineering principles,*  
*integrating real-time stereoscopic computer vision, 360° LiDAR sensing, long-range LoRa RF telemetry and reactive decision intelligence.*

---

</div>

## Overview

**M.A.R.** is an advanced robotics project combining mechatronic engineering, on-edge artificial intelligence, and autonomous reactive navigation into a four-legged platform inspired by the architecture of Boston Dynamics Spot.

The system is built around a core principle of **Active Perception**: rather than continuously processing high-resolution 360° video streams at a prohibitive computational cost, the robot adopts a strategy similar to biological vision — a fast perimetral scan, a targeted saccade toward the detected anomaly, and high-fidelity semantic understanding only where it matters.

All communication between the commander/operator devices and the rover passes through a dedicated field node: the **M.A.R. Ground Station** (RPi DietPi + Waveshare SX1262 LoRa HAT), utilizing **LoRa 868 MHz as the primary main link** and high-speed IP as a transparent fallback.

```mermaid
flowchart TD
    subgraph Perimetral_Sensing ["Perimetral Sensing Layer"]
        LIDAR["360° LiDAR (STL-27L)"] --> DETECT["Obstacle / Anomaly Detection"]
    end

    DETECT -->|"Azimuth θ Computation"| SACCADE["Active Camera Pointing (Saccade)"]

    subgraph Vision_Intelligence ["Vision & Spatial Intelligence · Raspberry Pi 5"]
        SACCADE --> STEREO["3D Global Shutter Stereo Camera"]
        STEREO --> YOLO["Object Recognition · YOLOv8 / v11 On-Edge"]
        STEREO --> DEPTH["Disparity & 3D Depth Estimation (StereoSGBM)"]
        YOLO --> ENGINE["AI Decision & Risk Engine · Safety FSM"]
        DEPTH --> ENGINE
    end

    subgraph Hardware_Control ["Low-Level Motion Control · Arduino"]
        ENGINE -->|"Serial USB: CMD:FORWARD, CMD:STOP, CMD:EVADE..."| FIRMWARE["Arduino Firmware · Inverse Kinematics & Gait Engine"]
        FIRMWARE --> MOTORS["4× Hip DC Motors + Belt-Drive Knees"]
        FIRMWARE --> SERVOS["4× Abduction Servos"]
    end

    subgraph Ground_Station ["M.A.R. Ground Station · RPi 3/4 DietPi"]
        GS["mar-ground-station · Dual-Transport Hub & Watchdog"]
        WIFI_AP["Standalone Wi-Fi AP (192.168.42.1) / LAN"]
    end

    subgraph Supervision ["Commander & Operator Devices"]
        DASHBOARD["mar-dashboard · Next.js 14 / TypeScript"]
        MOBILE["mar-mobile · React Native / Rust Core"]
    end

    ENGINE <==|"MAIN LINK: LoRa Radio 868 MHz (SX1262)"| GS
    ENGINE -.->|"FALLBACK: High-Speed IP (Wi-Fi/Tailscale)"| GS
    GS <--> WIFI_AP
    WIFI_AP <--> DASHBOARD
    WIFI_AP <--> MOBILE
```

---

## Mechanical Architecture

The quadruped features 4 symmetrical legs (Front Left, Front Right, Rear Left, Rear Right), each with **3 degrees of freedom**:

- **Hip joint (2 DoF)**: one DC motor for forward/backward flexion-extension, one dedicated servo for lateral abduction-adduction controlling track width and enabling turning-in-place.
- **Knee joint (1 DoF)**: belt-driven transmission — the knee actuator is positioned near the hip/body rather than at the joint itself. This minimises distal inertia, enabling faster gait transitions, reduced vibrations and lower energy consumption.

| Component | Hardware | Role |
| :--- | :--- | :--- |
| **High-Level Brain** | Raspberry Pi 5 (8 GB) | LiDAR processing, stereo acquisition, YOLO inference, FSM, Gateway |
| **Low-Level Controller** | Arduino Mega / GIGA | Inverse kinematics, gait patterns, PID motor control, safety watchdog |
| **Field Ground Station** | Raspberry Pi 3/4 (DietPi) | LoRa 868 MHz transceiver, Dual-Transport router, Commander watchdog, Wi-Fi AP |
| **3D Vision** | Global Shutter Stereo Camera | Synchronised stereo acquisition, no rolling-shutter artefacts during motion |
| **Spatial Telemetry** | 360° USB LiDAR (STL-27L) | Continuous environment scan, obstacle azimuth and proximity detection |
| **Long-Range Radio Link** | Waveshare SX1262 LoRa HAT | 868.0 MHz RF link for robust beyond-line-of-sight telemetry and teleop |

---

## Software Architecture — Microservices & Repositories

The software is structured as **11 independent microservices & components**, each living in its own repository, communicating over an internal MQTT message bus on the robot, and interfaced through the Ground Station in the field.

| Repository | Language / Stack | Host | Responsibility |
| :--- | :--- | :--- | :--- |
| [mar-ground-station](https://github.com/MAR-Quadrupede/mar-ground-station) | Python / asyncio / DietPi | RPi 3/4 (Field) | **LoRa 868MHz Main Link**, IP fallback, field Wi-Fi AP, Commander watchdog, WebSocket/REST API |
| [mar-mobile](https://github.com/MAR-Quadrupede/mar-mobile) | React Native / Expo / Rust | iOS / Android | Native mobile cockpit, haptic E-STOP, 360° polar LiDAR radar, zero buffer-bloat streaming |
| [mar-dashboard](https://github.com/MAR-Quadrupede/mar-dashboard) | TypeScript / Next.js 14 | Browser / PC | Operator cockpit, telemetry, 2D radar, video stream, E-Stop, LoRa/IP telemetry parsing |
| [mar-gateway](https://github.com/MAR-Quadrupede/mar-gateway) | Python / asyncio | Raspberry Pi 5 | Inter-service MQTT broker (Mosquitto) + LoRa Radio driver + Unified Command Hub |
| [mar-decision-engine](https://github.com/MAR-Quadrupede/mar-decision-engine) | Python | Raspberry Pi 5 | Authoritative Safety FSM, active perception, sensor fusion, risk modeling |
| [mar-vision-service](https://github.com/MAR-Quadrupede/mar-vision-service) | Python / OpenCV / YOLO | Raspberry Pi 5 | Stereo depth (StereoSGBM), YOLO on-edge inference, MJPEG multi-stream |
| [mar-lidar-service](https://github.com/MAR-Quadrupede/mar-lidar-service) | Python | Raspberry Pi 5 | 360° LiDAR driver, sector analyzer, obstacle proximity trigger |
| [mar-serial-bridge](https://github.com/MAR-Quadrupede/mar-serial-bridge) | Python | Raspberry Pi 5 | USB serial HAL to Arduino, IMU & ultrasonic ingestion, motor heartbeat |
| [mar-firmware](https://github.com/MAR-Quadrupede/mar-firmware) | C++ / PlatformIO | Microcontroller | Inverse kinematics, gait engine (Trot, Walk, Sit, Stand), hardware safety watchdog |
| [mar-auth-proxy](https://github.com/MAR-Quadrupede/mar-auth-proxy) | Caddy / Authelia / Docker | Raspberry Pi 5 | Zero-Trust ingress, Cloudflare Tunnel (`*.gianlucamorello.it`), forward-auth SSO |
| [mar-storage-service](https://github.com/MAR-Quadrupede/mar-storage-service) | PostgreSQL / Redis / MinIO | Raspberry Pi 5 | Local persistence, state caching, S3 object storage for stereo snapshots & point clouds |

---

## Dual-Transport & Ground Station Architecture

The communication link features a **Dual-Transport model with LoRa Radio Priority**:

```
                       ┌──────────────────────────────────────────────┐
                       │   DISPOSITIVO COMANDANTE / OPERATORE        │
                       │   (mar-mobile, mar-dashboard)                │
                       └──────────────────────┬───────────────────────┘
                                              │ Wi-Fi AP (192.168.42.1)
                                              │ o Cavo Ethernet
                                              ▼
                    ┌────────────────────────────────────────────────────┐
                    │      M.A.R. GROUND STATION (RPi 3/4 - DietPi)     │
                    │                                                    │
                    │  [REST API HTTP:8000]    [WebSocket Server:8765]   │
                    │  [Commander Watchdog]    [State & Metrics Store]   │
                    │                                                    │
                    │           Dual-Transport Router & Arbitrator       │
                    └─────────────────┬──────────────────┬───────────────┘
                                      │                  │
                [MAIN LINK PRIMARIO]  │                  │ [FALLBACK TRASPARENTE]
            Link Radio LoRa 868 MHz   │                  │ Connessione IP (Rete/LAN)
            (Waveshare SX1262)        │                  │ (mar-gateway:8765)
                                      ▼                  ▼
                       ┌──────────────────────┐  ┌──────────────────────┐
                       │ Waveshare SX1262 HAT │  │  mar-gateway:8765    │
                       │ (RF 868.0 MHz)       │  │  (IP / Tailscale)    │
                       └──────────────┬───────┘  └──────────────┬───────┘
                                      │                         │
                                      └────────────┬────────────┘
                                                   │
                                                   ▼
                                    ┌─────────────────────────────┐
                                    │    ROVER QUADRUPEDE M.A.R.   │
                                    │  (mar-gateway & Bus MQTT)   │
                                    └─────────────────────────────┘
```

### Key Operational Policies:
1. **LoRa 868 MHz as Primary Main Link**:
   - The primary command and telemetry channel operates over the long-range 868.0 MHz RF band using Waveshare SX1262 hardware.
   - Resilient against lack of cellular coverage, local Wi-Fi range limitations, or electronic jamming.
2. **Transparent IP Fallback**:
   - If the radio link is unavailable or in high-bandwidth field environments (Ethernet/Tailscale), the Ground Station router automatically promotes the IP connection.
3. **Simultaneous Dual-Broadcast E-STOP**:
   - Emergency stop commands (`ESTOP`) bypass queue arbitration and are **broadcast simultaneously over BOTH LoRa (burst x3) and IP** to ensure immediate motor cut.
4. **Commander Watchdog (Dead-Man's Switch)**:
   - If an active operator disconnects from the Ground Station's Wi-Fi while the quadruped is walking, the Ground Station automatically sends a safety `STOP` command to the rover within 1.5 seconds.
5. **Headless Field Gateway**:
   - Operates on DietPi with minimal RAM footprint (< 30 MB), serving standard WebSocket (`:8765`) and REST (`:8000`) endpoints for native client apps without requiring an in-browser Web UI.

---

## Active Perception Pipeline

```mermaid
sequenceDiagram
    autonumber
    participant L as mar-lidar-service
    participant D as mar-decision-engine
    participant V as mar-vision-service
    participant S as mar-serial-bridge
    participant A as mar-firmware

    Note over D: State: PATROL_FORWARD
    L->>D: mar/lidar/alert (θ = 38°, dist = 0.9 m, sector = FRONT_RIGHT)
    Note over D: Transition → INSPECTING_OBJECT
    D->>S: mar/control/motion (CMD:TURN_R, 38°)
    S->>A: Serial CMD:TURN_R,38
    D->>V: mar/vision/target (TRIGGER_ACQUISITION)
    Note over V: Stereo Capture + YOLO + StereoSGBM
    V->>D: mar/vision/detections (class=box, Z=0.90 m, conf=0.91)
    Note over D: Risk: Evadable · Transition → AVOIDANCE
    D->>S: mar/control/motion (CMD:TURN_L, 45°)
    S->>A: Serial CMD:TURN_L,45
    Note over D: Transition → PATROL_FORWARD
```

---

## Safety FSM — Behavioural States

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> PATROL_FORWARD : Start command
    PATROL_FORWARD --> INSPECTING_OBJECT : LiDAR alert received
    PATROL_FORWARD --> EMERGENCY_STOP : Critical proximity (< 30 cm) / HW fault
    INSPECTING_OBJECT --> AVOIDANCE : Vision confirms obstacle (Z < 1.5 m)
    INSPECTING_OBJECT --> PATROL_FORWARD : False alarm — clear terrain
    INSPECTING_OBJECT --> EMERGENCY_STOP : Fast-approaching dynamic obstacle
    AVOIDANCE --> PATROL_FORWARD : Evasion complete
    AVOIDANCE --> EMERGENCY_STOP : Escape path blocked
    EMERGENCY_STOP --> IDLE : Manual operator reset
```

**Risk thresholds:**
- `Z < 0.30 m` or sensor failure → **EMERGENCY\_STOP** (immediate)
- `0.30 m ≤ Z ≤ 1.50 m` → **AVOIDANCE** (compute evasion trajectory from LiDAR clearance)
- `Z > 1.50 m` or no detection → **RESUME\_FORWARD**

---

## Deployment & Orchestration — Kubernetes (K3s on Edge)

The platform runs on **Raspberry Pi 5** orchestrated via **K3s** (lightweight Kubernetes for ARM64). Every robot microservice runs in an isolated container with declarative lifecycle management, automated restarts, and CoreDNS service discovery.

```bash
# Automated single-command installation & runner bootstrap:
curl -sSL https://raw.githubusercontent.com/MAR-Quadrupede/mar-gateway/main/setup_rpi.sh | bash

# Or apply declarative Kubernetes manifests directly:
kubectl apply -k k8s/
```

Access points on the robot:
- **Cloudflare Zero-Trust Ingress** → `https://mar-dashboard.gianlucamorello.it`
- **Dashboard Web UI (Local)** → `http://localhost:3000` (NodePort :30000)
- **Grafana Observability** → `http://localhost:30300` (admin / admin)
- **Portainer Cluster GUI** → `http://localhost:30900`
- **Prometheus Metrics** → `http://localhost:30090`
- **Video Stream (MJPEG)** → `http://localhost:30080/stream/left`
- **WebSocket Telemetry Gateway** → `ws://localhost:30765`
- **MQTT Message Fabric** → `mar-mosquitto:1883`

---

## Team

| Area | Responsibilities |
| :--- | :--- |
| **Software Engineering** | LiDAR & stereo sensor drivers, 3D vision pipeline (YOLO + disparity), active perception & saccade logic, AI decision FSM, serial protocol, Ground Station dual-transport relay, Next.js web dashboard, mobile app |
| **Electronics & Mechatronics** | Battery sizing, BMS & power delivery, motor driver wiring, Arduino firmware & inverse kinematics, PID tuning, servo calibration, LoRa HAT integration & belt transmission |

---

<div align="center">

**M.A.R. Robotics Team** — 2026

*Modello Autonomo Robotico · Multi-legged Autonomous Robot*

</div>
