# AI Terrain System

## Concept

ALEX includes an onboard ML model running on an NVIDIA Jetson Orin that acts as a co-pilot for terrain navigation. It is not a safety cutoff system — it is a predictive torque and response management system.

## What It Monitors

- **IMU (BNO085):** Pitch, roll, yaw, acceleration in all axes
- **VESC telemetry:** Per-wheel current draw, RPM, temperature (via CAN bus)
- **Joystick input:** Direction, magnitude, rate of change
- **Time patterns:** Correlates inputs with terrain response over sessions

## What It Does

Rather than reacting to problems, the system anticipates them:

- Detects increasing tilt before it becomes dangerous → redistributes torque to uphill wheels
- Detects one wheel spinning up (slip) → reduces that motor's output, increases opposing wheel
- Learns that on certain joystick input patterns at certain IMU readings, the rider tends to back off → gets ahead of it

## Training Architecture

- **Training:** Runs on blackbird (AMD Ryzen 7 9700X, 64GB DDR5, dual RTX 3090s) via PyTorch
- **Inference:** NVIDIA Jetson Orin Nano — runs the trained model in real time
- **Model type:** Lightweight LSTM or transformer — time-series input, torque adjustment output
- **Update cycle:** Plug into blackbird after rides, retrain on new session data, push updated model to Jetson

## Tuning Profiles

Software-selectable from the right panel:

| Profile | Description |
|---------|-------------|
| `trail` | Full power, normal response curves, AI active |
| `rock` | Max torque, slow response, crawl speed, AI aggressive |
| `flat` | Higher speed ceiling, reduced torque sensitivity |
| `easy-day` | Reduced max power, larger joystick dead zone, gentle curves |

## Status

🔴 Not yet implemented — hardware build first, AI system phase 2

## Roadmap

- [ ] VESC telemetry logging pipeline
- [ ] IMU data capture and labeling
- [ ] Initial model architecture (LSTM baseline)
- [ ] Training pipeline on blackbird
- [ ] Jetson deployment and inference loop
- [ ] Closed-loop VESC control via Jetson
- [ ] Field testing and model refinement
