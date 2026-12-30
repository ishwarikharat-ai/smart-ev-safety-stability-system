# Smart EV Safety and Stability System

An ESP32-based Smart EV Safety and Stability System developed as a final-year Electronics and Communication Engineering project.

## Project Overview

This project focuses on improving electric vehicle safety through embedded systems and sensor-based monitoring.

The system explores four important safety functions:

- **Blind Spot Detection (BSD):** Detects nearby obstacles using ultrasonic sensors.
- **Hill Rollback Prevention (HRP):** Monitors vehicle inclination using an MPU sensor.
- **Traction Control System (TCS):** Studies wheel-speed differences and traction control.
- **Anti-lock Braking System (ABS):** Studies wheel-lock detection and braking control.

## Technologies Used

- ESP32
- Arduino IDE
- Embedded C++
- Ultrasonic Sensors (HC-SR04)
- MPU6050-compatible sensor
- L298N Motor Driver
- I2C LCD Display
- MATLAB / Simulink

## Repository Structure

- `firmware/` – ESP32 Arduino source code
- `docs/` – Project documentation
- `hardware/` – Hardware details and circuit information
- `simulink/` – Simulation models
- `media/` – Project images and demonstrations

## Current Firmware Implementation

The supplied ESP32 firmware implements:
- Blind Spot Detection
- Hill Hold monitoring
- Automatic motor stopping
- LCD status display

TCS and ABS are part of the wider project scope and are not implemented in the currently supplied Arduino sketch.

## Project Team

- Aishwarya Khare
- Ishwari Kharat

**Project Guide:** Dr. Anuja Ashkhedkar  
**Co-guide:** Dr. Sunil Somani

Department of Electronics and Communication Engineering  
MIT World Peace University, Pune

## Disclaimer

This is an academic prototype developed for educational and experimental purposes. It is not an automotive-certified or road-approved safety system.
